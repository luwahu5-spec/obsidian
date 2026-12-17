---
date: 2026-09-03
updated: 2026-11-18
source: Claude Code
project: core-web-api
tags: [domain-knowledge, sync, tablet-app, sites-controller, shifts-controller, device-sync-log, generated-shifts]
---

# Sync after Login — what each API endpoint actually returns

> **Takeaway:** When a driller picks a rig on the tablet, the app pulls the *whole operating context* for that rig in one burst: identity (site + rigs + drillers), the pick-lists that make the shift-entry screens work (pause reasons, consumable reasons, service tags/types), the pre-start form definition, the shift skeleton, and the drives assigned to the rig. Two of these calls are **not** read-only — `GenerateUpcomingShifts` is a POST that *creates* Shift rows, and `GetAssignedDrivesForRig` bumps the rig's status summary. Every call in the burst also writes a `DeviceSyncLog` row keyed by the `XDeviceID` header and the `syncId` query param, which is how one login sync is stitched back together in the DB.

## The physical reality being modelled
A tablet on a jumbo underground has no reliable network. At login it grabs everything it needs to run a full shift offline: who I am, which rig, which site rules apply, what drop-down options the operator may pick from, what pre-start checklist to show, which shifts exist, and which drives this rig is allowed to work on. Everything afterwards is offline entry plus later upload.

## The endpoints, in the order the diagram fires them

### 1. Upload local driller — `POST /drillers` OR `PUT /drillers/{drillerId}`
`DrillersController.PostDriller` (`Minnovare.Core.WebApi/Controllers/DrillersController.cs:167`) / `PutDriller` (:248).
Not a read. The tablet pushes a driller created offline. Server resolves `driller.Site` from `SiteId` before validating (:169, :251) so the missing `Site` navigation does not fail ModelState, then site-access-checks with `SiteAccessType.DrillPlanOnly` (POST) / full access (PUT).
- **POST returns 201 plus the persisted `Driller`** (with its server-assigned `Id`) — that is what the tablet needs to map its local record.
- **PUT returns 204 No Content**, and 400 if `{id}` does not equal `driller.Id`.

### 2. `GET /sites/{siteId}?siteType=Development`
`SitesController.GetAsync` (`SitesController.cs:97`). Returns one **`Site`**:
- drilling tolerances and geometry rules: `DipTolerance`, `DumpTolerance`, `DrilingTolerance`, `GridOffset`, `PositiveDirectionDip/Dump`, `ZeroOffsetDip/Dump`, `DipLimit`, `DumpLimit`, `SingleSided`, `DownholeInclination` (`Models/Site.cs:53-176`)
- display/units: `MeasureSystem`, `GradeFormat`, `OverrideStrings`, `DevOpOverrideStrings`, lat/long, timezone
- `SiteFeatures` — the feature flags, loaded explicitly at :107
- `ShiftConfigurations` — shift names/numbers/start-end times; **falls back to `Shifts.GetDefault()` when the site has none** (:109-112)
- `SitePressureUnitConfiguration` — only if an MWD pressure-unit FeatureConfiguration row exists (:137, `GetSitePressureUnitConfig` :153)
- `SiteConfig` — every `FeatureConfiguration` subclass whose `TargetObject == typeof(Site)`, resolved one query per config type (`Minnovare.Core.Database/Extensions.cs:57`)

**Gotcha: this endpoint has no `siteType` parameter.** The signature is `GetAsync(long id, Guid? syncId)` (:97) — `?siteType=Development` in the diagram is silently ignored by model binding. It only matters on `/sites/` (list), `/rigs` and `/drillers`. See [[2026-05-25 Sites API siteType Default and Drillers 403 Analysis]].

Also supports conditional GET: emits `Last-Modified` from `site.Modified` and returns **304 Not Modified** if the tablet's `If-Modified-Since` is current (:120-133).

### 3. `GET /sites/{siteId}/drillers?showDriller=2&siteType=Development`
`SitesController.Drillers` (`SitesController.cs:431`). Returns `List<Driller>` for the site: `GivenName`, `FamilyName`, `Archived`, `DrillerType`, `LastTrainedDate` (`Models/Driller.cs:14-65`).
- `showDriller=2` is `ShowArchiveStatus.ShowAll` (`Shared/Definitions/Globals.cs:29-37`), so **archived drillers are included**. Deliberate: an archived driller must still resolve on historical shift data held on the tablet.
- `siteType=Development` filters on `x.DrillerType == siteType` (:452) — a hard equality, so a driller registered as Production never appears in a DevOp sync.

### 4. `GET /sites/{siteId}/rigs?showArchivedRigs=2&siteType=Development`
`SitesController.Rigs` (`SitesController.cs:348`). Returns `List<Rig>`: `Name`, `RigType`, `OffsetType`, `ReamSizes`, `BlendedDump`, `MiningMethod`, `Archived` (`Models/Rig.cs:45-132`).
- `showArchivedRigs=2` is ShowAll, so archived rigs are included (:364).
- `siteType` maps through `RigTypeClassification.DevelopmentRigs` / `ProductionRigs` (:370-375) — Development returns the jumbos only.
- Per rig, **conditionally enriched by site feature flag** (:379-390): `RigIpConfiguration` only when the site has `FeatureType.Teleremote`; `RigReamConfiguration` only when it has `FeatureType.MWD`. A missing IP config on the tablet is usually a missing feature flag, not missing data.

### 5. `GET /ConsumableTypeReasons/{siteId}/GetBySite`
`ConsumableTypeReasonsController.GetConsumableReasonsBySite` (:41). Returns `List<ConsumableTypeReason>` — each is a **type-to-reason pairing** (`ConsumableType` plus `ConsumableReason`, both eagerly included, `Models/ConsumableTypeReason.cs:7-11`), sourced from `SiteConsumableTypeReasons` where `!Archived` (:52). This drives the cascading "consumable then why it was consumed" drop-down (e.g. Drill Bit then Worn / Broken).

### 6. `GET /ShiftPauseReasons/{siteId}/GetBySite`
`ShiftPauseReasonsController.GetShiftPauseReasonsBySite` (:47), delegating to `_unitOfWork.ShiftPauseReasonRepository.GetForSiteAsync(id)` (:58). Returns `List<ShiftPauseReason>` — id plus `Name` only. The pick-list for "why did drilling stop" (Ground Support, Meal Break, Services).

### 7. `GET /DynamicForms/GetByRig/{rigId}`
`DynamicFormsController.GetByRig` (:129). Returns **one `DynamicForm`** — the pre-start checklist definition, fully expanded: `Title`, `ItemGroups` then `Items` then `ItemTemplate` then `Validation` then `Validations` (:148-151, `Models/DynamicUi/DynamicForm.cs:62-87`), each item carrying `ItemType`, `Options`, `DefaultValue`, and each group carrying `AllowBypass` / `BypassMessage`.
- Resolution: `f.Active && (f.Rig == rig || f.Site == rig.Site)` (:151) — a **rig-specific form wins, otherwise the site form**; `SingleOrDefaultAsync` means having both an active rig form and an active site form throws.
- 404 when no active form exists — normal for sites that do not run pre-starts.
- See [[2026-06-19 PreStartData Payload and Dynamic Form IDs]] for how the answers come back.

### 8. `GET /ServiceTags/GetBySite/{siteId}` and `GET /ServiceTypes/GetBySite/{siteId}`
`ServiceTagsController.GetBySite` (:41) and `ServiceTypesController.GetBySite` (:40). Both return a flat list of `{ Id, Name }` from `SiteServiceTag` / `SiteServiceType` where `!Archived`. Pick-lists for rig servicing records. Note the route shape differs from the two above — `GetBySite/{id}` here, `{id}/GetBySite` there.

### 9. `POST /Shifts/{rigId}/{endDate}/GenerateUpcomingShifts`
`ShiftsController.GenerateUpcomingShifts` (`ShiftsController.cs:1521`, **`[HttpPost]`, not GET**). Since MC-1870 the body lives in `ShiftScheduleService.GenerateUpcomingShiftsAsync` (`Services/ShiftSync/ShiftScheduleService.cs:70-128`). It returns `List<Shift>`: the newly created shifts plus the generated shifts that already exist, ordered by `StartTime`.

**This endpoint writes.** It materialises the shift skeleton so the tablet can attach work to a shift offline:
- Shift templates come from `ShiftConfigurations` for the site, falling back to `Shifts.GetDefault(site)` (:84-88).
- `NextShiftOffset` comes from the `DEFAULTNEXTSHIFTOFFSET` global FeatureConfiguration, else `Shifts.NextShiftOffset` (:80-81).
- It loops **from yesterday** (`DateTime.Today.AddDays(-1)`, :91) to `endDate`, building `Shift { StartTime, EndTime, Rig, Name, Number, IsGenerated = true, IsSynced = false }` (:98-108). Each day uses the **site's own UTC offset** (`rig.Site.TimeZoneInstance.GetUtcOffset(day)`, :95), not the server's and not the tablet's.
- It de-dupes against existing generated shifts by **`StartTime`**, within a window of one day either side (:117-118), then persists via `AddMultipleShifts` (:121). So calling it again from any tablet never creates a second shift for the same rig and slot.
- It returns 400 if `endDate <= today` (:75). The `while (day != endDate)` loop (:113) is an exact date-equality test, so a non-midnight `endDate` would not terminate cleanly.

### 10. `GET /Development/GetAssignedDrivesForRig/{rigId}`
`DevelopmentController.GetAssignedDrivesForRig` (:679). Returns `List<DevelopmentDrive>` — `Id`, `DriveName`, `Site` (`Models/DevelopmentDrive.cs:5-11`) — from `DevelopmentDriveRigAssignments` for that rig where the drive is **not archived** (:700). This is the list of headings the jumbo may drill against.
**Side effect:** `_unitOfWork.RigStatusSummaryRepository.UpdateDetails(rig, DateTimeOffset.UtcNow)` (:696) — this call doubles as the rig's "last seen" heartbeat. Notably it does **no** `VerifyAccess` site check, unlike its `AssignDrivesToRig` sibling (:715).

## One CORE shift per rig per slot: what "start a new shift" on the tablet really is
**In the mine:** a *shift* is a block of clock time for a rig (for example Night, 18:00–06:00 site time). Drillers, tablets and logins come and go inside it. CORE models exactly that: the shift belongs to the **rig and the time slot**, not to the tablet or the login.

- **The slot exists before anyone starts work.** `GenerateUpcomingShifts` (section 9) pre-creates one `IsGenerated` shift per rig per configured slot, keyed by `(RigId, StartTime)` (`ShiftScheduleService.cs:98-118`). The tablet receives these with their CORE ids.
- **Starting a shift on the tablet does not create a CORE shift.** The tablet attaches its work to the generated shift whose window covers "now". What is new is a `DrillerShift` (the operator's session) and its pauses and services, owned by that tablet's `TabletId`.
- **Logout, login, another tablet, an app restart: all the same shift.** Any of them inside the window posts to the **same ShiftId**. In `ShiftSyncService.ApplyShiftTree` a generated shift is matched to its stored row:
  - start/end, name and number are forced from the DB (`ShiftSyncService.cs:417-446`);
  - child rows are only replaced for the posting tablet (`!shift.IsGenerated || TabletId == tabletId`, :464-474);
  - so several tablets add up inside one shift.
- **If the posted rig doesn't match the stored shift's rig,** CORE re-points the post to that rig's shift with the same `StartTime` (`ShiftSyncService.cs:36-70`, `ShiftRepository.GetByRigAndStartTime`, `Database/Repositories/ShiftRepository.cs:23`).

**Worked example (local DB, 2026-11-18).** Site 114 is on Alaskan time (UTC−9). Rig 366's Night shift `85DD8DB0…` runs 2026-11-17 18:00 site time = 2026-11-18 03:00Z–15:00Z = 11:00–23:00 Perth time.
- Every test sync between 14:58 and 15:42 Perth time landed in it.
- It now holds 4 driller shifts from 3 tablets.
- The next slot, Day `63BCAF55…`, starts 15:00Z (23:00 Perth). A "new shift" started after that would get a different ShiftId.

**What a re-sync into the same shift does to the numbers.**
- **Header values** (`EngineHours`, `DrifterHours`, `PercussionHours`) are last-writer-wins.
- **Per-boom readings** (`ShiftBoomCounters`) are upserted by sensor position. A side the new upload leaves out keeps its earlier value. Example: Left-only 1001 at 15:42 updated Left, and Right stayed 5000 from 15:01. See [[2026-11-13 Boom Entity and ShiftBoomCounters Feature Explained]].
- So a "fresh shift" test needs a slot that has no readings yet.

## The thread that ties the burst together — DeviceSyncLog
Every endpoint above calls `_deviceSyncLogService.SetDeviceSyncLog(...)` with `DeviceId = Request.Headers["XDeviceID"]`, `UserAgent`, the `Rig` where known, and `SyncId = syncId.GetValueOrDefault()` from the `?syncId=` query param. One login sync equals one `syncId` GUID across roughly ten rows. That is the handle for "show me everything device X pulled during that sync".

## Design subtleties and edge cases
- **`showDriller=2` / `showArchivedRigs=2` mean ShowAll, not "archived only"** — 1 is `ShowArchivedOnly`. An off-by-one here silently gives the tablet only archived records.
- **`siteType` on `/sites/{id}` is dead** — bound to nothing; only the list/rigs/drillers routes honour it.
- **Two writes hide inside a "sync/read" flow** — `GenerateUpcomingShifts` (POST, creates rows) and `GetAssignedDrivesForRig` (updates RigStatusSummary). A retry loop on either is not free.
- **Shift times are built in site timezone, per day**, so DST transitions produce correctly offset shifts; generating on the server clock would be wrong.
- **Feature flags gate payload fields, not endpoints** — Teleremote/MWD absence makes rig config fields null rather than erroring.
- **"New shift" on the tablet ≠ new CORE shift.** Inside one slot, every login/tablet reuses the rig's generated ShiftId. Only the `DrillerShift` is new. Old readings from earlier tests in the same slot remain (header last-writer-wins, per-boom upsert).
- **DynamicForm is `SingleOrDefault`** — two active forms (one rig-level, one site-level, both `Active`) throws rather than preferring the rig one.

## Questions asked
- 2026-09-03 — "Please tell me what information comes back from these endpoints" (Code flow: Sync after Login diagram) — full endpoint-by-endpoint breakdown above; key surprises: `siteType` ignored on `/sites/{id}`, `showX=2` means ShowAll, and two of the calls mutate state.

- 2026-11-18 — "I started a new shift, but it's still the same ShiftId. Is a re-login inside the same 12 h day/night window treated as one shift?" → Yes. CORE pre-generates one shift per rig per slot, keyed by `(RigId, StartTime)`. Any login or tablet inside the window posts into it, and only the DrillerShift is new. Rig 366 Night `85DD8DB0` had 4 driller shifts from 3 tablets. See "One CORE shift per rig per slot".

## Related
- [[2026-11-13 Boom Entity and ShiftBoomCounters Feature Explained]]: why a Left-only re-sync keeps the earlier Right reading
- [[2026-05-25 Sites API siteType Default and Drillers 403 Analysis]]
- [[2026-06-19 PreStartData Payload and Dynamic Form IDs]]
- [[2026-05-05 How Authorization Flows from Core Web to Core API]]
