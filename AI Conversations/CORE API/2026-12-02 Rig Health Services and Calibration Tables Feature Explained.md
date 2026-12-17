---
date: 2026-12-02
updated: 2026-12-16
source: Claude Code
project: both
tags: [domain-knowledge, calibration, rig-health, rig-status-summary, twin-boom, devop-v3]
---

# Rig health services and calibration tables: what each one actually does

> **Takeaway:** Calibration data lives at three levels, each built from the one before:
> **raw readings** (`SensorCalibrations`) → **daily history with alarms** (`RigCalibrationSummaries`) → **the rig's current status** (`RigStatusSummaries` + `RigBoomCalibrationStatuses`).
> Three services own one step each:
> - `RigHealthService` receives the readings.
> - `CalibrationSummaryService` builds the daily history.
> - `RigStatusService` writes the current status, and is the only code that writes it.
>
> Twin boom didn't add a new level. It split each level by sensor position (Left/Right), so every boom is compared only with itself.

## The business/physical reality being modelled

- **What the sensor is.** Each boom carries an Opti-Box sensor that measures the boom's angles.
- **What a calibration is.** It tells the sensor how far it is off. The result is three offsets:
  - **Azimuth**: the compass direction offset
  - **Inclination**: the up/down offset
  - **Roll**: the twist offset
  
  The tablet records a calibration whenever the operator runs one and uploads it with the sync.
- **The two questions supervisors ask:**
  1. **Is the sensor stable?** If today's offsets jumped a lot from the previous calibration, the sensor may have been knocked or moved. That is an **alarm** (calibration error).
  2. **Is calibration up to date?** A sensor should be recalibrated at least every **28 days** (`Errors.CalibrationTimeoutThresholdDays`, Shared `Globals.cs:109`). Beyond that it is **overdue** (out of date).
- **Twin Boom rig:** two booms, two sensors, calibrated separately. Both questions must be answered **per boom**. Comparing Left's offsets with Right's would raise false alarms, because the sensors are different.

## The three tables (plus one)

| Table                                          | Level                           | One row is…                                                                                                                                                                                      | Written by                                                              | Read by (screen)                                                                                                                       |
| ---------------------------------------------- | ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `SensorCalibrations` (`SensorCalibrationData`) | **Raw**                         | One calibration exactly as the tablet sent it: rig, sensor id, **sensor position**, time, 3 offsets. Unique `(RigId, SensorPosition, DateRecorded)`.                                             | `RigHealthService.RecordCalibrationsAsync` (`RigHealthService.cs:37`)   | System Status → **Calibration Details Log** tab (`POST Rigs/GetSensorCalibrationLogData`, `RigsController.cs:2121`)                    |
| `RigCalibrationSummaries`                      | **Daily history**               | One day of one boom: that day's latest offsets, the **delta** from the same boom's previous day, three out-of-range flags, and `IsAcked` (suppressed). Unique `(Date, RigId, SensorPosition)`.   | `CalibrationSummaryService` (`CalibrationSummaryService.cs:32`, `:115`) | System Status → **Calibration Deltas** charts and the suppress checkbox (`GET Rigs/{id}/CalibrationHistory`, `RigsController.cs:2020`) |
| `RigStatusSummaries`                           | **Current status of the rig**   | One row per rig (unique since DV3-07): last sync time, sensor error count, rig-level `CalibrationState` (Okay/Error/Unspecified), rig-level `LastCalibrationUpdate`.                             | **Only** `RigStatusService` (`RigStatusService.cs`)                     | System Status icons, rig card (`GET Rigs/RigStatusSummaries[/{id}]`, `RigsController.cs:2033`, `:2083`)                                |
| `RigBoomCalibrationStatuses` (DV3-08)          | **Current status of each boom** | One row per rig status record and position: the boom's last calibration day and Okay/Error. The due date is computed as last + 28. Identity `Id`, unique `(RigStatusSummaryId, SensorPosition)`. | `RigStatusService.SetCalibrationStatus` (`RigStatusService.cs:39`)      | Rig card "(L) … \| (R) …" (`RigCardComponent.razor.cs`, `GetCalibrationDue`)                                                           |

**Why keep the levels separate?**
- **Raw** is the evidence, kept forever, one row per event.
- **Daily** is the analysis: deltas need a previous day, and suppressing an alarm needs a place to store the choice.
- **Status** is the quick answer for dashboards. You can't compute "is any boom overdue" for 400 rigs from raw rows on every page load.
- Each level can be rebuilt from the one below it: `POST Rigs/RebuildCalibrationHistory` rebuilds daily and status from raw.

### How `RigStatusSummaries` and `RigBoomCalibrationStatuses` relate (parent and children)

- **One status record per rig, one child row per boom.** `RigStatusSummary.BoomCalibrations` is a list (Shared `RigStatusSummary.cs:35`), mapped as an EF **owned collection** (`ApplicationDbContext.cs:540-550`):
  - Table `RigBoomCalibrationStatuses`, FK `RigStatusSummaryId` → `RigStatusSummaries.Id`.
  - Unique `(RigStatusSummaryId, SensorPosition)`: at most one Left, one Right (or one Undefined).
  - Owned means the boom rows have no life of their own: they always load with the parent and are saved through it, with no separate repository.
  - Twin Boom rig: 0–2 rows. Single-boom or production rig: one `Undefined` row (or none, if never calibrated).
- **The parent's calibration fields are derived from the children** (`RigStatusService.cs:72-77`):
  - `CalibrationState` = Error if any boom row is Error.
  - `LastCalibrationUpdate` = the earliest boom's `LastCalibrationDate`. On a Twin Boom rig it's **null unless both Left and Right rows exist** (`HasEveryExpectedBoom`, `:83-85`).
- **Where the rows are written: `RigStatusService.SetCalibrationStatus` (`RigStatusService.cs:55-67`), by changing the list.**
  - `status.BoomCalibrations.Add(...)` inserts a row, setting `boom.LastCalibrationDate` and `boom.CalibrationState` updates it, and `RemoveAll(...)` deletes it. EF writes these changes on the caller's `SaveChanges`.
  - No repository, no DbSet. The table name appears only in the mapping (`ApplicationDbContext.cs:542`), so search for `BoomCalibrations` or `BoomCalibrationStatus`, not `RigBoomCalibrationStatuses`.
  - The only other writer is the one-off migration SQL (`BoomCalibrationStatusMigrationSql.cs:35`).
  - **`RigStatusService` never calls `SaveChanges`, on purpose.** `status` is tracked: it is either loaded with a tracking query (`RigStatusSummaryRepository.cs:51-52`) or new and attached (`:79`). Its list changes are written by the caller's single save, in the same transaction as the daily summaries:
    - upload: `RigHealthService.cs:68`
    - suppress: `RigsController.cs:2220`
    - rebuild: `RigHealthService.cs:92`
- **Each child's due date is not stored.** `CalibrationDueDate` = last + 28 days, computed (Shared `BoomCalibrationStatus.cs:22`, ignored by EF at `ApplicationDbContext.cs:549`).
- **Who reads which:**
  - System Status icons use the **parent** (`LastCalibrationUpdate`, `CalibrationState`).
  - The rig card uses the **children** for "(L) … | (R) …".

| What the record holds (Twin Boom rig) | Card shows (`RigCardComponent.razor.cs:190-228`) |
|---|---|
| No boom rows, no rig date (new rig) | (L) Not Yet Calibrated \| (R) Not Yet Calibrated |
| Left row only, rig date null | (L) date + state \| (R) Not Yet Calibrated |
| Left + Right rows, rig date = earlier | (L) date + state \| (R) date + state |
| **No boom rows but a rig date** | **The old single date (fallback)**. The new code never produces this state: only data written outside the app, or from before the release with no calibration rows behind it |

**`RigStatusSummaries` is not only about calibration.** It also holds `LastSyncDate` (tablet syncs) and `SensorErrorCount` (sensor alarms from `SensorStates`). That is why it is the *rig* status record, and why it has its own writer service.

## The three services and how they call each other

```
Tablet POST Rigs/{id}/SensorCalibrations           Web: suppress tick      Admin: rebuild
        │                                                │                       │
        ▼                                                ▼                       ▼
RigHealthService  ── entry point for "rig health" requests (RigsController.cs:1664, :2213, :2234)
   │ 1. RecordCalibrationsAsync: save raw rows (skip duplicates)  → SensorCalibrations
   │ 2. hands the uploaded rows to ↓
   ▼
CalibrationSummaryService ── owns the daily history
   │ Rebuild / RebuildPosition: per uploaded boom, from the uploaded day on,
   │   recompute each day's summary vs that boom's previous day   → RigCalibrationSummaries
   │ SetCurrentAlarmsSuppressed: set IsAcked on each boom's latest day
   │ RebuildAllPositions: one-off rebuild of a whole rig (release step)
   │ 3. passes "each boom's latest day" to ↓
   ▼
RigStatusService ── the ONLY writer of the status record
     SetCalibrationStatus → RigBoomCalibrationStatuses (per boom) + rig-level state/date
     RecordSync          ← also called by drill plan, shift and drive syncs
     RecountSensorErrors ← also called by SensorStatesController and UpdateStatusSummary
```

| Service | In one sentence | Methods | Callers |
|---|---|---|---|
| `RigHealthService` (`RigHealthService.cs:17`) | The front door: what to do when calibrations arrive, when someone suppresses an alarm, and the one-off rebuild | `RecordCalibrationsAsync` `:37`, `SetCalibrationAlarmSuppressed` `:73`, `RebuildDevelopmentCalibrationHistory` `:76` | `RigsController` `:1664`, `:2213`, `:2234` |
| `CalibrationSummaryService` (`CalibrationSummaryService.cs:19`) | Turns raw readings into the per-boom daily history with deltas and alarms | `Rebuild` `:32`, `SetCurrentAlarmsSuppressed` `:53`, `RebuildAllPositions` `:70`, `RebuildPosition` `:115` | `RigHealthService` only |
| `RigStatusService` (`RigStatusService.cs:11`) | Writes the rig's one status record (sync time, sensor errors, calibration state per boom and per rig) | `CreateForNewRig` `:22`, `RecordSync` `:24`, `SetCalibrationStatus` `:39`, `RecountSensorErrors` `:94` | `CalibrationSummaryService`, `RigsController` `:290`, `:546`, `:1145`, `:2110`, `SensorStatesController` `:184`, `ShiftSyncService` `:95`, `DevelopmentSyncService` `:47` |

Why three services and not one:
- **`RigStatusService` is shared by things that have nothing to do with calibration** (shift sync, sensor states). Putting it inside `RigHealthService` would create a cycle: `RigHealthService` → `CalibrationSummaryService` → status.
- **`CalibrationSummaryService` is the algorithm.** It had a duplicate copy in the old `CalibrationPreProcessor` console tool, which was removed in DV3-06.
- **`RigHealthService` is the use-case layer** that `RigsController` calls. Before DV3-04, its logic lived in the controller.

## The rules, per level

**Daily history** (`RigCalibrationSummary.CalculateDeltas`, Shared `RigCalibrationSummary.cs:29-49`):
- **Deltas:** each day's azimuth, inclination and roll deltas compare that day's latest calibration with the **same boom's** previous day.
- **Azimuth wraps around the circle.** 200° → 0° is a 160° change, not 200°.
- **Azimuth and inclination flags are set together** from one check: how far the sensor's pointing direction moved. Any movement above ~0.7° (`0.0124` as a vector distance) sets both flags.
- **Roll** is flagged when it changes by more than 0.5°.
- **Suppressing** sets `IsAcked` on each boom's latest day (`CalibrationSummaryService.cs:53`). A rebuilt day with the same reading stays suppressed. A new reading shows the alarm again.

**Status** (`RigStatusService.SetCalibrationStatus`, `RigStatusService.cs:39-78`):
- **Each boom:** Error if its latest day is out of range and not suppressed. Its last calibration day is stored as midnight UTC, and its due date is that day + 28.
- **The rig** is the union of its booms:
  - **Error** if any boom is in Error.
  - **Last calibration = the earliest boom's date**, so the rig shows overdue as soon as either boom is.
  - **A Twin Boom rig with a boom never calibrated gets no date.** That reads as "out of date", the same as a rig that was never calibrated (`HasEveryExpectedBoom`, `:83`).
- **Old rig-wide summaries** (`Undefined`) are ignored when the rig also has Left/Right ones.

**Where "overdue" is decided.** It is not stored. Each reader compares the date with today:
- the System Status icon: `RigStatusInfo.CalibrationOutOfDate`, core-web `RigStatusInfo.cs:31-44`. No date means out of date.
- the rig card colours (`RigCardComponent.razor.cs`, `DueColor`):
  - red: past due
  - orange: within 2 days
  - green: otherwise

## Where each System Status tab gets its data (checked 2026-12-02)

The expanded rig row is `RigDetailsView` (core-web `Pages/Blazor/RigsDashboard/RigDetailsView.razor:13-28`). **Most reads skip the services**: the controller reads the table straight through `IUnitOfWork`. The services are only involved in the write paths (suppress, acknowledge).

| Tab                                             | Component (core-web)                   | API endpoint                                                                                                                                | Table read                                                                                                            | Service involved                                                                                                                                                                                                                          |
| ----------------------------------------------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Calibration Deltas** (charts)                 | `CalibrationCharts.razor.cs:57`        | `GET Rigs/{id}/CalibrationHistory` (`RigsController.cs:2020`)                                                                               | `RigCalibrationSummaries`: every boom's rows, drawn as one line until DV3-10                                          | Read: none. **Suppress checkbox** → `POST Rigs/ChangeCalibrationAckState` (`:2196`) → `RigHealthService.SetCalibrationAlarmSuppressed` → `CalibrationSummaryService.SetCurrentAlarmsSuppressed` → `RigStatusService.SetCalibrationStatus` |
| ↳ "Last Calibration Date" line under the charts | `CalibrationCharts.razor:15-27`        | from the System Status load (`GET Rigs/RigStatusSummaries`)                                                                                 | `RigStatusSummaries.LastCalibrationUpdate`                                                                            | none (read)                                                                                                                                                                                                                               |
| **Calibration Details Log**                     | `CalibrationDetailsLog.razor.cs:62,67` | `POST Rigs/GetSensorCalibrationLogData` (`:2121`), then `GET Rigs/{queryId}/GetSensorCalibrationLogQueryResults` (`:2156`)                  | `SensorCalibrations` (raw readings, newest first)                                                                     | none. Runs as a background query in `CachedQueryService` (start, then poll)                                                                                                                                                               |
| **Sensor Logs (n)**                             | `SensorLog.razor.cs:279-303`           | `POST SensorStates/GetSensorLogData` (`SensorStatesController.cs:188`), then `GET SensorStates/{queryId}/GetSensorLogQueryResults` (`:254`) | `SensorStates`: the sensor's own health messages (Sensor Ready, Disconnected, No Latitude…). **Not calibration data** | Read: none (`CachedQueryService`). **"Set Filtered Errors to Read"** → `POST SensorStates/UpdateFilteredSensorLogStates` (`:230`) marks them Read, then `RigStatusService.RecountSensorErrors`                                            |
| ↳ the "(n)" in the tab title                    | `RigDetailsView.razor:20`              | from the System Status load                                                                                                                 | `RigStatusSummaries.SensorErrorCount` (written by `RigStatusService.RecountSensorErrors`)                             | `RigStatusService` (writer)                                                                                                                                                                                                               |
| **Comments**                                    | `RigsDashboardComments.razor.cs:37,45` | `GET Rigs/GetRigComments/{rigId}` (`:2253`), `POST Rigs/SaveRigComments/{rigId}` (`:2291`)                                                  | `RigComments`: one free-text comment per rig                                                                          | none                                                                                                                                                                                                                                      |

**Sensor Logs vs calibration:** `SensorStates` is a fourth kind of data. These are the sensor's own status messages, not calibration offsets:
- Each message has an **alarm state**: NoIssues, Error, or Read (acknowledged).
- The count of Error states is the green or yellow badge, and the "(n)" on the tab.
- `RigStatusService.RecountSensorErrors` keeps that count in the status record.

## Before vs after twin boom

| | Before (rig-level) | After (per boom, DV3-04…08) |
|---|---|---|
| `SensorCalibrations` | Position stored but ignored. Unique `(RigId, DateRecorded)`, so Left and Right at the same instant lost one row | Unique `(RigId, SensorPosition, DateRecorded)`: both kept |
| `RigCalibrationSummaries` | One row per rig per day, from whichever sensor reported last. Deltas could compare Left with Right, which gave false alarms | One row per rig, **boom** and day. Each boom compared only with itself |
| `RigStatusSummaries` | Several writers, duplicate rows possible. Calibration date = the latest summary | One writer, one row. Rig level = union of booms (any Error; earliest date) |
| `RigBoomCalibrationStatuses` | — | New: each boom's last date and state, for the rig card |
| Production rigs | Position Undefined | Unchanged: one Undefined "boom", same results |

## Worked example (Twin Boom rig, local test 2026-11-30 / 12-01)

1. **First upload.** Rig JB200 (344) uploads Left 10° on 01/10 and Right 200° on 10/10.
   - **Raw:** 2 rows.
   - **Daily:** Left 01/10 and Right 10/10, each with delta 0, because there is no previous day.
   - **Status:**
     - Left: last 01/10, due 29/10, Okay.
     - Right: last 10/10, due 07/11, Okay.
     - Rig: Okay, date 01/10 (the earliest boom).
   - **Card:** "(L) 29/10/2026 Overdue | (R) 07/11/2026 Overdue".
2. **Tablet calibrates both booms on 01/12** at 0°.
   - **Raw:** 2 more rows.
   - **Daily:**
     - Left 01/12: azimuth delta −10°, flagged.
     - Right 01/12: delta 160°, flagged (wrap-around).
   - **Status:** both booms Error, last 01/12, due 29/12. Rig: Error, date 01/12.
   - **Screens:** System Status shows the yellow icon "Calibration Error". The card shows "(L) 29/12/2026 Current | (R) 29/12/2026 Current": the card shows due dates, not alarms.

## Design subtleties & edge cases
- **Due date vs alarm are independent.** A rig can be Current and in Error (example step 2), or Overdue and Okay. The System Status tooltip shows Error first.
- **The status table must exist.** EF loads `BoomCalibrations` with every `RigStatusSummary` query. Without the DV3-08 migration, every status read fails.
- **The `RigStatusSummaryId` column** in `RigBoomCalibrationStatuses` is the status record's `Id`, not the rig id. For rig 344 it is 319. Join through `RigStatusSummaries.RigId`.
- **Sync time only moves forward.** A new rig gets its status record when it is created. Sensor error counts are always recounted on the server; the web page's number is ignored.

- **`SensorCalibrationsStage = "RigsController/GetSensorCalibrations"`** (`RigHealthService.cs:21`) is a label for the sync trail, not logic.
  - Each newly saved calibration calls `IDeviceSyncRecorder.RecordStage(...)` (`RigHealthService.cs:127`), which does two things (`DeviceSyncRecorder.cs:33-112`):
    - **It keeps the tablet's sync session up to date** in `DeviceSyncLogs`, the source of each rig's "Last Sync" time.
    - **It adds a row to `DeviceSyncProgress`** with `SyncStage` = this label, the sync ID and the time.
  - No code reads `SyncStage`. It is a diagnostic trail for support and developers, queried with SQL to see which steps a tablet sync went through.
  - **The name is deliberately unchanged.** The upload used to live in a controller method once called `GetSensorCalibrations`, even though it is a POST, and keeping the label lets old and new trail rows be queried together.
  - A resent calibration that is already stored records no stage.

- **A rig date with no calibration data isn't repaired by the release steps.** Both build boom rows *from* calibration data:
  - The DV3-08 migration builds them from `RigCalibrationSummaries` and only fixes the rig date of rigs that got a row (`BoomCalibrationStatusMigrationSql.cs:21-65`).
  - `RebuildCalibrationHistory` returns early for a rig with no `SensorCalibrations` (`CalibrationSummaryService.cs:84-88`).

  A Twin Boom rig that has a `LastCalibrationUpdate` but no summaries or calibrations therefore keeps the date, and its card shows the single-date fallback.
  - Seen on Testing (2026-12-15): Freeport's 16 Twin Boom rigs were load-test data, all with date 2026-09-16 and no calibrations. Fixed there by setting the date to NULL.
  - Before the production release, count such rigs there. 0 means nothing to do. More than 0 means the rebuild should also clear the date in this case.

- **The rig-level values are derived in code only, never in the database.** There is no trigger or computed column; only `RigStatusService.SetCalibrationStatus` recalculates them (`RigStatusService.cs:72-77`). Editing a `RigBoomCalibrationStatuses` row by hand therefore leaves `RigStatusSummaries` unchanged:
  - The rig card, which reads the boom rows, shows the new date.
  - System Status, which reads `LastCalibrationUpdate`, still shows the old one.

  The edit is also temporary. The next `SetCalibrationStatus` (calibration upload, suppress tick, or rebuild) rewrites the boom row from the latest daily summary (`:64`). For a manual test, update the rig-level date in the same transaction using the same rule: the earliest boom's date, or NULL on a Twin Boom rig missing L or R.

## Questions asked
- 2026-12-02: "Explain RigHealthService, CalibrationSummaryService, RigStatusService, their relation, and what SensorCalibrations / RigCalibrationSummaries / RigStatusSummaries are for, before and after twin boom" → three levels (raw → daily → status), one service per step. See *The three tables* and *The three services*.
- 2026-12-02: "Which services serve the Calibration Deltas / Calibration Details Log / Sensor Logs / Comments tabs?" → Reads go controller → table directly (two use the CachedQueryService start-then-poll pattern). Services are only on the write paths: suppress (RigHealthService chain) and acknowledge sensor errors (RigStatusService.RecountSensorErrors). See *Where each System Status tab gets its data*.
- 2026-12-02: "What is SensorCalibrationsStage for?" → The label written to DeviceSyncProgress.SyncStage, the per-sync diagnostic trail, when a calibration is saved. No code reads it; the name is kept for continuity with older rows. See *Design subtleties*.
- 2026-12-16: "How are RigStatusSummary and RigBoomCalibrationStatus related again?" → Parent and owned children: one status record per rig, one row per boom. The rig-level state and date are derived from the boom rows; the card reads the rows. See *How RigStatusSummaries and RigBoomCalibrationStatuses relate*. The Freeport fallback case is under *Design subtleties*.
- 2026-12-16: "If I manually update a boom row's LastCalibrationDate, that won't affect RigStatusSummary, right?" → Right: the derivation runs only in code. The card and System Status then disagree, and the next SetCalibrationStatus overwrites the edit. See *Design subtleties*.
- 2026-12-16: "Where is RigBoomCalibrationStatus set? I can't find it in either service." → In `RigStatusService.SetCalibrationStatus`, through the owned list `status.BoomCalibrations` (Add / update / RemoveAll). The table name only appears in the EF mapping. See *How RigStatusSummaries and RigBoomCalibrationStatuses relate*.
- 2026-12-16: "`status.BoomCalibrations.Add(boom)` has no SaveChanges. Does it really hit the database?" → Yes, through EF change tracking. The caller saves once (upload, suppress and rebuild each have their own save point), so status and summaries commit together. See the same section.

## Related
- [[2026-11-25 Calibration Per Boom Feature Explained]]: the release, the back-fill, and the System Status icon logic
- [[2026-11-26 One Rig Status Record Per Rig Feature Explained]]: the DV3-07 migration
- [[2026-08-04 Duplicate Rig Status Summaries Break Site Detail Page]]
- [[2026-07-27 Stale Calibration Date and Rig Status Lost Update]]
- Repo docs: `docs/rig-boundaries/boom-identifier-decision.md`, `calibration-per-boom-release.md`
