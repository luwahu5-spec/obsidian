---
date: 2026-11-25
updated: 2026-12-02
source: Claude Code
project: core-web-api
tags: [domain-knowledge, calibration, twin-boom, devop-v3, rig-health]
---

# Calibration per boom: what the feature actually does

> **Takeaway:**
> - On a Twin Boom rig, each boom has its own Opti-Box sensor, calibrated separately. So the daily calibration history (`RigCalibrationSummary`) must be kept per rig **and sensor position**: a boom is only ever compared with itself.
> - The raw calibrations (`SensorCalibrations`) have carried Left/Right since 2024. Only the summaries were rig-level.
> - The non-obvious part is the **existing summary rows**. They were built from whichever sensor reported last each day, so no single position is correct for them. They must be rebuilt per position from the raw data, not labelled.

## The business/physical reality being modelled
- A **production rig** has one sensor. The Production Optimiser sends no sensor position, so CORE stores it as `Undefined`.
- A **Single Boom** development rig sends position 1 (Left).
- A **Twin Boom** development rig sends 1 and/or 2. The driller may calibrate only one boom, so an upload with only Left **does not** mean the rig is a Single Boom rig.
- **Rig Type decides how many booms are expected. The payload only says which boom this reading is for.**
- Each day's reading is compared with the previous day's. Too large a delta raises a calibration alarm, which a user can suppress (`IsAcked`).

### Basics: offset, delta, alarm, suppress
- **Offset.** Calibrating finds how far the sensor reads off the true angle, in degrees, for three angles: inclination (up/down tilt), azimuth (left/right direction) and roll (twist). These are `InclinationOffset`, `AzimuthOffset` and `RollOffset`. A healthy sensor gives nearly the same offsets every time.
- **Delta.** This calibration's offset minus the previous calibration's offset, for the **same sensor**. A small delta means the sensor is stable. A large one means it was knocked, came loose or was swapped.
- **Alarm.** Out of range when the tilt and direction change together by more than 0.0124 (roughly 0.7°), or roll changes by more than 0.5° (`RigCalibrationSummary.cs:46-48`). It shows on System Status, on the rig status and in the daily email.
- **Suppress** (`IsAcked`). A user reviewed the alarm and hid it.
- **Delta 0.** The first calibration has nothing to compare with, so its delta is 0 and it can never alarm. If a boom's earlier rows can't be found, its next reading is treated as "first", so a real jump is missed.
- **Why per boom.** The Left and Right sensors naturally have different offsets, for example 1.2° and −0.8°. Comparing Right today with Left yesterday gives a 2° "change" and a false alarm, even though both sensors are fine.

### What the old (pre-V3) apps actually sent (local prod replica, checked 2026-11-25)
- **Development rigs:** no `Undefined` calibrations at all. Real readings (MAC-address SensorIds) have **Right (2) since Sep 2024** on Twin Boom rigs, alongside Left.
- **It is not "always 1".** The old apps already labelled each boom. Example: rig 394 sent Left and Right 24 s apart on 25 Sep 2025.
- **Sensors move between booms.** The same SensorId appears as Right one month and Left another, e.g. `24:D7:EB:B7:A6:AA` Right in Sep 2024 and Left in Apr 2025. History is per boom position, not per device; a swap shows as a large delta (an alarm), which is correct.
- **Test data to ignore:** `FakeSensor`/`PostmanRaceTest` rows from Jun and Sep 2026, and the Nov 2026 tablet tests.

## The configuration chain
### The upload call path (checked 2026-12-02)
`RebuildPosition` is private and is only reached through the public `Rebuild` on the interface. Each class gets the next one through dependency injection (Startup.cs:309-311).
1. **Controller.** `RigsController.PostSensorCalibrations` (RigsController.cs:1650) handles `POST Rigs/{id}/SensorCalibrations`. It checks the rig and access, then calls `_rigHealthService.RecordCalibrationsAsync(...)` (:1664).
2. **Save the raw readings.** `RigHealthService.RecordCalibrationsAsync` (RigHealthService.cs:37):
   - saves each calibration via `SaveCalibrationAsync` (:58);
   - unique key `(RigId, SensorPosition, DateRecorded)` (ApplicationDbContext.cs:297), so Left and Right at the same instant are both stored;
   - a resend counts as saved.
3. **Rebuild the history.** It then calls `_calibrationSummaryService.Rebuild(rig, calibrations)` (RigHealthService.cs:66), the public method declared in ICalibrationSummaryService.cs:17.
   - `CalibrationSummaryService.Rebuild` (CalibrationSummaryService.cs:32) groups the upload by sensor position.
   - For each position it calls the **private** `RebuildPosition(rig, position, earliest uploaded day)` (:42, defined at :115).
   - It runs per position, in date order. A suppressed alarm is kept while that day's reading is unchanged.
4. **Update the rig status.** If anything was rebuilt, it calls `_rigStatusService.RecordSync` and `_rigStatusService.SetCalibrationStatus(rig, LatestPerPosition)` (CalibrationSummaryService.cs:48-49).
   - **Error** if any boom's latest day is out of range and not suppressed.
   - **Last calibration date** (rig-level) is the **earliest** boom's, as of DV3-08. The old `RigStatusSummaryRepository.UpdateDetails` path is gone.
5. **Response.** Back in the controller, the list of saved `DateRecorded` values is returned to the tablet.

The one-off `RebuildAllPositions` (CalibrationSummaryService.cs:98) is the only other caller of `RebuildPosition`.

## Where it takes effect: the release moment
- **Existing summaries get `Undefined`.**
  - The migration `20261125055054_CalibrationSummaryPerSensorPosition` adds a NOT NULL column with `defaultValue: "Undefined"`. EF scaffolds that so existing rows get some value; nobody chose it.
  - For production rigs `Undefined` is correct.
  - For development rigs it creates a phantom third history. On the 25 Nov 2026 local copy:
    - 17 development rigs had such rows;
    - 6 of them have an unsuppressed alarm as the latest row, which would keep the rig in Error permanently.
- **Why not just label the old rows Left?** An old row for a Twin Boom day may be the Right sensor's reading, and its delta may compare Left with Right (a false alarm).
- **The fix is a rebuild per position from the raw `SensorCalibrations`.**
  - Development raw data has no `Undefined` rows, so this is possible.
  - Carry an old suppression over to the rebuilt row whose date and calibration values match it.
- **`RigStatusSummary` is not touched by the migration.** The rig card, overdue colour and daily email keep showing the pre-release state until the rig's next upload, or until the release rebuild recomputes it.

## How the System Status calibration icon decides (core-web, checked 2026-11-30)

The icon and its tooltip are computed in the web app from the rig status record. The record carries the rig-level `CalibrationState` and `LastCalibrationUpdate`.
- **Out of date** (`RigStatusInfo.CalibrationOutOfDate`, core-web `Pages/Reports/Data/RigStatusInfo.cs:31-44`): true when the last calibration is more than 28 days ago, **or when there is no date at all**. So a rig that was never calibrated counts as out of date.
- **Icon** (`SystemStatusDashboard.razor.cs:480-486`): yellow ⚠ if the rig is in **Error** or **out of date**. Green ✓ only when it is neither.
- **Tooltip** (`SystemStatusDashboard.razor.cs:440-455`): "No Calibration Errors", or "Calibration Out Of Date" (out of date and no error), or **"Calibration Error"**. Error takes priority: a rig that is both in error and overdue shows only "Calibration Error".
  - "Calibration Error" does **not** mean overdue. It means the latest daily summary is out of range and not suppressed.
  - Example: a rig last calibrated 2024-12-10 with an unsuppressed out-of-range delta shows "Calibration Error". If it had no alarm, it would show "Calibration Out Of Date".
- **Calibration Deltas tab** (`CalibrationCharts.razor:15-27`): the line under the charts is red when the date is over 28 days old and green otherwise. When there is no date it shows the warning "No calibration date found. Check this data is valid."
- **Suppress checkbox**: only enabled when the rig is in Error.

**Rule for Twin Boom rigs (DV3-08, agreed 2026-11-30 with the test engineer's view):** the rig is green only when both booms are fine.
- In error if either boom is.
- Its date is the earliest boom's, so it turns overdue as soon as either boom is.
- If one boom has never been calibrated, the rig gets **no date**, so it shows "Calibration Out Of Date", exactly as a rig never calibrated does today.
- Each boom keeps its own date in `RigStatusSummary.BoomCalibrations` for the rig card.
- Code: `RigStatusService.SetCalibrationStatus` and `HasEveryExpectedBoom`. The back-fill is `BoomCalibrationStatusMigrationSql`.
- Side effect until DV3-10 shows boom rows: such a rig's Calibration Deltas tab shows the "No calibration date found" warning even though one boom has a date.
- Locally, 7 Twin Boom rigs are affected: 256, 278, 366, 400, 412 (Right only), 503 and 504.

## Why the DV3-08 migration back-fills (checked 2026-11-30)

- **The problem:** the new `RigBoomCalibrationStatuses` table starts empty. Per-boom statuses are normally written only when a rig uploads calibrations, or when someone suppresses an alarm.
  - Without a back-fill, every rig card would show "(L) Not Yet Calibrated | (R) Not Yet Calibrated" until each rig's next upload, which could be weeks away.
  - The rig-level date of Twin Boom rigs would also keep the old "latest boom" value.
- **What the back-fill does:** `BoomCalibrationStatusMigrationSql` works out each boom's status from data the database already holds, the latest daily summary per rig and position. It uses the same rules as `RigStatusService.SetCalibrationStatus`, so day one looks exactly as if every rig had just uploaded.
- **Not optional at runtime:** EF loads `BoomCalibrations` with every `RigStatusSummary` query. With the new API code and the migration not yet applied, every rig status read fails with "Invalid object name 'RigBoomCalibrationStatuses'", and that breaks the rig cards and System Status. The code and the migration must ship together.

## Design subtleties & edge cases
- **Twin Boom rig, only one boom ever calibrated.** Locally 7 Twin Boom rigs have Left calibrations and no Right one ever (e.g. 256, 278, 366).
  - The summary service only knows positions that have history, so today the rig looks healthy based on Left alone.
  - Only Rig Type can tell CORE that Right is expected and "Not yet calibrated" (DV3-08).
- **Rig calibrated before release, still in date.** After the per-position rebuild, each boom's history starts from its real past calibrations, not from release day. The question "did they calibrate both booms?" is answered from the data.
- **Rebuild changes the alarms.** Old cross-sensor deltas could be false alarms. Rebuilt per boom, some alarms disappear and others may appear. Product must decide whether the release recomputes `CalibrationState` (correct) or leaves it until the next upload.
- **Backfilling an earlier day clears suppression on the later days**, because their deltas change.

## Questions asked
- 2026-11-25: "Why does the migration set every existing summary to Undefined?" → It is EF's scaffolded default for a new NOT NULL column, not a design choice. It is wrong for development rigs; rebuild per position instead. See *Where it takes effect*.
- 2026-11-25: "A rig calibrated before release and not overdue: what happens when we ship?" → Rig status is unchanged until the next upload or the release rebuild. After the rebuild, each boom's own last calibration counts. A boom that was never calibrated is only detectable through Rig Type. See *Design subtleties*.
- 2026-11-25: "What does 'boom comes from the upload, not from Rig Type' mean?" → The code keys history by the position as sent and never reads `rig.RigType`. That is right for valid payloads (Left-only on a Twin Boom rig rebuilds only Left). Rig Type is needed to know which booms are *expected*, and to reject or normalise a position that doesn't fit the rig.

- 2026-11-25: "So what actually goes wrong if Rig Type isn't read?"
  - For a correct payload, nothing.
  - Gap 1: a Twin Boom boom that never sends anything is invisible, so the rig looks healthy. Fix in DV3-08: Rig Type gives the expected booms.
  - Gap 2: a position that doesn't fit the rig (production + Left, Single + Right, as on rig 467) silently starts its own history. Fix: log a warning in `RigHealthService`, and normalise only if the logs show it happens.
- 2026-11-25: "What is the rebuild, in plain words?"
  - Old summary rows have no boom, so the migration fills in "Undefined". New per-boom rows can't find an earlier row for their boom (delta 0), and a stale Undefined alarm is never updated again (permanent Error).
  - The rebuild throws away a development rig's old rows and recreates them per boom from the raw readings, which are already labelled. It runs automatically on the rig's first upload after release. See *Where it takes effect*.
- 2026-11-25: "Does one rig's upload rebuild every rig?" → No. The upgrade covers only the rig that uploaded: all its booms and all its days. Other rigs wait for their own upload. The normal path covers only that rig's uploaded boom, from the uploaded day onwards.
- 2026-11-25: "What does the rebuild actually do?"
  - It reads the **raw** `SensorCalibrations` table, never the old summaries. For each boom, it takes that boom's last reading per day, sorts the days, compares each day with the boom's previous day, and writes per-boom summary rows.
  - Rig 394 (local replica): its old 2024-11-30 row was Left's roll −176.4 compared with Right's −4.4, a false roll alarm. Rebuilt, Left is compared with Left (−176.4 → −176.4) and Right with Right (−4.4 → −4.4): no alarm.
- 2026-11-25: Rig card due dates per boom need only the latest raw reading per position, not the summaries, so they are correct from release day. The alarm needs rebuilt summaries. Because test engineers expect L/R instantly, a one-off rebuild of all development rigs at release fits better than rebuilding on each rig's next upload.

- 2026-11-30: "A never-calibrated rig says 'Out Of Date', but an old calibrated one says 'Calibration Error'. Why?" → Error and out of date are two separate checks; the tooltip shows Error first. The old rig's latest day has an unsuppressed out-of-range delta. Overdue alone would say "Out Of Date". Decision: a Twin Boom rig with an uncalibrated boom shows yellow (no rig-level date). See *How the System Status calibration icon decides*.
- 2026-11-30: "Why do we back-fill in the migration?" → Otherwise the new per-boom table is empty until each rig's next upload, so cards show Not Yet Calibrated. The new API code also fails to read rig status until the table exists. See *Why the DV3-08 migration back-fills*.
- 2026-12-02: "RebuildPosition is private; how is it called on upload?" → The call path is controller → `RigHealthService.RecordCalibrationsAsync` → public `ICalibrationSummaryService.Rebuild` → private `RebuildPosition`, once per uploaded position. See *The upload call path*.

## Related
- [[2026-12-02 Rig Health Services and Calibration Tables Feature Explained]]
- [[2026-11-13 Boom Entity and ShiftBoomCounters Feature Explained]]
- [[2026-11-26 One Rig Status Record Per Rig Feature Explained]]
- [[2026-07-27 Stale Calibration Date and Rig Status Lost Update]]
- [[2026-06-02 EF Core 8 Upgrade NullReference in ChangeCalibrationAckState]]
- Roadmap tickets DV3-04 … DV3-08; design doc `docs/rig-boundaries/rig-data-boundaries-design.md` §4.5
