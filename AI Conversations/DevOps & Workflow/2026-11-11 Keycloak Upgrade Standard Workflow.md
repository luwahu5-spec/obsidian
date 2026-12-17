---
date: 2026-11-11
source: Claude Code
project: infra (Keycloak)
tags: [devops, keycloak, upgrade, ecs, ecr, rds, sql-server, runbook, workflow]
---

# Keycloak upgrade — standard workflow (AWS ECS + RDS SQL Server)

> **Takeaway:** A Keycloak upgrade is a **one-way database migration**, so it is done as: prove locally → build a separate image tag → **rehearse on a restored RDS copy** → one maintenance window (stop old Keycloak → snapshot → database prerequisites → new task definition revision) → realm settings → tests. The rehearsal is not optional: on 2026-11-10 it caught the blocker that would have broken non-prod (Keycloak 26.8 needs **SQL Server 2019+**, we ran 2017). First used for **20.0.1 → 26.8.1, non-prod, 2026-11-11** — success. Local proof of concept: [[2026-11-04 Keycloak Local Upgrade Runbook]]. Theme image mechanics: [[2026-09-15 Keycloak Theme Deployment via Docker ECR ECS]].

## Our setup (as of 2026-11-11)

| Piece | Non-prod | Notes |
| --- | --- | --- |
| URL / realms | `https://cloak.minnovare.com` — coredev, coretest, corestaging, corelocal | Production is separate: `https://auth.minnovare.com`, realm `core` |
| ECS | cluster `keycloak-test`, service `keycloak-balanced`, Fargate, 1 task | Container name `keycloak-test`, port 8080 |
| Task definition | `first-run-task-definition` — **rev 3** = Keycloak 20 (`:latest`, 0.25 vCPU / 512 MB, kept for rollback); **rev 6** = Keycloak 26 (`:kc26-rc2`, 1 vCPU / 2 GB, live) | Task definition has **no environment variables** — every setting, DB login included, is baked into the image |
| Load balancer | ALB `test-alb`, target group `keycloak-targets` | Health check **`/realms/master`**, HTTP, traffic port, 200 (was `/`) |
| ECR | `220546320512.dkr.ecr.ap-southeast-2.amazonaws.com/minnovare/keycloak` | `latest` = Keycloak 20 (the service only pulls it on rev 3); `kc26-rc2` = Keycloak 26 live; `kc26-rc1` = wrong DB login, do not use; `pre-hexagon-new`, `pre-email-layout-fix` = older Keycloak 20 rollback images |
| Database | RDS `core-dev` (SQL Server **Web**, db.t3.large, 167 GiB) → database `KeycloakContainer` | Shared with MinnovareDev / MinnovareTest / staging. Engine **14.00 (2017) → 16.00 (2022)** on 2026-11-11 |
| DB login used by Keycloak | `minadmin` (RDS master user) | **Not** the `Staging/SqlServer` secret (`Core_Staging_26` = staging app login) |
| Image recipe | core-web-api `KeyCloak/Dockerfile.kc26` + `KeyCloak/themes/Hexagon-v2/` | Branch `keycloak-upgrade` — commit it |

## Phase 0 — Prepare (days before)

1. **Read the upgrading guide** for every version between current and target ([keycloak.org/docs/latest/upgrading](https://www.keycloak.org/docs/latest/upgrading/)). List removed options, theme changes, database requirements.
2. **Prove it locally** with the realm export → fresh container import ([[2026-11-04 Keycloak Local Upgrade Runbook]]). Proves realm config, sign-in, KcClient user management, theme.
3. **Theme:** rebuild/port the theme on the new version's base (`Hexagon-v2` = `keycloak.v2` + `HEXAGON:` blocks; login + email). Old themes are not carried into the image.
4. **Check database prerequisites** against the target version: supported SQL Server version (RDS → core-dev → Configuration → Engine version: 14 = 2017, 15 = 2019, 16 = 2022).
5. **Check the load balancer health check** returns 200 on the new version (Keycloak 26 answers `/` with 302; use `/realms/master`, which works on both). Change it **before** the window.
6. **Size the task** (Keycloak 26 needs ≥ 1 GB; we use 1 vCPU / 2 GB ≈ USD 43/month).

## Phase 1 — Build the image (no downtime)

```dockerfile
# KeyCloak/Dockerfile.kc26 (full file is in core-web-api) — key lines
ARG Keycloak_Version=26.8.1
FROM quay.io/keycloak/keycloak:${Keycloak_Version} AS builder
ENV KC_DB=mssql
ENV KC_TRANSACTION_XA_ENABLED=false
ENV KC_HEALTH_ENABLED=true
ENV KC_METRICS_ENABLED=true
RUN /opt/keycloak/bin/kc.sh build

FROM quay.io/keycloak/keycloak:${Keycloak_Version}
COPY --from=builder /opt/keycloak/ /opt/keycloak/
COPY ./themes/Hexagon-v2 /opt/keycloak/themes/Hexagon-v2
ARG Db_Url=""
ARG Db_Username=""
ARG Db_Password=""
ENV KC_DB_URL=${Db_Url}
ENV KC_DB_USERNAME=${Db_Username}
ENV KC_DB_PASSWORD=${Db_Password}
ENV KC_HOSTNAME=https://cloak.minnovare.com   # full URL, identical issuer
ENV KC_HTTP_ENABLED=true                      # TLS ends at the ALB
ENV KC_PROXY_HEADERS=xforwarded               # replaces KC_PROXY=edge (removed in 26)
ENTRYPOINT ["/opt/keycloak/bin/kc.sh", "start", "--optimized"]
```

Build and push to a **new tag** (never `latest`), taking the DB login from the current working image:

```powershell
& {
  $repo = "220546320512.dkr.ecr.ap-southeast-2.amazonaws.com/minnovare/keycloak"
  aws ecr get-login-password --region ap-southeast-2 | docker login --username AWS --password-stdin 220546320512.dkr.ecr.ap-southeast-2.amazonaws.com
  $envs = docker image inspect "${repo}:pre-hexagon-new" --format "{{range .Config.Env}}{{println .}}{{end}}"
  $dbUrl  = (($envs | Where-Object { $_ -like "KC_DB_URL=*" })      -replace "^KC_DB_URL=", "")
  $dbUser = (($envs | Where-Object { $_ -like "KC_DB_USERNAME=*" }) -replace "^KC_DB_USERNAME=", "")
  $dbPass = (($envs | Where-Object { $_ -like "KC_DB_PASSWORD=*" }) -replace "^KC_DB_PASSWORD=", "")
  if ($dbUser -ne "minadmin" -or $dbUrl -notlike "*core-dev.*KeycloakContainer*") { Write-Host "STOP: unexpected values." -ForegroundColor Red; return }
  cd C:\Users\CULI\source\repos\core-web-api\KeyCloak
  docker build --no-cache -f Dockerfile.kc26 --build-arg Db_Url=$dbUrl --build-arg Db_Username=$dbUser --build-arg Db_Password=$dbPass -t "${repo}:kc26-rc2" .
  docker run --rm --entrypoint ls "${repo}:kc26-rc2" /opt/keycloak/themes   # lists folders only, Keycloak does not start
  docker push "${repo}:kc26-rc2"
}
```

- **Never `docker run` the image normally** — it would connect to the real database and migrate it. Never use the old `keycloak-setup.ps1` for an upgrade: it runs the new image against RDS for 30 s before pushing.
- ECR shows the push as **Image Index** with a 0 MB "Other" entry (build attestation) — normal; Fargate picks `linux/amd64`.

Register a **new task definition revision**: copy the current one, change only `image` (new tag) and task `cpu`/`memory`. Revisions cannot be edited — every change is a new revision. Deregister unused ones.

## Phase 2 — Rehearsal on a restored copy (no downtime, ~2–3 h, a few USD)

1. RDS → core-dev → **Take snapshot**.
2. **Restore** it as `core-dev-kc26-rehearsal`: same VPC (`vpc-80f3bce4`), subnet group `default`, security group `default (sg-faf01b9c)`, public access Yes, engine **Web Edition**, class **Burstable → db.t3.small/medium**, Single-AZ.
3. Apply the same database prerequisites as planned for the real one (here: Modify → engine **16.00**, apply immediately). Record how long it takes.
4. Run the new image on a laptop against the copy, overriding URL + hostname (paste as **one block** — a `throw` in pasted lines does not stop the following lines):

```powershell
& {
  $repo = "220546320512.dkr.ecr.ap-southeast-2.amazonaws.com/minnovare/keycloak"
  $url  = "jdbc:sqlserver://core-dev-kc26-rehearsal.ckxrfwqmtssd.ap-southeast-2.rds.amazonaws.com:1433;DatabaseName=KeycloakContainer;encrypt=true;trustServerCertificate=true;"
  docker rm -f kc26-rehearsal 2>$null
  docker run -d --name kc26-rehearsal -p 8090:8080 -e KC_DB_URL=$url -e KC_HOSTNAME=http://localhost:8090 "${repo}:kc26-rc2"
}
docker logs -f kc26-rehearsal
```

5. Success = Liquibase migration lines then `Keycloak 26.8.1 ... started`, no ERROR. Record the time. Sign in to `http://localhost:8090/admin` with the cloak master admin; point local CORE at `http://localhost:8090` (`Authority` ×2, `KeyCloak:ServerName`; back up the appsettings first) and test sign-in + user create/edit/delete.
6. Clean up: `docker rm -f kc26-rehearsal`, restore appsettings, **delete the copy** (untick final snapshot and retain backups).

A failed migration resumes from the failed changeset on the next start — fine on a copy, but on the real database the way back is only the snapshot.

## Phase 3 — Maintenance window (announce: all non-prod down, everyone signs in again)

1. **Stop Keycloak 20:** ECS service → Update service → Desired tasks **0** → Update. **Confirm 0 running** on the service *and* in Deployments → Service revisions before going on. (2026-11-11: a revision 3 task was still running at step 6 and had to be stopped by hand.) Stop any local Keycloak 20 pointing at core-dev.
2. **Snapshot** core-dev → wait for Available. This is the rollback point.
3. **Database prerequisites:** core-dev → Modify → engine version 16.00 → Apply immediately. The whole server is **offline** during a major engine upgrade (30–60 min typical; RDS adds its own before/after snapshots). Wait for Available + engine 16.00.
4. *(Recommended)* with Keycloak off: `ALTER DATABASE KeycloakContainer SET READ_COMMITTED_SNAPSHOT ON WITH ROLLBACK IMMEDIATE;`
5. **Start the new version:** Update service → revision **6**, Desired **1**, Health check grace period **600** s, circuit breaker / rollback **off**, Force new deployment if offered → Update.
6. Deployments tab: Target revision 1 running, **Source revision 0 running** (stop any old task by hand), target group **1 Healthy**. Task Logs: migration then `started`, no ERROR.
7. `https://cloak.minnovare.com/admin` loads; server info shows the new version.

## Phase 4 — Realm settings (each realm)

- Realm settings → **Themes**: Login = `Hexagon-v2`, Email = `Hexagon-v2`, Account = empty (keycloak.v3), Admin = empty (keycloak.v2). Old admin/account themes cause raw label keys (`roleName`) in the console.
- Realm settings → General → **Unmanaged attributes = Enabled**; check a CORE user still has `site_id` / `auth_method` / `entra_tid` (KcClient does GET → modify → PUT).
- Clients → **api → Enabled** (26.8 drops disabled clients from `aud` → every API call 401).
- Realm settings → **Email**: check host/port/user, **retype the password**, Save, Test connection.
- Authentication → Required actions → **Update Password** → ⚙ → *Maximum Age of Authentication* = `86400`, so *Change password* in CORE goes straight to the Update password page (default 300 s asks to re-authenticate first).

Later **theme changes** do not repeat this workflow: use the Keycloak 26 loop in [[2026-09-15 Keycloak Theme Deployment via Docker ECR ECS]] (commit back onto `kc26-rc2`, label `kc26-pre-<change>`, force new deployment).

## Phase 5 — Tests (private window, per realm used)

- [ ] Local user sign-in; site user sees only its site
- [ ] Sign out → back at `/Signin`
- [ ] CORE create / edit / add-remove site / delete a test user; attributes intact in Keycloak
- [ ] Entra SSO sign-in; forgot password as SSO user is denied
- [ ] Forgot password as local user → Hexagon email in Mailtrap
- [ ] Tester (Rakesh) pass on coretest

## Rollback

- Keycloak never came up but nothing migrated: Update service → **revision 3**, desired 1.
- After any migration (the normal case): service to 0 → rename `core-dev` → `core-dev-failed` → **restore the Phase 3 snapshot as `core-dev`** (same endpoint, CORE needs no change) → service → **revision 3** → desired 1. This also undoes the engine upgrade.

## Traps found (2026-11-03 → 11-11)

1. **Keycloak 26.8 on SQL Server 2017** fails at changeset `26.8.0-51851-add-bucketed-expiration-idx-created`: `'OPTIMIZE_FOR_SEQUENTIAL_KEY' is not a recognized CREATE INDEX option`. Upgrade the engine to 2019/2022 first.
2. **`GET /` returns 302 on Keycloak 26** (200 on 20) → ALB marks it unhealthy. Health check path `/realms/master`.
3. **512 MB task** was already ~90 % memory on 20; give 26 ≥ 1 GB plus a 600 s grace period for the first-start migration.
4. **Wrong DB login baked in** (`Login failed for user 'Core_Staging_26'`): the `Staging/SqlServer` secret is the staging app's; Keycloak uses `minadmin`. Read it from the working image's env.
5. **Old task still running at cutover** → two Keycloaks on one database during migration. Always confirm 0 running before the snapshot and after the new deployment starts.
6. **Placeholders pasted literally** (`<REHEARSAL-ENDPOINT>`, `<username from latest>`) → harmless failures; prefer commands that look values up.
7. **`KC_PROXY=edge` / short `KC_HOSTNAME` left in** → 26 starts but warns "insecure context"; sign-in breaks behind the ALB.
8. **SMTP password silently dropped** when host/port change in the Email tab (`password=<null>` in the log) — retype it in the same save. Pasted host with a **leading space** → `UnknownHostException`.
9. **Test connection disabled** when signed in to master but managing another realm (console looks up the user in the managed realm) — use Users → Credential reset → Send email.
10. **Laptop network blocks SMTP port 2525** (`Connect timed out`) — use 587 locally.
11. Log noise that is fine: `DELAYED_DURABILITY is DISABLED` (async commit just off), `shouldAttachRoute` deprecated, non-UTF-8 collation warning, deprecated features `identity-brokering-api:v1`.

## Still to do

- [ ] Commit `KeyCloak/Dockerfile.kc26` + `KeyCloak/themes/Hexagon-v2/` on `keycloak-upgrade`.
- [ ] Local development: switch from `elegant_colden` (Keycloak 20, cannot use the upgraded DB) to a Keycloak 26 container.
- [ ] Delete rehearsal snapshot; keep the window snapshot ~2 weeks, then delete.
- [ ] **Production** (`auth.minnovare.com`, RDS `core-production`, also SQL Server 2017): same phases. Production needs its **own image build** — `KC_HOSTNAME=https://auth.minnovare.com` and the production DB login — since today's `latest → production` re-tag would carry the non-prod hostname and database. Check the production task definition and health check first.
- [ ] Later hardening: DB credentials as task-definition secrets instead of baked into the image; a Keycloak-only DB login instead of `minadmin`; review the `default` security group's `0.0.0.0/0` inbound rule.
