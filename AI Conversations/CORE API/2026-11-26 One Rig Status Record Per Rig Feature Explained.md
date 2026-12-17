---
date: 2026-11-26
updated: 2026-11-26
source: Claude Code
project: core-web-api
tags: [domain-knowledge, rig-status-summary, migration, devop-v3, dv3-07, rig-health]
---

# One rig status record per rig: what the DV3-07 migration actually does

> **Takeaway:**
> - `RigStatusSummaries` is supposed to hold one row per rig: last sync, calibration state, sensor error count. The schema never enforced that, so some rigs collected several rows.
> - Migration `20261126041206_OneRigStatusSummaryPerRig` merges each rig's duplicates into one row and then makes `RigId` unique.
> - The non-obvious part: the row it keeps is the one the **screens already read**. That row was often **not** the one being written to, so the migration also brings its sync time and error count up to date before deleting the others.

## The business/physical reality being modelled
- A rig's status record answers three questions:
  - When did the tablet last sync?
  - Is calibration OK or in error, and when was the last calibration?
  - How many unread sensor errors does it have?
- The rig cards, System Status and the daily health email read it.
- The record should be one row per rig. It was modelled as a separate table with a non-unique foreign key (`IX_RigStatusSummaries_RigId`, `is_unique = 0` before the migration). Concurrent first syncs, or older code, inserted extra rows. See [[2026-08-04 Duplicate Rig Status Summaries Break Site Detail Page]].

## Why duplicates gave wrong values (the split between reads and writes)
- **Readers picked the "preferred" row:**
  - order: has `LastCalibrationUpdate`, then the latest `LastCalibrationUpdate`, then the highest `Id`
  - `RigStatusSummaryRepository.cs:54` (single rig) and `:60-67` (`GetPreferredSummary`, all rigs)
- **Writers updated whichever row SQL returned first**, typically the lowest `Id`:
  - the old `UpdateDetails` used `FirstOrDefault`, now replaced by `GetOrAddForRig` at `RigStatusSummaryRepository.cs:69`
  - the old private `UpdateRigSummary` in SensorStatesController
- So a sync time or error count could be written to a row that no screen ever showed.

## What the migration does, step by step
File: `Minnovare.Core.Database/Migrations/20261126041206_OneRigStatusSummaryPerRig.cs`

1. **Rank each rig's rows** (`:18-24`). Each row is numbered within its rig using `ROW_NUMBER() OVER (PARTITION BY RigId ORDER BY …)`, in the same order the readers use. Row number 1 is the keeper.
2. **Find the rigs that have duplicates** (`:25-27`, `GROUP BY RigId HAVING COUNT(*) > 1`). Rigs with a single row are not touched at all.
3. **Bring the keeper up to date** (`:28-33`). This is done only for rigs with duplicates:
   - `LastSyncDate` is set to the MAX across all of that rig's rows. `datetimeoffset` compares the actual instant, so mixed `+00:00` and `+08:00` offsets are fine.
   - `SensorErrorCount` is recounted from `SensorStates` where `AlarmState = 2`, i.e. `AlarmState.Error`, stored as an int (`SensorState.cs:37-47`).
   - `CalibrationState` and `LastCalibrationUpdate` are left alone. They already come from the row with the latest calibration, by the ranking rule.
4. **Delete the other rows** (`:35-42`): every row ranked 2 or below.
5. **Replace the index** (`:45-53`). The non-unique `IX_RigStatusSummaries_RigId` is dropped and recreated as unique. This matches the model config `HasIndex("RigId").IsUnique()` at `ApplicationDbContext.cs:535`. The order matters: creating the unique index before the delete would fail.
6. **Down** (`:57-68`) only restores the non-unique index. Deleted rows are not restored.

## Worked example (local database, rig 1, 2026-11-26)

| Id | LastSyncDate | CalibrationState | LastCalibrationUpdate | Rank |
|---|---|---|---|---|
| 1 | 2026-02-18 04:00 +00:00 | Okay | 2025-02-26 | 3 |
| 406 | 2026-08-10 11:52 +08:00 | Unspecified | NULL | 4 (no calibration date, so last) |
| 407 | 2026-08-10 11:42 +08:00 | Okay | 2026-08-08 | 2 |
| **408** | 2026-08-10 11:32 +08:00 | Okay | **2026-08-10** | **1, kept** |

- **Result:** row 408 is kept, with its calibration values unchanged.
- Its `LastSyncDate` becomes 11:52, taken from row 406, the newest sync of all four rows.
- Its error count is recounted (0).
- Rows 1, 406 and 407 are deleted. Overall, 407 rows became 404 for 404 rigs.

## What it deliberately does NOT do
- **It does not create rows for rigs that have none** (50 rigs locally).
  - A record is created on the first write, by `RigStatusSummaryRepository.GetOrAddForRig` (`:69`).
  - It is seeded with the last sync time from `DeviceSyncLogs`.
  - It does not back-fill, because rows that suddenly appeared would change which rigs show in the site filters (`SitesController.cs:832`).
- **It does not change calibration state.** Only the sync time and error count are refreshed on the keeper.

## Design subtleties & edge cases
- **Why keep the row the readers picked, rather than the latest-written one:** it means no screen changes because of the merge. The only differences come from values that were previously hidden on rows nobody read.
- **Daily email:** the Lambda (`DailyEmailGenerator/Lambda/src/Function.cs:64-65`) read **all** rows directly. A rig whose deleted duplicate said Error, or was overdue, can drop out of the email. That now matches the screens.
- **After the unique index:** two concurrent first-time creates for the same rig now fail at `SaveChanges` with a unique-key error. Before, they silently made a duplicate. This is rare; the tablet retries.
- **Last sync time only moves forward** after DV3-07 (`RigStatusService.RecordSync`). Check for future-dated `LastSyncDate` values before release. The release doc has the query.

## Questions asked
- 2026-11-26 — "Explain in detail what the OneRigStatusSummaryPerRig migration does" → see "What the migration does, step by step" and the worked example.

## Related
- [[2026-12-02 Rig Health Services and Calibration Tables Feature Explained]]
- [[2026-08-04 Duplicate Rig Status Summaries Break Site Detail Page]]: the duplicate-row symptom this fixes at the schema level
- [[2026-07-27 Stale Calibration Date and Rig Status Lost Update]]
- [[2026-11-25 Calibration Per Boom Feature Explained]]: DV3-08 adds per-boom calibration to this same record
- Release steps: `docs/rig-boundaries/calibration-per-boom-release.md`
