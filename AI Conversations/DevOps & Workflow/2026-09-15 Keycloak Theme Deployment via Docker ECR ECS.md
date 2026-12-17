---
date: 2026-09-15
updated: 2026-11-11
source: Claude Code
project: infra (Keycloak)
tags: [devops, docker, ecr, ecs, keycloak, keycloak26, theme, deployment, runbook]
---

# Keycloak theme changes — local development and deployment to ECS

> **Takeaway:** Keycloak runs as a **container on ECS**, so its files cannot be edited on a server — every theme change is a new image. Our theme is **`Hexagon-v2`** (Keycloak 26.8.1, built on `keycloak.v2`, overrides only). A change is: edit + test locally → put the files in `C:\Temp\themes\Hexagon-v2` → label the live image `kc26-pre-<change>` → commit the theme onto the live tag **`kc26-rc2`** → push → force a new deployment. Rollback = move the label back onto `kc26-rc2`. Keycloak 20 procedures were removed on 2026-11-11 (production moves to 26 next sprint; history in git/backups).

## Setup and procedure (Keycloak 26)

### Setup (non-prod)

| Property | Value |
|---|---|
| Keycloak version | **26.8.1** |
| ECR repository | `220546320512.dkr.ecr.ap-southeast-2.amazonaws.com/minnovare/keycloak` (same repository) |
| **Live tag** | **`kc26-rc2`** — task definition `first-run-task-definition` **revision 6** pins it; ECS cluster `keycloak-test`, service `keycloak-balanced` |
| Rollback labels | **`kc26-pre-<describe-the-change>`** — the previous live image, labelled before the live tag moves (first one: `kc26-pre-hide-logout-checkbox`, 2026-11-11) |
| `latest` | The old **Keycloak 20** image (task definition revision 3). **Never build a theme on `:latest`** |
| Theme | **`Hexagon-v2`** — built on Keycloak's `keycloak.v2` (login) and `base` (email); only `HEXAGON:`-marked overrides. Replaces `Hexagon`/`Hexagon-New`, whose Keycloak 20 templates do not work on 26 |
| Theme build folder | **`C:\Temp\themes\Hexagon-v2`** — copy from here into the image (not from OneDrive, trap 11). Keep it identical to `keycloak-theme\Hexagon-v2` (OneDrive) and to `core-web-api/KeyCloak/themes/Hexagon-v2` on branch `keycloak-upgrade` |
| Realm settings | Login = `Hexagon-v2`, Email = `Hexagon-v2`, Account = empty (`keycloak.v3`), Admin = empty (`keycloak.v2`) |
| Image recipe | `core-web-api/KeyCloak/Dockerfile.kc26` — full rebuilds only (version upgrades); theme changes use the loop below. See [[2026-11-11 Keycloak Upgrade Standard Workflow]] |

What changed from Keycloak 20 for theme work:
- The service no longer follows `:latest`. Revision 6 pins **`kc26-rc2`**, so the loop commits back onto **`kc26-rc2`** and a forced deployment picks it up — no new task definition revision.
- Rollback labels carry the version: `kc26-pre-…` instead of `pre-…`.
- `Hexagon-v2` is small (overrides only): `login/template.ftl`, `login.ftl`, `footer.ftl`, `login-update-password.ftl`, `resources/css/hexagon.css`, `messages/`, and `email/` (frame `html/template.ftl` + Hexagon wording). Every other page comes from Keycloak and updates with Keycloak.
- Test locally on a vanilla **26.8.1** container (`kc26-local`, theme mounted or `docker cp` + `docker restart`), not 20.0.1.

### The loop (Keycloak 26)

```powershell
# 1. edit and test the theme locally, then put the final files in C:\Temp\themes\Hexagon-v2

# 0. log in to ECR (lasts 12 hours; "authorization token has expired" = run again)
aws ecr get-login-password --region ap-southeast-2 | docker login --username AWS --password-stdin 220546320512.dkr.ecr.ap-southeast-2.amazonaws.com

# 2. pull the live image
docker pull 220546320512.dkr.ecr.ap-southeast-2.amazonaws.com/minnovare/keycloak:kc26-rc2

# 3. label the live image BEFORE the tag moves (rollback target) — change <describe-the-change> every time
docker tag 220546320512.dkr.ecr.ap-southeast-2.amazonaws.com/minnovare/keycloak:kc26-rc2 220546320512.dkr.ecr.ap-southeast-2.amazonaws.com/minnovare/keycloak:kc26-pre-<describe-the-change>
docker push 220546320512.dkr.ecr.ap-southeast-2.amazonaws.com/minnovare/keycloak:kc26-pre-<describe-the-change>

# 4. fresh build container from the live image (never reuse an old kc-build)
docker rm kc-build
docker create --name kc-build 220546320512.dkr.ecr.ap-southeast-2.amazonaws.com/minnovare/keycloak:kc26-rc2

# 5. copy the theme in from the local copy
docker cp C:\Temp\themes\Hexagon-v2 kc-build:/opt/keycloak/themes/

# 6. commit back onto the live tag
docker commit kc-build 220546320512.dkr.ecr.ap-southeast-2.amazonaws.com/minnovare/keycloak:kc26-rc2

# 7. check (Keycloak does not start)
docker run --rm --entrypoint ls 220546320512.dkr.ecr.ap-southeast-2.amazonaws.com/minnovare/keycloak:kc26-rc2 /opt/keycloak/themes/Hexagon-v2/login
docker inspect 220546320512.dkr.ecr.ap-southeast-2.amazonaws.com/minnovare/keycloak:kc26-rc2 --format "{{.Config.Entrypoint}} {{.Config.Cmd}}"
#   MUST read: [/opt/keycloak/bin/kc.sh start --optimized] []

# 8. push
docker push 220546320512.dkr.ecr.ap-southeast-2.amazonaws.com/minnovare/keycloak:kc26-rc2

# 9. force a new deployment (service stays on revision 6, which pulls the new kc26-rc2)
aws ecs update-service --cluster keycloak-test --service keycloak-balanced --force-new-deployment --region ap-southeast-2
```

After the push, ECR shows `kc26-rc2` on a **new** image and `kc26-pre-<change>` on the previous one. Both tags on the same image = the commit or push did not happen (trap 5).

The deployment is a normal rolling update (old and new task are both Keycloak 26, no database change) — sign-in stays up. With the 600 s health check grace period it takes a few minutes. **Realms already on `Hexagon-v2` show the change as soon as the new task serves** — test locally first.

**Rollback:**

```powershell
docker tag 220546320512.dkr.ecr.ap-southeast-2.amazonaws.com/minnovare/keycloak:kc26-pre-<describe-the-change> 220546320512.dkr.ecr.ap-southeast-2.amazonaws.com/minnovare/keycloak:kc26-rc2
docker push 220546320512.dkr.ecr.ap-southeast-2.amazonaws.com/minnovare/keycloak:kc26-rc2
aws ecs update-service --cluster keycloak-test --service keycloak-balanced --force-new-deployment --region ap-southeast-2
```

Settings that are **not** theme work (realm console, no deployment): re-authentication before *Change password* = Authentication → Required actions → Update Password → ⚙ → *Maximum Age of Authentication* (default 300 s; `86400` = no re-authenticate screen).

## How the pieces relate

| | Role |
|---|---|
| **Docker** | Packages the app and its whole filesystem into an immutable **image**. A **container** is a running instance. Anything written inside a running container is lost when it is replaced |
| **ECR** | AWS registry where images are stored |
| **ECS** | Runs containers. A **task definition** says which image and tag to run; a **service** keeps N tasks alive and replaces failures |

There is no server to log into. RDP-ing to the instance behind the load balancer leads nowhere — the ALB target group registers targets **by IP rather than instance ID**, the signature of ECS rather than plain EC2.

## Tags and rollback

A tag is a **movable label**, not the image. Images are identified by content hash and are immutable.

`docker commit … :kc26-rc2` therefore does **not** alter the existing image — it creates a new one and moves the name. Without a label the previous image becomes `<none>:<none>` (**untagged**): it still exists, but:

- Locally, `docker image prune` deletes untagged images — an unlabelled rollback target can vanish during routine cleanup.
- In ECR, untagged images persist only until a **lifecycle policy** removes them (`aws ecr get-lifecycle-policy`).

Hence step 3 of the loop: label the outgoing image `kc26-pre-<describe-the-change>` *before* the tag moves. Without that label you must find the old image by `sha256:` digest — fiddly, and impossible once pruned.

**Theme rollback is often a realm setting, not an image.** A theme that is not selected by any realm changes nothing; switching a realm's Login/Email theme back is instant. The image label protects against a bad *build* (wrong files, stale base).

## Traps

1. **The ENTRYPOINT appends, it does not replace.** Passing `start-dev` to our image produces `kc.sh start --optimized start-dev …` — two commands, parse error, exit 2. Override with `--entrypoint /opt/keycloak/bin/kc.sh`, or use the vanilla image.
2. **Empty env var ≠ unset.** `-e KC_DB_URL=` makes Keycloak treat `""` as a real datasource and fail with *"configured datasource `<default>` not found"*. Supply valid values or omit the variable.
3. **Our image cannot run on local H2.** It is built for SQL Server (`KC_DB=mssql`) with the real database login baked in. Use the vanilla `quay.io/keycloak/keycloak:26.8.1` image locally (`kc26-local`).
4. **Never `docker commit` a container created with an overridden entrypoint or command** — commit preserves them, so a container started with `start-dev` would bake development mode into the production image. Commit only from one whose `Cmd` is `null`; `docker create` guarantees this.
5. **A commit can silently not happen.** Symptom: `docker cp` worked but the image lacks the files. Diagnose with `docker diff kc-build` (shows `C /opt/keycloak/themes/Hexagon-v2/...` if the copy landed) and `docker images` (a successful commit produces an image created *seconds* ago — if the tag still shows the old date, the commit never ran).
6. **A pushed image shows nothing until tasks cycle.** The admin console's theme dropdown and the pages come from the *running* container, so a change cannot appear before the forced deployment has replaced the task.
7. **Git Bash rewrites Unix paths on Windows**, turning `/opt/keycloak/...` into `C:/Users/.../opt/keycloak/...`. Use PowerShell for Docker commands, or prefix with `MSYS_NO_PATHCONV=1`.
8. **`docker cp` takes no spaces around the colon** — `container:/path`, not `container : /path`.
9. **OneDrive-synced folders** used as mounts must be set to *"Always keep on this device"*, or the container cannot read cloud-only placeholder files.
10. **Deployed page shows the new layout but old styling = browser cache (confirmed 2026-10-14).**
    - Outside dev mode Keycloak serves theme CSS with ~30-day caching, at `/resources/<version>/…`. `<version>` follows the Keycloak release, not the theme, so a theme deploy keeps the same CSS URL. Templates and messages are rendered per request and update at once; CSS doesn't.
    - Confirm with a private window or DevTools → Network → *Disable cache*.
    - Prevent it: version the stylesheet URL in `Hexagon-v2/login/theme.properties` (`styles=css/styles.css css/hexagon.css?v=2`) and bump it on every CSS change.
11. **`docker cp` from a OneDrive folder can abort halfway** (`io: read/write on closed pipe` on a cloud-only file). The container then has only part of the theme; `docker diff kc-build` shows few changed paths and no `login/…` files.
    - Copy to a local folder first (`robocopy <OneDrive theme> C:\Temp\themes\Hexagon-v2 /E`) and `docker cp` from there.
    - Commit to a local name, check it with `docker images`, then `docker tag` → push. On the containerd image store a committed image was seen to vanish, giving `tag does not exist` on push.
12. **`Your authorization token has expired. Reauthenticate and try again` on `docker pull`/`push` (seen 2026-11-05).** Docker's ECR login only lasts 12 hours. Re-run the ECR login (step 0) (`aws ecr get-login-password ... | docker login ...`), then repeat the failed command. If that itself fails, the AWS CLI session has expired too: sign in again (e.g. `aws sso login`) first.

13. **Never build a theme change on `:latest`** — it is the old Keycloak 20 image. The live Keycloak 26 tag is `kc26-rc2` (task definition revision 6 pins it).

## Image recipe in the repository

`core-web-api/KeyCloak/Dockerfile.kc26` + `KeyCloak/themes/Hexagon-v2/` (branch `keycloak-upgrade`) build the full image for version upgrades ([[2026-11-11 Keycloak Upgrade Standard Workflow]]). Theme changes go through the `docker commit` loop above for speed — **update the repository copy in the same change**, so the next full rebuild produces the same image.

## Related
- [[2026-11-11 Keycloak Upgrade Standard Workflow]] — the Keycloak 20 → 26 upgrade, image recipe and AWS setup behind the Keycloak 26 procedure
- [[2026-11-04 Keycloak Local Upgrade Runbook]] — local Keycloak 26 container used for testing themes
- [[2026-09-16 Confluence — How to Update the Keycloak Login Theme]] — the team-facing version of this runbook (Keycloak 20 era; update it to the Keycloak 26 loop)
- [[2026-07-14 Authentication Authorization and SSO IdP Brokering Feature Explained]] — the realm configuration this theme sits on
- [[2026-08-27 SSO Enterprise Auth Ticket Breakdown]] — ticket 4.5 is the theme work, 4.2 the reset-credentials flow


> After deploying a theme to a new environment, set the realm's supported locales with the kcadm runbook in [[2026-10-13 Keycloak Invalid Language Tag in Localization]] (section "Runbook: enable the five picker locales"), otherwise the language picker shows only Portuguese (Brazil) and Spanish.
