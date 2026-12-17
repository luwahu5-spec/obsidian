---
date: 2026-12-15
source: Claude Code
project: core-web-api
tags: [debugging, ef-core, migrations, shared-submodule, release-3.0.0, cloud-dev]
---

# A Shared model change without its migration blocks every migration

> **Takeaway:**
> - A property added to a model in **Shared** is released as soon as any repo moves its Shared pointer past that commit, even mid-ticket.
> - If the matching migration in core-web-api isn't committed with it, **EF Core 9+ refuses to apply any migration** (`PendingModelChangesWarning`). Correct, unrelated migrations get stuck behind it.
> - Ship the model change and its migration together. Check for missing migrations on a **clean checkout**, not on your working copy.

## What happened (release/3.0.0, cloud dev, Dec 2026)
1. MC-1927 (Targets Set per boom) added `DevelopmentTargetSet.SensorPosition` in Shared (`c14b29c`, 9 Dec) for local testing.
2. Shared PR #227 merged it (`c944a92`). On 11 Dec, `b74d8e9 "Update the shared module references"` moved core-web-api's pointer to `c944a92`. `release/2.25` was then merged into `release/3.0.0` (PR #617).
3. The API side of MC-1927 (the setting in `ApplicationDbContext` and migration `20261209025956_TargetSetSensorPosition`) was still uncommitted, as sprint work.
4. Cloud dev's migrate step (`MigrationManager … up` → `MigrateAsync()`, `Migrator.cs:73`) failed with `PendingModelChangesWarning`. The four calibration-per-boom migrations stayed pending, even though they were correct and registered:
   - `SensorCalibrationPerSensorPosition`
   - `CalibrationSummaryPerSensorPosition`
   - `OneRigStatusSummaryPerRig`
   - `BoomCalibrationStatus`

## Why everything is blocked
Since EF Core 9, `Migrate()` first compares the code's model with the last migration's snapshot. If they differ, it throws **before applying anything**. It does not apply the good migrations and skip the bad one.

## How migrations reach an environment here
- **The cloud deploy runs them,** but not from anything in this repo. `bitbucket-pipelines.yml` only builds, tests and publishes. The API only migrates when started with `/seed` or `/reconfig` (`Program.cs`). Elastic Beanstalk config has nothing for migrations. The deployment tooling outside the repo runs the migrate step (`RunMigrator.ps1` → `MigrationManager … up`). Confirmed 15 Dec: after the fix was pushed and deployed, cloud dev's migrations were applied. Don't conclude "the deploy doesn't migrate" from the repo alone.
- **Tool**, run per environment (also by hand if needed), `Minnovare.Core.Database.MigrationManager`:
  - `dotnet run --project Minnovare.Core.Database.MigrationManager -- -e CloudDevelopment list` lists what is pending and applied.
  - `… up` applies **everything** pending.
- It reads the connection from AWS Secrets Manager `<Env>/SqlServer`. The database is named by `Environments.GetDbName` (CloudDevelopment → `MinnovareDev`).

## How to check a branch for a missing migration (no database needed)
- `dotnet ef migrations has-pending-model-changes --project Minnovare.Core.Database --startup-project Minnovare.Core.WebApi --context ApplicationDbContext`
- Run it on a **clean checkout** of the branch and its pinned Shared commit, for example a temporary `git worktree` at a **short path** (long Windows paths make `worktree add` fail).
- The working copy gives a false "all clear" when it has the uncommitted migration in it. That happened here.
- On clean 3.0.0, `migrations add` generated a single change, `AddColumn<int> SensorPosition` (default 0) on `DevelopmentTargetsSet`. Any other snapshot lines were EF Core 10 formatting, not schema changes.

## Rule going forward
- Adding or changing a property in a Shared model → commit its core-web-api setting and migration **before or together with** any Shared pointer bump.
- If the feature isn't ready, ship the migration on its own (a column with a default is harmless). Don't hold it back with the rest of the ticket.

## Related
- [[2026-12-15 System Status Row Unfold Feature Explained]] (same release, calibration per boom)
