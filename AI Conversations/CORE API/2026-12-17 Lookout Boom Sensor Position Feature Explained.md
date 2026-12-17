---
date: 2026-12-17
updated: 2026-12-17
source: Claude Code
project: both
tags: [domain-knowledge, lookout, twin-boom, devop-v3, sensor-position]
---

# Lookout boom (sensor position): what the feature actually does

> **Takeaway:** Each lookout carries the boom it was recorded on as `SensorPosition` (0 = Undefined/single boom or older app, 1 = Left, 2 = Right). CORE **does not decide** the boom: it copies whatever number the tablet sends, unchanged, into `CutLookout.SensorPosition`. The Lookout page shows a lookout only under the tab whose boom matches exactly. So "everything is on Left" always means the tablet sent 1.

## The business/physical reality being modelled
- On a Twin Boom jumbo each boom drills its own lookouts, and the app saves one default set of 15 per boom (one per face section 0–14) when a cut starts.
- The Lookout page must show each boom's set under its own tab (DV3-02).

## The configuration chain (tablet → database)
1. **Request.** The tablet posts `POST /Development/PostCutLookout/bulk` with a JSON array of `CutLookoutCommandModel`. Handled by `DevelopmentController.PostCutLookout` (DevelopmentController.cs:151-187).
2. **JSON to model.** Newtonsoft (Startup.cs:177) turns `"sensorPosition": 1` into `CutLookoutCommandModel.SensorPosition` (CutLookout.cs:95).
   - Enum `SensorPosition { Undefined = 0, Left = 1, Right = 2 }` (SensorState.cs:27-35).
   - A **missing** field stays `Undefined` (the enum's default).
   - **Where 1 becomes Left.** No code maps it. C# numbers enum members by declaration order when no values are written: `Undefined` = 0, `Left` = 1, `Right` = 2. Newtonsoft casts the JSON number 1 to the member with value 1. It also accepts the name `"Left"` (case-insensitive). The order of the members is therefore part of the tablet contract: reordering them would silently swap booms.
3. **Rig check.** `DevelopmentSyncService.ResolveLookouts` (DevelopmentSyncService.cs:251-259) only looks up the rig from `lookouts[0].RigId`, for the site access check. It does **not** look at the boom.
4. **The assignment.** `DevelopmentSyncService.SaveLookoutsAsync` (:261) loops over the lookouts. For each one it loads or creates the `CutLookout` by `Id`, and copies the fields, including `lookout.SensorPosition = lookoutCommandModel.SensorPosition;` (**DevelopmentSyncService.cs:282**). There is no defaulting, no Rig Type check and no inference.
5. **Storage.** The column `CutLookout.SensorPosition` is saved as the enum name: "Undefined", "Left" or "Right", via `EnumToStringConverter`, default "Undefined" (ApplicationDbContext.cs:638-642). Entity property: CutLookout.cs:28.

## Where it takes effect (database → screen)
- `LookoutDetails.razor.cs:137` (core-web): if every lookout of the cut is Undefined, the cut was saved by an older app, so no boom tabs are shown.
- `LookoutDetails.razor.cs:148`: otherwise each tab shows only lookouts where `SensorPosition == the selected boom`, and the face-section counts come from the same filter.

## Design subtleties & edge cases
- **Upsert by Id.** Resending a lookout with the same `Id` updates it, **including its boom**. So the app can fix a wrong boom by resending with the right `sensorPosition`.
- **`FaceCutType` is not saved.** `SaveLookoutsAsync` has no line for `FaceCutType` (it skips from :274 to :284), so the tablet's value is dropped. A separate gap.
- **`RigId` is not stored on the lookout.** It is only used for the access check; the rig comes from the cut.
- **Observed app bug (Dec 2026).** Cuts `d640943c…` (rig 343) and `537c342e…` (rig 366) each had 30 lookouts in two default sets of 15 (created about 0.1 s apart). All 30 were stored as Left, so the app sent 1 for the Right boom's set too.

## Questions asked
- 2026-12-17: "Is any sensor position involved in PostCutLookout/bulk, given that all 30 go to Left?" → Yes, the request carries it. CORE copies it as sent, so the tablet sent 1 for both sets. See *The configuration chain*.
- 2026-12-17: "Point out exactly where the lookout is saved with its sensor position" → DevelopmentSyncService.cs:282 inside `SaveLookoutsAsync`, reached from DevelopmentController.cs:178. See step 4.
- 2026-12-17: "Where does Left translate to 1?" → Implicitly. C# gives enum members 0, 1, 2 in declaration order, and Newtonsoft maps the number to that member. The database then stores the name "Left". See step 2.

## Related
- [[2026-11-25 Calibration Per Boom Feature Explained]]
- [[2026-11-13 Boom Entity and ShiftBoomCounters Feature Explained]]
- Roadmap ticket DV3-02 (lookouts per boom)
