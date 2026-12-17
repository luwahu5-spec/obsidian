---
date: 2026-11-13
updated: 2026-11-19 (lead's question: BoomId vs sensorPosition, lookout, Guid vs long)
source: Claude Code
project: both
tags: [domain-knowledge, boom, twin-boom, shift-report, machine-hours, MC-1837, rig-boundaries]
---

# Boom entity and ShiftBoomCounters — what exists, what is only designed

> **Takeaway:** The `Boom` entity (release/2.25) only attributes **holes and reams** to a boom. It does NOT touch machine hours.
> `ShiftBoomCounters` — the per-boom home for Drifter/Percussion hours — exists **only as one row in a design doc**: no model, table, migration or tablet contract on any branch (checked 2026-11-13).
> So "Boom is merged" does not unblock the twin-boom L/R hours on the shift report (MC-1837 D-2B).
> The non-obvious trap: today's hour fields look like **hour-meter readings** (counters), while the mockup shows a **per-shift duration** ("1h 11m"). Those are different quantities.

## The business/physical reality being modelled
- A jumbo rig has one engine but one or two **booms**. Each boom has its own hydraulic **drifter** (rock drill) and percussion mechanism, so drifter/percussion hours are physically per boom; engine hours are physically per rig.
- New DevOp tablet app drives **both booms from one tablet** → one Shift per rig, with boom-level detail underneath (design doc decision 7, recommended option).
- "Counters" = machine hour meters (like an odometer). **Weak evidence only:** the CoreSync test payload uses `EngineHours: 1203, DrifterHours: 856, PercussionHours: 610`, but that payload is **reverse-engineered from the API code, not captured from a tablet** (`Minnovare.Core.WebApi.Tests/CoreSync/Payloads/README.md`), so the numbers are invented and prove nothing about the unit. Other hints: the payload (`core-web-api/Minnovare.Core.WebApi.Tests/CoreSync/Payloads/shift.json:7-9`); the analysis doc calls them "Machine counters" (`docs/rig-boundaries/rig-rigshift-boundary-analysis.md:42`). All three are `int` whole numbers (`Minnovare.Core.Shared/Models/Shift.cs:26-32`).

## What exists in code (release/2.25, merged 2026-11-12)
- `Boom` model: `RigId`, `SensorPosition` (0 = single, 1 = Left, 2 = Right), `Name`; `(RigId, SensorPosition)` unique — Shared `Models/Boom.cs` @ `6468b28` (only on Shared branch `MC-1889-rig-processing-boundaries`, NOT Shared `release/2.25`).
- `Rig.Booms`, `Hole.DrilledByBoomId`, `Ream.DrilledByBoomId` — Shared `Rig.cs:96`, `Hole.cs:225`, `Ream.cs:86`.
- Migration `20261109154506_AddedBoomEntity`: creates `Booms`, adds the two FK columns, seeds **one default boom (position 0) per rig** and backfills holes/reams — `Minnovare.Core.Database/Migrations/20261109154506_AddedBoomEntity.cs`, SQL in `Minnovare.Core.Database/Booms/BoomMigrationSql.cs`.
- `DrilledByBoomAssignment` runs on every SaveChanges: new rig → default boom; hole/ream without boom → rig's boom (`Minnovare.Core.Database/Booms/DrilledByBoomAssignment.cs:11-24`).
- **Twin-boom rigs also only have the position-0 boom.** Nothing creates Left/Right booms yet.
- **The sync contract was left unchanged on purpose.** `DrilledByBoomId`, `DrilledByBoom` and `Rig.Booms` are all `[JsonIgnore]` (Shared `Hole.cs:224-228`, `Ream.cs:85-89`, `Rig.cs:94-95`, `Boom.cs:20`). The design note says so explicitly: "API and tablet payloads are unchanged" and "the app supports one boom per rig today" (`docs/rig-boundaries/drilling-activity-boundary.md:120-121`). The server *infers* the boom from the rig; the tablet sends nothing about booms. Checked every branch (API + Shared) on 2026-11-13: the only `BoomId` commits are the Boom entity work itself (`1570a72`, Shared `c724fb4`) — no sync DTO, Shift field or payload change anywhere. Whatever boom-ID format the app team agreed is **not in code yet**; tablet contract versioning is still listed as Phase 7 work (`rig-data-boundaries-design.md:299`).

## What exists only in the design doc
- `docs/rig-boundaries/rig-data-boundaries-design.md:259` — "`Shift.DrifterHours/PercussionHours` | per boom | `ShiftBoomCounters` child. `EngineHours` stays on Shift". That one line is the entire spec.
- It belongs to **Phase 7. Boom** (`:299`), which also lists "per-boom summary children" and "API/tablet contract versioning" — neither started.
- The doc is a 21 Oct 2026 read-only architecture review written with Claude (`:3`). It is a refactoring roadmap, not a feature spec.

## The three docs in `docs/rig-boundaries/` — what each is for
They are one chain: **analysis → design → build record**.
1. `rig-rigshift-boundary-analysis.md` — **the survey (what exists today).** Inventory of every place Rig/Shift data is written and read, which tables are rig-keyed, and open questions for Boom (`:127-135`). Background only.
2. `rig-data-boundaries-design.md` — **the plan (what we will build).** 21 Oct 2026; says it "follows on from" the analysis (`:3`). Proposed services, phases 0–7 (`:288-301`), where Boom lands (§5, `:251-264`, incl. ShiftBoomCounters `:259`), open decisions (§8), security fixes (§9).
3. `drilling-activity-boundary.md` — **the build record (what was actually done).** Status "implemented" (`:3`). Covers only one piece of the plan: `IDrillingActivityQuery` (design §4.2 / Phase 1) plus Boom step 1 (entity, `DrilledByBoomId`, backfill) and the tests.

**MC-1837 scope check (ticket re-read 2026-11-13):** only **Percussion Hours and Drifter Hours** get L/R (D-2B); AC also asks about "Engine (?)". **Drilled Length Total and Expected Advance Total stay single values** on twin rigs (D-2A = same as single boom). So per-boom drilled length — and therefore `IDrillingActivityQuery`/`DrillingSource.Boom` — is **not needed** for this ticket.

**What the implemented work means for MC-1837:**
- `IDrillingActivityQuery` — not needed. It already feeds the detail report's hole data with numbers proven unchanged (48 equivalence tests), so it neither helps nor breaks the ticket.
- `Boom` table — needed as the foundation: per-boom counter rows will point to a Boom (Left/Right).
- `ShiftSyncService` (`Minnovare.Core.Services/ShiftSync/ShiftSyncService.cs:77`) — needed: that's where per-boom counters from the tablet would be saved.
- **What `ShiftSyncService` is:** a *move*, not new behaviour — commit `0681332` "ProdOp Core-Sync boundary" (2026-11-12) moved ~600 lines of `PostShift`/`PostPreStartData` logic out of `ShiftsController` (now called at `ShiftsController.cs:1337`) into `Minnovare.Core.Services/ShiftSync/ShiftSyncService.cs`. It takes the posted `Shift` as-is (`:77`), upserts it and its children (handover notes, consumables, driller shifts, pauses, services, tags — `:445-484`) and hard-deletes missing children. It saves whatever fields the `Shift` model has — i.e. the three single `int` hours (Shared `Shift.cs:25-32`). **It has no per-boom hours**, so its existence does not mean L/R data is ready; it is only the place where the per-boom save will be added.
- What's missing is **not** a §8 decision (#7 is settled) — it's the **tablet JSON contract** and **who creates the Left/Right booms**.

**For MC-1837 (if per-boom drilled length were ever added):** use the design doc §5 line 259 + §8 decisions 6 and 7 for the L/R hours; use the build record only if the report needs per-boom *drilled length* — the detail report already goes through `IDrillingActivityQuery` (`drilling-activity-boundary.md:66`) and `DrillingSource.Boom(rigId, boomId)` narrows it to one boom (`:123`), so never write a new hole query. The analysis doc needs no action.

## Is the design doc "final, ready to implement"? (checked 2026-11-13)
- **No, by its own words.** It is a roadmap with a built-in decision gate: **§8 "Decisions needed (they change numbers, so make them deliberately)"** lists 8 open decisions (`rig-data-boundaries-design.md:305-314`), and **Phase 0 is "Decide and pin down"** before anything else (`:292`). No decision is recorded anywhere in `docs/`.
- The lead's own implementation note confirms the decisions are still open: the new profiles keep the legacy quirks **on purpose** (open shift = 0 holes, 18:00 counts in two shifts, Done-vs-any status) and decisions are listed as a later step (`docs/rig-boundaries/drilling-activity-boundary.md:100, 109-116`).
- **Built so far:** Phase 1 core (`IDrillingActivityQuery`, `Minnovare.Core.Database/DrillingActivity/`), with phase 1b call sites still unmigrated (`drilling-activity-boundary.md:76-85`); parts of phases 2–3 (`Minnovare.Core.Services/DeviceSync/DeviceSyncRecorder.cs`, `ShiftSync/ShiftSyncService.cs`, `ShiftSync/ShiftScheduleService.cs`); Phase 7 step 1 (Boom entity + backfill).
- **Not built:** `IRigContextService`, `IShiftIngestionService`, `IShiftMetricsService`, `IRigActivityNotifier`, `IDrillPlanSyncService`, `IRigHealthService`, `ICalibrationSummaryService`, `IDrillAttributionResolver`, `DeviceModified`, `ShiftBoomCounters` (0 `.cs` files each).
- **For MC-1837 only decision 7 matters** (Shift per rig with boom children — doc recommends it; one tablet per rig confirmed by the user). Decisions 1–6 and 8 change other numbers (summaries, compliance, calibration) and do not block the L/R hours. The real blocker is the tablet JSON (gaps 1–2 below).

## Proposed answers to the doc's §8 decisions (2026-11-13, PROPOSALS — not signed off)
Evidence: current code on MC-1870 + local prod-copy `MinnovareProd` (localhost only).

| # | Decision | Today | Proposal | What changes | Sign-off |
|---|---|---|---|---|---|
| 3 | Time basis | Mixed per query | `DateDrilled` for shift attribution (summaries, reports, compliance, integration); `DateCollared` for MWD, settle, borehole survey | Nothing for migrated consumers (profiles already do this) | Technical (dev) |
| 4 | Window ends | Inclusive both ends → an object at 18:00:00 counts in two shifts | `[start, end)` | Only objects exactly on a boundary; breaks ~16 pinned tests (`drilling-activity-boundary.md:105`) — move them to pinned expectations in the same commit (`:109-116`) | Technical, tell lead |
| 7 | Shift ownership | One Shift per rig per window | One Shift per rig, booms as children; one tablet per rig; engine hours on Shift | Nothing today; enables ShiftBoomCounters | **Decided.** The doc lists it as open but marks this option "(recommended)" (`rig-data-boundaries-design.md:313`). The requirement confirms it: MC-1837 D-2B shows one shift report per rig with L/R values inside it, and there is one tablet per rig. The doc's §8 wording should be updated by its owner |
| 5 | Classification | `RigType` in most code, `MiningMethod` in TableData; `Unspecified` = production in SSS, development in detail report | **`MiningMethod` is the source.** It has no Unspecified value. Local data: all 4 `RigType=Unspecified` rigs are `MiningMethod=DefaultProduction`; jumbos (36 twin + 4 single) are all `DefaultDevelopment`; 1 Horseshoe is `CutAndFill` | Only those 4 rigs on the detail report | Lead |
| 2 | Drilled = Done only? | Summaries/compliance any status; reports Done only | Done only | Small: locally ~2.5k of 1.89M holes are non-Done with a `DateDrilled` (Drilling: 1,277 of 29,131). But live summaries mid-shift drop holes still being drilled | Lead + product |
| 1 | Open shifts | 0 holes in summaries, `MaxValue` elsewhere (`ShiftsController.cs:980-983`), 12h cap in compliance; integration query selects only shifts with `EndTime` (`ShiftsController.cs:452-454`) | Effective end = `min(now, start + shift length)` for live views; customer integration keeps returning closed shifts only | Live shift summaries show real numbers instead of 0 | Lead + product (integration is a customer contract) |
| 6 | Productive time | Detail report = shift − downtime − unallocated (`ShiftsController.cs:883`), and downtime already **excludes** service (`Shift.cs:111`) → service counts as productive. Integration subtracts service (`ShiftIntegrationMapper.cs:65`) | Subtract service time everywhere (service = maintenance, not drilling) | **Changes the "Productive Time" value on the MC-1837 page** and shift history | Product (affects MC-1837) |
| 8 | Per-boom config | All per rig | Keep `ParkSnapshot`, `RigIpConfiguration` per rig (one machine, one tablet). `OffsetType`, `BlendedDump` per rig until a twin rig needs different values | Nothing | App team |

## Agreed tablet contract (received 2026-11-16, agreed by lead + app team lead)
Fragment of the shift upload body (dummy ids/values):
```json
"multiRigDrifterHours": [
  { "id": "<guid>", "rigShiftId": "<shift guid>", "hours": 5000, "sensorPosition": 1 },
  { "id": "<guid>", "rigShiftId": "<shift guid>", "hours": 6000, "sensorPosition": 2 } ],
"multiRigPercussionHours": [
  { "id": "<guid>", "rigShiftId": "<shift guid>", "hours": 5600, "sensorPosition": 1 },
  { "id": "<guid>", "rigShiftId": "<shift guid>", "hours": 8600, "sensorPosition": 2 } ]
```
- Answers gap 2: the boom is identified by **`sensorPosition`** (1 = Left, 2 = Right), the same numbers as `Boom.SensorPosition`; the server resolves `(RigId, SensorPosition)` → Boom. Each row has a tablet-generated `id` (fits the `ProcessLinkedItems` pattern); `rigShiftId` = the Shift's Guid `Id`. Engine hours are not per boom.
- **Unit of `hours` is still unclear (gap 1).** 5000 can't be minutes of one shift (83 h), so it is one of: **seconds of use this shift** (5000 s = 1h 23m; all four values fit inside 12 h and match the mockup), or a **meter reading** (hours or minutes). Must be confirmed with the app team; the values may be dummies.
- **App team answer (2026-11-16):** "It is not minutes or hours. Consider it simply a LONG type integer value." Their Kotlin model: `id: String`, `rigShiftId: String`, `hours: Long?` (nullable; the `= 5000` default is an example value), `sensorPosition: SensorPosition = UNDEFINED`. Meaning: the tablet passes on a raw number and does not define its unit. → Store it as received (`bigint`, nullable) — this is safe whatever the unit. Turning it into "#h ##m" on the report still needs someone who knows what the number represents (the rig's data source / lead / product owner).
- **Confirmed by app team lead (2026-11-16): it is a meter reading** — "We call it Hours, but it is like a distance meter in our Cars". So `hours` is a cumulative counter (odometer), not time used in the shift. Gap 1 is answered: the mockup's "(L) 1h 11m" (a per-shift duration) **cannot** come from one reading. Options for the report: (A) show the raw readings `(L) 5000 | (R) 6000`, as the single-boom view already shows raw values; or (B) compute usage = this shift's reading − the previous shift's reading for the same boom (needs previous-shift lookup, first-shift/missing-shift/meter-reset rules, and the meter's unit to format h/m). Product (ticket reporter) + lead must choose.
- **App team lead (2026-11-16): "Old mechanism will still remain but APP will send the updated information too."** → the single `DrifterHours`/`PercussionHours`/`EngineHours` keep being sent (old tablets, CSV, customer API, Edit Shift unaffected), and the arrays are sent **in addition**. A sensor with no data is simply **absent** from the array (his example: only position 1, "no information for the second sensor"). So a twin rig can arrive with just one item.
- **How the app labels positions today** (local `MinnovareProd`, `SensorStates` × `Rigs.RigType`): production rigs (Boom/Horseshoe) → all `Undefined`; TwinBoomJumbo → 21 rigs Left, 20 Right, 13 a few Undefined rows; **SingleBoomJumbo → 2 rigs Left, 1 rig Right**, 2 a few Undefined. So DevOp single-boom jumbos also send Left/Right, and position alone can't tell twin from single.
- **Consequences:** (1) Store `SensorPosition` on the counter row itself, as `SensorState` does, and add a `BoomId` link later when Left/Right booms exist — this removes the "booms don't exist" blocker and avoids auto-creating a Left boom on a single-boom rig. (2) Choose the display by rig, not by data: TwinBoomJumbo → `(L) x | (R) y` with a placeholder for a missing side; all other rigs → the old single field (matches AC scenarios 2–3). Placeholder text is a product question.
- **Current page shows the hours raw, with no time conversion** (user screenshot 2026-11-16, DEVOP Site (DEV), Twin Boom Jumbo Rig, 19 Feb 2026 Day shift: Percussion 5, Drifter 12, Engine 9; only Total/Productive/Unallocated Time are `#h #m`, and those come from shift start/end and pauses, not from the hour fields). The existing fields are C# `int` (Shared `Shift.cs:25-32`); the app's new values are Kotlin `Long`. Same kind of number, wider type → store new ones as `bigint`. **No existing code converts these hours to `#h ##m`**, so the ticket's format would be new logic, not reuse. Showing raw L/R values = the same mechanism as today (option A). The small dev values (5/12/9) look like test input, not real meter readings.
- `UNDEFINED` default = position 0, matching C# `SensorPosition { Undefined, Left, Right }` (Shared `SensorState.cs:27-35`) → single-boom rigs will likely send position 0. Check whether the wire format is `1` or `"LEFT"` (the JSON example uses numbers).
- Still to confirm: where the arrays sit (top level of the Shift body, assumed); what single-boom rigs send (omit, empty, or position 0); whether the single `DrifterHours`/`PercussionHours` are still sent on twin rigs and what they hold; no `TabletId` per row (other children have one — matters only for generated shifts, `ShiftSyncService.cs:450-456`); "multiRig" really means multi-boom.

## Implemented on MC-1870 (2026-11-16, uncommitted at time of writing)
- **Shared** (branch `MC-1870` from `6468b28`, in both repos' submodules): `Models/ShiftBoomCounter.cs` — abstract `ShiftBoomCounter : BaseGuidModel` (`ShiftId` as JSON `rigShiftId`, `long? Hours`, `SensorPosition`, `TabletId`) with `ShiftBoomDrifterHours` / `ShiftBoomPercussionHours`; `Shift.MultiRigDrifterHours` / `MultiRigPercussionHours` (JSON names match the tablet contract).
- **DB:** one TPH table `ShiftBoomCounters` (discriminator `CounterType` = Drifter/Percussion, `SensorPosition` as int, FK to Shifts, cascade) — `ApplicationDbContext.cs` (search `ShiftBoomCounter`), migration `20261116042758_AddShiftBoomCounters`. Keyed by position, no BoomId (L/R booms don't exist).
- **Sync** (`ShiftSyncService.cs`): `CleanBoomCounters` runs before the shift is added (a new shift adds its whole graph) — server sets `ShiftId`/`TabletId`, skips unknown or repeated positions with a warning (never rejects the shift); `ApplyBoomCounters` upserts and removes only that type's rows; a null list = not sent = rows untouched. `LoadShiftTree` returns them.
- **Report:** `GetShiftDetailReportDisplayAndExport` includes both lists; they reach the web inside `ShiftDetailReportDTO.Shift`.
- **Web** (`ShiftDetails.razor(.cs)`): TwinBoomJumbo + per-boom rows → `(L) x  |  (R) y` (`white-space: pre`, missing side `-`); otherwise the single value. Keys `L`/`R` in all 7 resx (letters kept, like `Y`/`N`).
- **Review hardening:** rows with a missing/repeated `id` are skipped (else EF throws → 500 → tablet retries forever); a list where every row is bad is treated as not sent (stored readings kept); new rows forced `Archived = false`; the web picks the latest row if a position repeats. Deliberately **no unique index** on (shift, type, position): one tablet per twin rig + delete-unsent-rows prevents duplicates, and a unique violation would fail the whole upload.
- **Side effect:** every API response containing a `Shift` now carries `multiRigDrifterHours`/`multiRigPercussionHours` (`null` when not loaded — Startup has no `NullValueHandling`; `[]` from PostShift for old tablets). Tell the app team.
- **Tests:** `Minnovare.Core.WebApi.Tests/CoreSync/ShiftBoomCounterSyncTests.cs` (13) + payload `Payloads/shift-twin-boom.json`. Not covered by MC-1837: the shift report export and the CSV still show single values.

## How every payload shape is handled (the two-step rule)
**Step 1 — saving never decides twin vs single.** It stores whatever arrives (`ShiftSyncService.cs:447-448`, `:462-463`, `:519-573`):
- Single `EngineHours`/`DrifterHours`/`PercussionHours`: saved exactly as before, unchanged code path, for every rig.
- Array missing (`null`): nothing saved, stored rows untouched (`:519`, `:567`).
- Array present: each valid row saved by position; a position no longer sent is removed — per counter type only (`:573`). All rows bad → treated as missing (`:558`).
**Step 2 — the page decides, by rig type + data** (`core-web ShiftDetails.razor.cs:140-146`): `(L) | (R)` only when the rig is `TwinBoomJumbo` **and** at least one per-boom row exists; otherwise the single value. Engine hours always the single value.

| Payload | Page shows |
|---|---|
| Twin rig, both booms (+ single fields) | `(L) 5000  \|  (R) 6000` |
| Twin rig, one boom only | `(L) 5600  \|  (R) -` |
| Twin rig, old app, no arrays | single value (as today) |
| Single-boom jumbo, no arrays / empty / one item at any position | single value; rows saved but not shown |
| ProdOp rig | single value |
**Dependency:** relies on twin rigs being set up as `TwinBoomJumbo` in CORE (local data: 36 rigs). A twin rig set up as another type shows single values even though L/R is stored.

**Confirmed by app lead (Ashok, 2026-11-17):** a missing sensor in the array means *the driller didn't fill it in* (the per-boom readings are optional) — it does **not** mean single-boom. The tablet decides twin vs single from the **RigType it receives from CORE in CORE Sync** — the same field the web page uses (`ShiftDetails.razor.cs:140-147`, `RigType == TwinBoomJumbo`). So CORE and tablet share one source of truth; "-" on the page reads as "not entered by the driller". Edge: a twin-boom shift where the driller entered nothing for either boom has no rows → page shows the single values (fallback), not "(L) - | (R) -".

## ApplyBoomCounters step by step (`ShiftSyncService.cs:532-541`)
> **Superseded by the integer-Id redesign (2026-11-17, applied locally):** rows are matched by **sensor position**, not by the tablet's id, and there is no TabletId guard or StampBoomCounters step. See *Design decisions from first principles*.

Runs after the shift itself is saved/updated (`:451`), once per type (`:462-463`). Does the database work for one stamped array.
1. `null` list (array not sent) → return; stored rows untouched.
2. **Upsert** via `ProcessLinkedItems` → `ProcessLinkedItem` (`:563-601`) per row, matched **by id** (not by position):
   - id not found → `Add` (insert).
   - found but already `Added` (a *new* shift added its whole graph at `:451`) → nothing more to do.
   - found in the DB → the stored copy is detached and the posted row is attached as `Modified`: **the tablet's row overwrites every column** (Hours, SensorPosition, ShiftId, TabletId), and `Archived = false`.
3. **Delete what wasn't sent** via `RemoveUnlinkedItems` (`:543-560`): query = this type's stored rows for this shift (`_context.Set<T>()` — EF adds `CounterType = 'Drifter'/'Percussion'` automatically, so drifter never touches percussion), limited to this tablet's rows when the shift is generated; any non-archived row whose id isn't in the posted list is removed. `[]` therefore deletes all rows of that type.
4. Nothing is written yet — inserts/updates/deletes go to the DB when the shift save completes.

**Example** — stored drifter: A Left 5000, B Right 6000; stored percussion: C Left 5600. Tablet re-posts drifter `[A Left 5003]` and no percussion array → A updated to 5003, B deleted, C untouched (percussion array not sent).
**Subtlety:** matching is by id. If the tablet sent a *new* id for Left on a resync, the old Left row is deleted and a new one inserted — same end result, different row id.

## StampBoomCounters (was CleanBoomCounters) — simplified 2026-11-17
> **Superseded by the integer-Id redesign (2026-11-17, applied locally):** rows are matched by **sensor position**, not by the tablet's id, and there is no TabletId guard or StampBoomCounters step. See *Design decisions from first principles*.

**Decision (user, 2026-11-17):** the tablet enforces strict rules on these rows, so the server no longer re-validates them. The earlier `CleanBoomCounters` (skip unknown positions, missing/repeated ids, repeated positions; "all bad = keep stored") was removed as over-complicated.

`StampBoomCounters` (`ShiftSyncService.cs`, called at `:447-448`) now only:
- leaves a `null` list alone (array not sent → `ApplyBoomCounters` does nothing → stored readings kept);
- sets the server-owned fields on every row: `ShiftId = shift.Id` (the posted shift may be re-mapped) and `TabletId = tabletId` (not sent per row; generated-shift protection).

It still runs **before** the shift is added (`:446-451`) because adding a new shift adds its whole graph, so the rows must carry the right ShiftId/TabletId at insert time. `ApplyBoomCounters` is unchanged: upsert by id, delete this type's stored rows that weren't sent; `[]` deletes all rows of that type.

**Accepted risk:** a malformed upload (e.g. two rows with the same id) now fails the shift save (EF throws → 500) instead of being skipped. Tests for the dropped checks were removed (`Bad_rows_…`, `Repeated_or_missing_ids_…`, `A_list_of_only_bad_rows_…`).

## How it would feed the shift report (MC-1837 D-2B)
- Today the page prints `_shift.PercussionHours` / `DrifterHours` / `EngineHours` raw (`core-web/.../Pages/Blazor/Rigs/ShiftDetails.razor`, DevOp block).
- Data path: `ShiftsController.GetShiftDetailsReportRenderData` → `ShiftDetailReportDTO` (Shift, ShiftSummary, Rig — no booms, no counters) → `ShiftDetails.razor`.
- Needed: counters per boom on the Shift (or on the DTO) + the boom's SensorPosition so the UI can label (L)/(R).

## Which API feeds the page vs the export (2026-11-16)
- `ShiftsController.GetShiftDetailReportDisplayAndExport` (`:858`, private) is shared by **both** endpoints despite the name:
  - `GetShiftDetailsReportRenderData` (`:1025`) → the Shift Details **page** (`core-web ShiftDetails.razor.cs:177` via `ShiftRepository.cs:139-141`), plus the 3 driller-shift conflict modals (Delete/Edit/Merge).
  - `GetShiftDetailsReport` (`:1071`) → the **CSV export** (`ShiftRepository.cs:165`).
- So the two `.Include(MultiRig…)` lines are required for MC-1837's page; without them the arrays arrive null and the page falls back to single values.
- The CSV body still writes only the single `PercussionHours`/`DrifterHours`/`EngineHours` (`:1091-1093`). Per-boom values in the export are not in MC-1837 and are a separate change.

## Design decisions from first principles: no TabletId, BoomId deferred (2026-11-17)
**TabletId — removed.** Question: *who owns a meter reading?* The boom: it is an odometer-style fact about the machine at shift end. Driller shifts/consumables are records of what one tablet did, so the per-tablet delete guard (`!shift.IsGenerated || TabletId == tabletId`) fits them, not readings. Keeping it would only protect the rare case "two tablets post one generated shift and the second leaves a boom blank", and it conflicts with one row per boom (two tablets can't both own the Left row unless TabletId joins the key, and then every reader needs a "which row counts" rule). Without it: one reading per shift + counter type + position, last upload wins. (The cost first accepted here, a second tablet omitting a boom deleting the first tablet's reading, went away on 2026-11-17 when sync became upsert-only; see below.)

**BoomId — deferred to the boom-creation ticket.** Questions: *does a correct value exist today?* No — twin rigs only have the Default boom (position 0); Left/Right booms don't exist. *Can it be derived later without loss?* Yes — `ShiftId → Shift.RigId` + `SensorPosition` → Booms (unique `(RigId, SensorPosition)`). Difference from holes: a hole on a one-boom model really was drilled by the Default boom, so the lead's interim fill (`DrilledByBoomAssignment`) is truthful; for counters the same fill would put Left and Right on one boom (wrong data, collides with the unique key). Adding now = an always-null column or guessed mapping rules (incl. the unsettled single-boom case: sensors report L/R, only boom is position 0) — a guessed rule can store undetectable wrong attributions. Later cost is small: nullable FK (ClientSetNull), `UPDATE…JOIN` backfill, one lookup in `ApplyBoomCounters` (the single write point). If "now" is required, the only safe form is a nullable FK left null with no fill rule, and `DrilledByBoomAssignment` must not touch counters.

**Resulting shape (2026-11-17; migration applied to local DB, code uncommitted):** `ShiftBoomCounter : BaseModel` (long identity Id; Created/Modified stamped), no TabletId/CreatedById/ModifiedById/Archived, unique `(ShiftId, CounterType, SensorPosition)`; the tablet's GUID `id` binds to a `[NotMapped]` `TabletRowId` only so it can't break the integer Id. Sync matches by position. Follow-up migration `ShiftBoomCounterIntegerId` drops/recreates the table (SQL Server can't turn a GUID key into an identity bigint). Open: confirm with Ashok that every upload carries the complete list (position-based delete depends on it).

**Update 2026-11-17 (user decision): BoomId is not needed on ShiftBoomCounter at all.** Counters must work for existing twin rigs (no Left/Right Boom rows, only Default) and new ones alike; `(Shift.RigId, SensorPosition)` already identifies the boom wherever one exists. A BoomId would be null for every existing rig, giving two answers to "which boom". Revisit only if booms become editable (positions reassigned) and history must be pinned. The temporary boom-creation-on-rig-create experiment was reverted by the user.
**The tablet's per-row `id` is not a boom id:** in the agreed JSON the drifter-Left id (`…5681`) and percussion-Left id (`…4322`) differ, but a boom id would be shared by both counters of one boom. So it is discarded (private set-only `[JsonProperty("id")] IgnoredTabletId`, Shared `8cdbade`); storing it as TabletBoomId was tried and removed.
**Graceful handling of old apps / two tablets:** old app (no arrays) → no rows, single Shift values as today, page falls back to single values ✔; one updated + one old tablet on the same shift → old upload leaves rows untouched ✔; **two updated tablets each sending only their own boom** → was a data-loss gap under "not sent = removed"; **fixed 2026-11-17: `ApplyBoomCounters` is upsert-only** — a position missing from an upload is never deleted (Ashok: missing = not entered). Accepted cost: a reading a driller clears stays stored. An empty array `[]` now changes nothing. Rows only go when the shift is deleted (cascade). Test: `A_reading_left_out_of_a_later_upload_is_kept`.

## Who owns the boom id: sensorPosition vs BoomId, and Guid vs long (2026-11-19, lead's question)
**Lead's question:** with counters, do we expect only a sensor position from the app, or would the app send a boomId back if we gave it one?

**1. What the app sends today is a reading id, not a boom id.** Three independent proofs:
- In the agreed JSON, drifter-Left and percussion-Left have **different** `id`s. A boom id would be the same for both counters of one boom.
- The app's own crash on 2026-11-18 was `SQLiteConstraintException: UNIQUE constraint failed: DrifterHours.id` in `DrifterHoursDao_Impl.insertAll`, called from `ShiftRepository.saveDrifterHours` (ShiftRepository.kt:2385). So `id` is the **primary key of the app's local `DrifterHours` row**, one per reading.
- The app's Kotlin model is `id: String, rigShiftId, hours: Long?, sensorPosition`, the shape of a reading row.

So it is the app's row id (a GUID because the app creates rows offline). It is correctly ignored (`IgnoredTabletId`, Shared `ShiftBoomCounter.cs`).

**2. The app cannot send a CORE boom id: it never receives one.**
- `Rig.Booms` is `[JsonIgnore]` (Shared `Rig.cs:94-96`, "Not serialised yet"), so `/sites/{id}/rigs` carries no booms.
- Even if it did, twin rigs only have the Default boom (position 0); Left/Right Boom rows don't exist.

So today `(Shift.RigId, sensorPosition)` is the **only** way to say which boom. It is also the convention every other per-sensor table already uses: `SensorState`, `SensorCalibrationData` and `Boom` itself.

**3. Lookout has no boom identity at all today.**
- `CutLookoutCommandModel` (Shared `CutLookout.cs:71-87`) sends `Id, CutId, RigId, DrillerId, SectionIndex, FaceCutType`, distances/directions, `MinIncl`, `ActionTime`.
- There is no `SensorPosition` or `BoomId`, and the stored `CutLookout` has none either (:12-34).
- It is posted on its own endpoint (`POST Development/PostCutLookout/bulk`), not inside the shift upload.

Whether a lookout must say which boom drilled it is a **product question, not yet asked**. `SectionIndex` already says where on the face. If yes, the same rule applies: add `sensorPosition` to the lookout contract (the app knows which sensor it is on) and resolve `(RigId, SensorPosition)` → boom on the server. That is the same pattern as counters, with no boom ids on the tablet.

**4. Guid vs long: who creates the row decides the key type, not "consistency".**
- **`Shift` is a Guid (`BaseGuidModel`)** because the **tablet** historically created shifts offline: non-generated shifts from 5.0.x apps (`ShiftScheduleService.ApplyLegacyShiftIdentity`). A client creating rows with no server needs ids that can't collide, which means a Guid.
- **Generated shifts** are created by CORE (`GenerateUpcomingShifts`). The tablet just stores and echoes the id it was given; it would work the same with a long.
- **Booms are only ever created by CORE**: `DrilledByBoomAssignment` on rig save, and later a web UI. That is the same situation as `Rig` (`long`, e.g. 366) and `Driller` (`long`, e.g. 3067), which the tablet already receives at login and echoes back.

So **no need to change `Boom.Id` to Guid.** It would only cost a migration of `Booms` and of `Hole/Ream.DrilledByBoomId`, for no gain.

**5. When a BoomId would become worth it** (and how): only if booms become **editable or reassignable**, for example a boom moved to another rig or a position swapped, and history must stay pinned to the physical boom. Then:
- CORE serialises `Rig.Booms` (`long` id + position) in the rig sync;
- the app stores them like rigs and drillers and echoes `boomId`;
- the server still validates it against `(RigId, SensorPosition)`.

Until then, `sensorPosition` is equivalent and already agreed.

## Design subtleties & gaps the one-line design does not answer
1. **Counter vs duration.** Two different numbers a machine can report:
   - **Hour-meter reading (counter):** the running lifetime total shown on the machine's meter, like a car odometer. It only goes up. Start of shift 1203 h, end of shift 1205 h.
   - **Per-shift duration:** how long the thing ran *during this shift* — the difference, e.g. 2 h, or "1h 11m".
   The mockup wants the duration. The test payload's `EngineHours: 1203` (`shift.json:7`) can't be 1203 hours in one 12-hour shift, so it is almost certainly a meter reading. From one whole-hour reading you can't get "1h 11m": you'd need start and end readings (and finer than whole hours). Either the tablet sends per-shift durations per boom (stating the unit: minutes or seconds), or it sends start/end readings and the server subtracts. Must be decided with the app team before any schema.
2. **Tablet contract.** The tablet doesn't know server BoomIds → send `SensorPosition` (1/2) per counter; server resolves `(RigId, SensorPosition)` → BoomId. Shift sync now lives in `Minnovare.Core.Services/ShiftSync/ShiftSyncService.cs:77` (`SaveShiftAsync`); children there are upserted by Id and **hard-deleted when missing** per TabletId (`:448-456`). A counter child must follow that rule or be treated as a header field.
3. **Left/Right booms don't exist.** Who creates them: auto-create on first sync that reports position 1/2, a migration for `RigType.TwinBoomJumbo`, or admin UI? And what happens to the twin rig's existing position-0 boom (its backfilled holes point to it) — 3 booms on a 2-boom rig?
4. **Meaning of the old Shift fields for twin rigs.** Keep as rig total (sum)? Old tablets, ProdOp, the shift CSV export (`ShiftsController` CSV block), the Shift Integration customer API (`Models/ShiftIntegration/ShiftIntegrationMapper.cs:27-29, 54-56`) and the Edit Shift page (`core-web/.../ShiftEdit.razor:32-46`) all read/write the single values.
5. **Engine hours.** Design keeps them per rig — matches the ticket text and mockup (single Engine value). The AC comment's "Engine (?)" should be closed with the tester as "single".
6. **Twin detection.** Drive the UI from data (counters with position 1/2 present), not from `RigType` — the design plans to collapse `RigType` (`rig-data-boundaries-design.md:264`).
7. **Single-boom rigs** (incl. ProdOp): no counters needed; fall back to Shift fields. Keeps acceptance scenarios 2 and 3 unchanged.

## Questions asked
- 2026-11-13 — "Is ShiftBoomCounters already implemented, or only in the design doc?" → Only in the doc (one table row); no code on any branch of API or Shared. See *What exists only in the design doc*.
- 2026-11-13 — "What is ShiftBoomCounters for and why does it matter for the shift report?" → Per-boom home for drifter/percussion hours; without it there is no L/R data to show. See *How it would feed the shift report*.
- 2026-11-13 — "Does the design make sense / what else must be considered?" → Direction is right (one Shift per rig, boom children, engine stays on rig) but it's a one-liner; seven open points, the biggest being counter-vs-duration. See *Design subtleties & gaps*.

- 2026-11-13 — "The lead and app team agreed the JSON already — can you see the boom ID in core sync?" → No. Boom fields are `[JsonIgnore]` and the design says payloads are unchanged; no branch has a sync change. Ask the app team for the full Shift sync JSON example. See *What exists in code*.
- 2026-11-13 — "What do counter vs duration / hour-meter reading mean?" → Odometer-style lifetime total vs time used this shift. See gap 1.

- 2026-11-13 — "Is the boundary design doc the final version — can I just implement each point?" → No; §8 lists 8 open decisions and Phase 0 is "decide first". For MC-1837 only decision 7 + the tablet JSON matter. See *Is the design doc final*.
- 2026-11-13 — "Can you make those decisions now?" → Proposed all 8 with evidence; 3, 4, 7 are technical, 1, 2, 5, 6 need lead/product, 8 needs the app team. Only 6 (Productive Time) and 7 touch MC-1837. See *Proposed answers*.
- 2026-11-13 — "Which of the three rig-boundaries docs matters for the shift report?" → analysis = survey, design = plan, drilling-activity = build record of one piece. MC-1837 needs design §5/§8; the build record only for per-boom drilled length. See *The three docs*.
- 2026-11-13 — "Does the report need drilled length per boom? Is the implemented work useless to us?" → No per-boom drilled length (only Perc/Drifter L/R). The query boundary is irrelevant; Boom table + ShiftSyncService are the foundation we build on. Blocker = tablet JSON + L/R boom creation, not a §8 decision. See *MC-1837 scope check*.
- 2026-11-13 — "ShiftSyncService is implemented — so L/R percussion/drifter hours are good to go?" → No. It is the old shift-save code moved into a service; it saves the single int hours only. See *What ShiftSyncService is*.
- 2026-11-16 — "Definitive list: what does MC-1837 still need that isn't implemented or decided?" → Of the §8 decisions, only #7 matters and it's decided. #6 (productive time) is not a blocker: the ticket only moves the existing field. "§5" is the doc's section 5 table (`:259`), not decision 5. Not built: ShiftBoomCounters table, sync change, report data, (L)|(R) UI. Not answered by the doc: tablet JSON, who creates L/R booms, what the single Shift hours mean on twin rigs, engine single, and whether the backend work is in this ticket.
- 2026-11-16 — "Can you give me the current shift sync JSON?" → `POST Shifts/{tabletId}` body = `Minnovare.Core.WebApi.Tests/CoreSync/Payloads/shift.json`; no boom fields. It is reconstructed, not a real tablet capture, so the hour values are not evidence of counter vs duration (correction to earlier claim).
- 2026-11-16 — "Here is the agreed JSON — is `hours` really minutes?" → Unlikely minutes (5000 min = 83 h > one shift). Most likely seconds of use this shift, or a meter reading; confirm with app team. See *Agreed tablet contract*.
- 2026-11-16 — "App lead says 'just a LONG' — how do I read that?" → The tablet forwards a raw value with no unit of its own. Store it as-is; the display unit for "#h ##m" must come from whoever knows the rig's data. See *Agreed tablet contract*.
- 2026-11-16 — App lead: "like a distance meter in our cars" → It's an odometer-style reading. The mockup's "1h 11m" needs either a format change (show raw) or a delta between shifts. Product decision. See *Agreed tablet contract*.
- 2026-11-16 — "'Old mechanism remains, app sends updated info too' — single boom = one item at position 1?" → Old fields still sent plus the arrays; missing sensors are omitted. Single-boom jumbos may be labelled Left or Right (local data), so detect twin by rig type, store SensorPosition on the row. See *Agreed tablet contract*.
- 2026-11-16 — "Are the existing Shift hours the same type, and does the page already convert them to time?" → Same kind of value (`int` vs app `Long`); the page shows them raw (5 / 12 / 9). No conversion exists, so raw L/R = same mechanism. See *Agreed tablet contract*.
- 2026-11-16 — "How does the logic tell twin vs single vs twin with one boom, when I don't know exactly what the JSON contains?" → Saving never decides (stores whatever arrives); the page decides by rig type + presence of rows. See *How every payload shape is handled*.
- 2026-11-16 — "Do we need TabletId on the boom counters? Can we remove it?" → Keep it: on generated shifts posted by two tablets it stops one tablet's upload deleting the other's readings (`ShiftSyncService.cs:573`). See *Why ShiftBoomCounter has a TabletId*.
- 2026-11-16 — "GetShiftDetailReportDisplayAndExport is for the future export, not this ticket, right?" → No: it also feeds the page via GetShiftDetailsReportRenderData, so its Include is needed now; only the CSV text is export-only. See *Which API feeds the page vs the export*.
- 2026-11-16 — "Are the left/right drifter and percussion values actually saved? Not in the Shift table?" → Yes: one row per boom per counter in `ShiftBoomCounters` (CounterType + SensorPosition + Hours, FK ShiftId); the Shift table keeps only the single EngineHours/DrifterHours/PercussionHours. Two C# subclasses = one table (TPH), they only tell the two JSON arrays apart.
- 2026-11-17 — "Explain in detail what CleanBoomCounters does" → validates/stamps one posted array before the shift is added; skips bad rows with warnings; null vs [] vs all-bad have different meanings. See *CleanBoomCounters step by step*.
- 2026-11-17 — "Tablet has very strict rules, don't overcomplicate" → validation dropped; method now only stamps ShiftId/TabletId. See *StampBoomCounters*.
- 2026-11-17 — "Ashok says no info = driller didn't fill; tablet uses RigType — how does our logic work?" → Same rule as ours: RigType decides twin/single; missing side = not entered ("-"). See note above *StampBoomCounters*.
- 2026-11-17 — "What does ApplyBoomCounters do?" → upsert by id, then delete this type's rows not sent; null = untouched. See *ApplyBoomCounters step by step*.
- 2026-11-17 — "Why `!shift.IsGenerated || c.TabletId == tabletId` in the delete query?" → Not generated (tablet-created shift, one tablet) = condition always true → consider all rows. Generated (schedule-created, shared id, several tablets can post) = only this tablet's rows, so one tablet can't delete another's. Same guard as HandoverNotes/Consumables/DrillerShifts (`ShiftSyncService.cs:456,459,466`). See *Why ShiftBoomCounter has a TabletId*.
- 2026-11-17 — "Why exactly is row B deleted in the ApplyBoomCounters example?" → drifter array was sent ([A]); RemoveUnlinkedItems takes this shift's stored drifter rows (A, B), linkedIds = {A}; B is not in it and not archived → Remove. C is percussion (other Set<T>) and the percussion array wasn't sent, so untouched. See *ApplyBoomCounters step by step*.
- 2026-11-17 — "Why does linkedIds only contain A, when B was sent earlier?" → linkedIds is built from *this* upload only (`linkedItems.Select(i => i.Id)`, `ShiftSyncService.cs:553`), never from history. Each sync is a full snapshot of the shift; the server makes the DB match the latest snapshot. Assumption: the app sends the complete current list every time (as for consumables/driller shifts), not only changed items — if it sent deltas, omitted rows would be wrongly deleted. Worth confirming with the app team.
- 2026-11-17 — "Every rig has a default Boom — should ShiftBoomCounter get a BoomId?" → Yes, but in the Left/Right boom-creation ticket, not now: today a twin rig only has its default boom (SensorPosition 0, `BoomMigrationSql.cs:22`), so a Left/Right reading has no boom to point at (BoomId would be null or wrong). The link is already derivable: Shift.RigId + SensorPosition → Booms (unique `(RigId, SensorPosition)`, `ApplicationDbContext.cs:244`). Later: nullable `BoomId` FK (ClientSetNull, like `Hole.DrilledByBoomId`), set server-side in StampBoomCounters from (RigId, SensorPosition), backfill with the same UPDATE…JOIN pattern the lead used for holes/reams (`BoomMigrationSql.cs:31-36`); keep SensorPosition as the tablet contract key. Benefit: pins history if a rig's booms are reconfigured.
- 2026-11-17 — "Is linking Boom to ShiftBoomCounter necessary? What about existing rigs/data?" → Not strictly: (Shift.RigId, SensorPosition) already identifies the boom by join. Worth it only if booms can be reconfigured (history pinning) or for one per-boom join key with holes/reams. Existing data: old shifts have no counter rows (nothing to backfill); twin rigs need Left/Right booms created first; trap — single-boom jumbos' sensors report Left/Right but their only boom is position 0, so a position join finds no boom unless counters/booms agree on the position convention.
- 2026-11-17 — "Rows have their own ids and a tablet can run twin or single rigs — do we still need TabletId?" → Yes: TabletId has nothing to do with rig type. Row ids answer *which row to update*; TabletId answers *which stored rows this upload is responsible for*, used only to decide deletions on generated shifts where two tablets post the same shift id. Without it, tablet B's upload deletes tablet A's readings for a boom B's driller left blank. Server-filled, so no cost to the app.
- 2026-11-17 — "From first principles: TabletId? BoomId now?" → TabletId removed (readings belong to the boom, not the tablet); BoomId deferred (no correct value exists yet, fully derivable later). See *Design decisions from first principles*.
- 2026-11-17 — "What is CounterType used for?" → EF's TPH discriminator (shadow column, not on the C# class): stores "Drifter"/"Percussion" so one table holds both subclasses; EF uses it to create the right subclass on load, to filter `Set<ShiftBoomDrifterHours>()` (`WHERE CounterType='Drifter'`) and so fill the right Shift list; it's also in the unique key so a boom has one drifter AND one percussion row.
- 2026-11-17 — "Do we need BoomId at all? Is the tablet's id a boom id? Can we handle old apps / two tablets?" → No BoomId; tablet id isn't a boom id (differs per counter type) → discarded; old apps fine; two updated tablets each sending one boom would delete each other's reading under the current delete rule. See the update above *Design subtleties*.
- 2026-11-17 — Decided: upsert-only. An upload adds/updates the positions it contains and never deletes others.
- 2026-11-19 — Lead: "Will the app send just sensor position, or a boomId if we give it one?" Also: is lookout covered, should Boom.Id be a Guid like ShiftId? → The app's `id` is its own reading-row PK (proved by different ids per counter and by the `DrifterHours.id` crash), and the app never receives CORE boom ids (`Rig.Booms` is `[JsonIgnore]`). So sensorPosition is the only boom identity today and it's sufficient. Lookout has no boom/sensor field yet (product question; if needed add sensorPosition). Keep `Boom.Id` long: Guid is only needed for rows a client creates offline. See "Who owns the boom id".

## Related
- [[2026-09-03 Sync After Login Endpoints Feature Explained]]: generated shifts, so one ShiftId per rig per slot and re-syncs land in the same shift
- [[2026-08-05 Shift Report Drilling Details Generic Table Implementation]]
- [[2026-11-02 Development Cut Grade Sync Feature Explained]]
