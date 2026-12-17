---
date: 2026-12-15
updated: 2026-12-15
source: Claude Code
project: both
tags: [domain-knowledge, system-status-dashboard, twin-boom, sensor-errors, calibration, blazor]
---

# System Status — what happens when you unfold a rig row

> **Takeaway:** Sync, calibration state and the rig's error badge are all loaded **once, when the page opens** (`GET Rigs/RigStatusSummaries`). Unfolding a row adds very little. A Single Boom rig opens instantly and only then loads the **Calibration Deltas** tab (the other tabs load only when clicked). A **Twin Boom** rig is different: before the row opens, it **waits** for one extra call, the per-boom sensor error count (`GET SensorStates/Rig/{id}/ErrorCounts`). If that call is slow, nothing visible happens. If it fails, the exception is not caught and the click dies. That is why Twin Boom rows "did not unfold".

## The business reality being modelled
- One row per rig. Three icons: **calibration** (error / out of date >28 days), **sensor errors** (number of unread error alarms), **sync** (no tablet sync for >14 days).
- A Twin Boom jumbo has two drill booms, each with its own sensors and its own calibration. So when opened, it shows two **boom rows** (Left, Right) with their own calibration and error icons. There is no sync icon on boom rows: one tablet syncs both booms.

## Page load (before any click), `SystemStatusDashboard.razor.cs`
- `OnInitializedAsync` (`:89-116`) loads sites, compliance states, then `LoadStatusData()`.
- `LoadStatusData` (`:127-168`) makes **one** call, `RigRepository.GetRigStatusSummaries()` (`:129`). From the `RigStatusSummary` record of each rig it builds:
  - `LastSyncDate` → sync icon
  - `CalibrationState` + `LastCalibrationUpdate` → calibration icon
  - `SensorErrorCount` → rig error badge
  - `BoomCalibrations` → each boom's calibration (Twin Boom)
- So **sync and calibration are never fetched on unfold**. They are already in memory.

## Clicking a rig row: `ToggleRig` (`:176-186`)
1. Reads the user timezone (`:178`). It is local and cheap.
2. Flips `DisplayRigData[rig]` (`:179`). Nothing is drawn yet.
3. **Twin Boom only:** `await LoadBoomErrorCounts(rig)` (`:180-183`, `:200-204`) → `GET SensorStates/Rig/{rigId}/ErrorCounts`.
4. Only after that, `StateHasChanged()` (`:185`), and the row opens.

### What opens
- **Single Boom:** `RigDetailsView` with `SensorPosition = null` (`.razor:346-367`).
- **Twin Boom:** `BoomRows` (`.razor:457-503`), two rows built by `BoomStatusInfo` (`.razor.cs:211-223`):
  - Calibration comes from `BoomCalibrations` (already loaded).
  - Errors come from `BoomErrorCounts` (the call in step 3). They default to 0 if missing.
  - Clicking a boom row (`ToggleBoom`, `:194-198`) opens a `RigDetailsView` for that boom only (`.razor:488-497`).

### Inside `RigDetailsView` (4 tabs; only the **active** tab renders: `TabPage.razor:1`)
| Tab | Loads when | Call |
|---|---|---|
| Calibration Deltas (default) | the details open | `RigRepository.GetRigCalibrationHistory(RigId)`, filtered to the boom client-side (`CalibrationCharts.razor.cs:62-64`) |
| Calibration Details Log | tab clicked | `GetSensorCalibrationLogData(..., SensorPosition)` (`CalibrationDetailsLog.razor.cs:66`) |
| Sensor Logs | tab clicked | `SensorStateRepository.GetAllByRig` + paged `GetSensorLogData` (`SensorLog.razor.cs:139`, `:290`) |
| Comments | tab clicked | `RigRepository.GetRigComments` (`RigsDashboardComments.razor.cs:37`) |

## The error-count call (API)
`SensorStatesController.GetSensorErrorCountsByRig` (`SensorStatesController.cs:71-93`):
- `SensorStates WHERE RigId = @rig AND AlarmState = Error GROUP BY SensorPosition`.
- It counts the rig's error rows **every time**; nothing is cached.
- It needs `IX_SensorStates_RigId` (created in migration `20200623072355_SensorState.cs:42`). On the local DB (2026-12 copy: ~4.5M rows, 1.7 GB) that index was **missing**, so it was a table scan: 1–2.4 s directly, and 7 s or a timeout through the app. Whether prod has the index is unknown (cloud DB, not checked).
- **Why it was missing locally (checked 2026-12-15):**
  - The code never removes it. No migration drops it; the only migration that touches `SensorStates` since then, `MC-443_Sensor_Position`, just adds a column. No raw SQL in the repo touches it either.
  - The local DB's `__EFMigrationsHistory` lists `20200623072355_SensorState` as applied, so the index was created and later removed by hand.
  - It is the **only** missing foreign-key index in the whole local DB (151 `IX_` indexes present; `SensorStates.RigId` is the one FK column with no index).
  - `sys.tables.modify_date` for `SensorStates` = **2026-06-24 11:24**. That is after the local DB was restored (`sys.databases.create_date` 2026-02-23), and no other table changed that day. So it was a one-off manual change on this machine. A common reason is dropping indexes to speed up a big DELETE on the table and forgetting to recreate them, but that is a guess.
  - No Claude/Codex session or vault note records it, and the SQL Server default trace only goes back to today. **Who and why cannot be proven.**
  - Implication: the drop happened locally after the restore, so the source DB (prod) most likely still has the index. The slowness was then a local-only problem, but the fix's "fail softly" part still matters for any slow or failed call.

## Why Twin Boom rows did not unfold
1. **Slow:** the row only opens after the count returns, with no spinner. It looks like the click did nothing.
2. **Failed:** `LoadBoomErrorCounts` uses `RunOrRefresh` (`Utils.cs:105-148`). It only redirects on 401/403; **any other error is re-thrown** (`:146`). `ToggleRig` doesn't catch it, so it is an unhandled exception in an event handler. In the debugger, VS paused there (2026-12 local session: API stopped at `SensorStatesController.cs:87`). In a deployed app, Blazor's unhandled-error handling takes over and the row stays shut.

## The fix (items 1–4 implemented 2026-12-15, uncommitted at the time; item 5 declined: the local index was dropped on purpose)
All in `SystemStatusDashboard.razor.cs` (web only). The API stays as it is. As built:
- `ToggleRig` calls `StateHasChanged()` before awaiting the load. Every opening reloads the counts, as before, so reopening never shows a stale cached count.
- `LoadBoomErrorCounts` does the following:
  - skips the call when the rig's summary count is 0
  - uses `TryRunOrRefresh`, and on failure adds the rig to `BoomErrorCountsFailed`
  - tags each load with a per-rig version (`BoomErrorCountsVersion`), so if loads overlap, only the latest answer is kept. This covers a slow load from opening the row finishing after the refresh that follows an acknowledge; without it, the slow load would overwrite the fresh count with the pre-acknowledge one.
- `BoomErrorBadge` gives the badge text: the count, "…" (loading) or "?" (failed), with a grey badge for the last two. This added two resx keys in all 7 files: "Loading sensor errors" and "Sensor errors unavailable".
- Not covered: the boom's "Sensor Logs (n)" tab title still shows 0 when the count is unknown (int parameter on `RigDetailsView`).

Original proposal:
1. **Open first, count after.** In `ToggleRig`: flip the flag, `StateHasChanged()` so the boom rows show at once, then load the counts and redraw. While loading, the boom badges show a placeholder (e.g. "…") instead of a false "0".
2. **Skip the call when it can't matter.** If the rig's `SensorErrorCount` (already loaded) is 0, both booms are 0, so there is no call. Most rigs, most of the time, have 0 errors.
   - Caveat: this trusts the summary count. It is the same number the rig badge shows, so the page stays self-consistent, even if the summary is stale (see the stale-badge fix comment at `:295-311`).
3. **Fail softly.** Use `TryRunOrRefresh` (`Utils.cs:167-178`; it still redirects on 401/403 and returns a result instead of throwing). On failure: log, keep the row open, and show the boom badges as unknown ("?"). Calibration is unaffected because it is already in memory.
4. **Load once per opening.** Don't refetch if counts are already present, except after an acknowledge or suppress. `RefreshRigStatusAsync` (`:230-256`) already refreshes them then.
5. **Separately (local DB only, needs OK):** recreate `IX_SensorStates_RigId` locally. Even better would be an index on `(RigId, AlarmState)` including `SensorPosition`, which would serve this query directly. That would be a new migration and a team decision.

## Design subtleties & edge cases
- Boom rows default to 0 errors when counts are missing (`:214`). A failed load today silently looks like "no errors" if it ever got past the exception. This is why the fix shows "?" instead.
- Error counts are only alarms with `AlarmState = Error`. Read or suppressed alarms don't count.
- `Undefined`-position errors (older app, or rig-level sensors) are in the rig total but on neither boom row. So Left + Right can be less than the rig badge.

## Questions asked
- 2026-12-15 — "When I unfold a row, what happens behind the scenes: only error counts? What about sync or calibration?" → Sync and calibration come from the page-load summary. Unfolding adds only the Twin Boom error count (blocking) and then the Calibration Deltas tab. See *Clicking a rig row*.
- 2026-12-15 — "Go into detail on the proposed fix" → See *Proposed fix*.
- 2026-12-15 — "We had this index, so why was it removed?" → Not by code: dropped by hand on the local DB on 2026-06-24 11:24, after the restore. Who and why is unknown. Prod most likely still has it. See *The error-count call*.
- 2026-12-15 — "Apply the fix except the index" → Done (items 1–4). See *The fix*.

## Related
- [[2026-05-19 System Status Dashboard Missing Sites Debugging]]
- [[2026-08-27 BTokenRefresh Feature Explained]] (what `RunOrRefresh` does on 401)
