---
date: 2026-11-04
source: Claude Code
project: infra (Keycloak)
tags: [devops, docker, keycloak, upgrade, runbook, sso]
---

# Keycloak local upgrade runbook (20 → 26)

> **Takeaway:** Prove a Keycloak upgrade locally by exporting `corelocal` (realm and users separately) from the old version and importing it into a fresh container of the new version with **no `KC_DB_URL`**. Never point a newer Keycloak at the shared RDS database: it upgrades it one-way on start. Create the permanent master admins (including the exact KcClient secret user) before anything else. Proven 2026-11-03/04 for 20.0.1 → 26.8.1. Related: [[2026-09-15 Keycloak Theme Deployment via Docker ECR ECS]].


## Purpose

This runbook copies the corelocal realm and a few users onto a new Keycloak version in a local Docker container, then points local CORE at it. It proves the realm config, sign-in workflow, user management through KcClient and the Hexagon theme all work on the new version. Nothing in AWS or the shared database is touched.

It was first run on 2026-11-03/04 for **Keycloak 20.0.1 → 26.8.1**. Result: realm, user IDs and role IDs came across intact; local sign-in and user create/edit/delete through CORE all passed.

**To reuse for a later version:** replace `26.8.1` with the target version everywhere (one variable in step 2), re-read that version's [upgrading guide](https://www.keycloak.org/docs/latest/upgrading/) for removed options, and re-check the theme (step 6). Everything else is the same.

**What this does not prove:** the in-place upgrade of the real SQL Server database (time and success), the ECS/ALB/hostname setup, and the Android apps. Those are covered by the AWS plan (`keycloak-20-to-26-upgrade-plan.md`).

Run all commands in **PowerShell on Windows** (not Git Bash, which rewrites `/opt/...` paths).

## Before you start

The one rule: **never give the new Keycloak container a `KC_DB_URL` pointing at `core-dev` RDS or production.** On first start a newer Keycloak upgrades whatever database it connects to, one-way. That would break `cloak.minnovare.com` (Keycloak 20) for coredev, coretest and corestaging. The local container uses its own built-in database instead.

| Thing | Value | Why it matters |
| --- | --- | --- |
| Old local Keycloak | Container `elegant_colden`, port 8080, Keycloak 20 | Source of the export. Its data is **not** local: `KC_DB_URL` points at RDS `KeycloakContainer` on `core-dev` (shared non-prod DB) |
| `kc-build` | Never-started container | Theme builds only. Holds no realm data; don't export from it |
| New local Keycloak | Container `kc26-local`, port 8080, image `quay.io/keycloak/keycloak:26.8.1` | Same port as before, so redirect URIs and app settings keep the same host |
| Realm | `corelocal` | Lives in the shared non-prod DB with coredev, coretest, corestaging |
| Test users | `li.cui@admin.com`, `li.cui@hexagon.com`, `li.cui@siteuser.com`, `testuser@cuijia46gmail.onmicrosoft.com` | Admin, Hexagon/Entra-linked, site user, Entra SSO user |
| Working folders | `C:\temp\export`, `C:\temp\export-users`, `C:\temp\themes` | Keep outside OneDrive and git: exports contain password hashes and client secrets |
| Theme source | `C:\Users\CULI\OneDrive - Hexagon\Desktop\keycloak-theme\Hexagon-v2` | Keycloak 26 theme, see step 6 |

Check where the old container's data lives before exporting:

```powershell
docker ps -a --format "table {{.Names}}\t{{.Image}}\t{{.Ports}}\t{{.Status}}"
docker inspect elegant_colden --format "{{range .Config.Env}}{{println .}}{{end}}" | findstr KC_DB
```

## Step 1: Export corelocal from the old Keycloak

The export only reads; nothing in RDS changes. It runs the old Keycloak version, so no migration happens. Export the realm and the users separately: one export of everything over VPN dropped the SQL Server connection.

1. Stop the old container and make an image from it, so the export picks up its settings (including `KC_DB_URL`):

   ```powershell
   docker stop elegant_colden
   docker commit elegant_colden kc20-corelocal
   ```
2. Export the realm only (clients, flows, identity providers, mappers, roles, themes). This is small and quick:

   ```powershell
   mkdir C:\temp\export
   docker run --rm -v "C:/temp/export:/tmp/export" --entrypoint /opt/keycloak/bin/kc.sh kc20-corelocal export --dir /tmp/export --realm corelocal --users skip
   ```

   Result: `C:\temp\export\corelocal-realm.json`. That folder must hold only this file, because Keycloak imports every `.json` in it.
3. Export all users in batches into a separate folder (Keycloak can't export individual users):

   ```powershell
   mkdir C:\temp\export-users
   docker run --rm -v "C:/temp/export-users:/tmp/export" --entrypoint /opt/keycloak/bin/kc.sh kc20-corelocal export --dir /tmp/export --realm corelocal --users different_files --users-per-file 100
   ```
4. Keep only the test users:

   ```powershell
   $want = 'li.cui@admin.com','li.cui@hexagon.com','li.cui@siteuser.com','testuser@cuijia46gmail.onmicrosoft.com'
   $users = Get-ChildItem C:\temp\export-users\corelocal-users-*.json | ForEach-Object { (Get-Content $_ -Raw | ConvertFrom-Json).users } | Where-Object { $want -contains "$($_.email)".ToLower() -or $want -contains "$($_.username)".ToLower() }
   $users | Select-Object username, email, id
   $json = @{ users = @($users) } | ConvertTo-Json -Depth 30
   [IO.File]::WriteAllText("C:\temp\export-users\selected-users.json", $json, (New-Object Text.UTF8Encoding $false))
   ```

   The `Select-Object` line must list 4 users.
5. Note the corelocal `Administrator` role ID, to compare after import:

   ```powershell
   (Get-Content C:\temp\export\corelocal-realm.json -Raw | ConvertFrom-Json).roles.realm | Where-Object name -eq 'Administrator' | Select-Object name, id
   ```

   On 2026-11-03 this was `7b0dd1bb-b109-4329-9ea8-666eca18aa43`.

## Step 2: Start the new Keycloak locally

The plain Keycloak image with no database URL creates its own empty built-in database inside the container. The realm file is imported on first start.

1. Copy the theme out of OneDrive (OneDrive placeholder files can break a mount):

   ```powershell
   robocopy "C:\Users\CULI\OneDrive - Hexagon\Desktop\keycloak-theme\Hexagon-v2" C:\temp\themes\Hexagon-v2 /E
   ```
2. Make sure `elegant_colden` is stopped (same port), then start the new version. Run it as one line:

   ```powershell
   $KC = "26.8.1"
   docker run -d --name kc26-local -p 8080:8080 -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin -v "C:/temp/export:/opt/keycloak/data/import" -v "C:/temp/themes/Hexagon-v2:/opt/keycloak/themes/Hexagon-v2" quay.io/keycloak/keycloak:$KC start-dev --import-realm
   ```

   For a later upgrade, change `$KC` (and the container name if you want to keep the old one).
3. Watch the start-up:

   ```powershell
   docker logs -f kc26-local
   ```

   Look for `Realm 'corelocal' imported` and `Keycloak 26.8.1 ... started`. Paste any `WARN`/`ERROR` about the import, an unknown option or a theme. Ctrl+C stops watching; the container keeps running.

Keep this container: don't use `--rm` or `docker rm`, or the imported realm and every test change go with it. If the log says the realm already exists, it was started before: `docker rm -f kc26-local` and run step 2 again.

## Step 3: Create the permanent admins first

Do this before anything else. The temporary `admin`/`admin` is the only account in the new master realm: the cloak.minnovare.com admins live in master, which wasn't exported. Deleting the temporary admin first locks you out (fix in Troubleshooting).

Open `http://localhost:8080`, sign in as `admin`/`admin`, stay in the **master** realm, and create two users:

| User | Username and password | Purpose |
| --- | --- | --- |
| Your console admin | Your choice (e.g. `kcadmin`) | Day-to-day console sign-in |
| KcClient admin | **Exactly** the `username` and `password` in AWS Secrets Manager (ap-southeast-2), the Keycloak admin secret for Development (`Environments.Secrets.KcAdminCredentials("Development")`) | core-web-api's `KcClient` signs in with these. `appsettings` `KeyCloak:AdminUser`/`AdminPassword` are only used by CLI tools |

For each: **Users → Add user** → **Credentials** → set password with **Temporary = Off** → **Role mapping → Assign role → realm role `admin`**. Leave **Required user actions** empty: KcClient's password grant can't complete them.

Check the KcClient account works the way KcClient signs in:

```powershell
curl.exe -s -X POST http://localhost:8080/realms/master/protocol/openid-connect/token -d "client_id=admin-cli" -d "grant_type=password" -d "username=<user>" --data-urlencode "password=<password>"
```

A JSON with `access_token` means it works; `invalid_grant` means check the password, Temporary flag and required actions. Only then sign out and, if you want, delete the temporary admin.

## Step 4: Import the users and check the realm

1. Switch to the **corelocal** realm → **Realm settings → General → Unmanaged attributes = Enabled**. Do this before importing: without it CORE's `site_id`, `auth_method` and `entra_tid` attributes are dropped (and KcClient's GET → PUT would wipe them later).
2. **Realm settings → Action (top right) → Partial import** → `C:\temp\export-users\selected-users.json` → tick **Users** → "If a resource exists" = **Skip** → **Import**. Expect 4 added.
3. Check each user:
   - **Details:** ID unchanged (`li.cui@siteuser.com` = `008ac60a-8781-4cf2-8e46-c7c01a938642`). CORE's `KcUserMapping` table joins on these IDs.
   - **Attributes:** `site_id` on the site user; `auth_method=sso` and `entra_tid` on the SSO user.
   - **Role mapping:** Administrator on the admin users.
   - **Identity provider links:** the Entra link on the SSO user.
4. Check the realm:
   - **Realm roles → Administrator:** the ID in the address bar (`#/corelocal/roles/<ID>/details`) matches step 1.5. The console no longer shows role IDs on the page.
   - **Authentication → Flows:** first-login, reset-credentials and identity-first browser flows present, in order, and bound ("Used by").
   - **Identity providers:** each keeps its first-login flow, `tid`/`oid` mappers (sync mode Force) and "Hide on login page".
   - **Clients → web → Client scopes → web-dedicated:** `aud=api` audience mapper and `site_id`/`entra_tid` mappers present. **Client scopes → Evaluate** a token for a user: `api` in `aud`, plus `realm_access.roles`, `site_id`, `entra_tid`.

On 2026-11-03 all of this came across intact, including user and role IDs.

## Step 5: Point local CORE at the new Keycloak

Normally both local apps talk to `https://cloak.minnovare.com`, not to `elegant_colden`. Change three values for the test. **Local only, never commit.**

| File | Setting | Test value |
| --- | --- | --- |
| `core-web/Minnovare.Core.Web/appsettings.Development.json` | `Authority` | `http://localhost:8080/realms/corelocal/` |
| `core-web-api/Minnovare.Core.WebApi/appsettings.Development.json` | `Authority` | `http://localhost:8080/realms/corelocal/` |
| same file | `KeyCloak:ServerName` | `http://localhost:8080` |

Leave `KeyCloak:Realm` (`corelocal`) and `KeyCloak:AdminId` (the Administrator role ID) unchanged if step 4 showed the same role ID. Plain `http` works because both `Startup.cs` files set `RequireHttpsMetadata = false`. The `web` client secret came across in the realm export, so core-web's `ClientSecret` stays.

Back up first, then edit:

```powershell
$web = "<repos>\core-web\Minnovare.Core.Web\appsettings.Development.json"
$api = "<repos>\core-web-api\Minnovare.Core.WebApi\appsettings.Development.json"
Copy-Item $web "$web.kc20.bak"; Copy-Item $api "$api.kc20.bak"
```

**Switch back afterwards:** copy each `.kc20.bak` over its file, or `git checkout -- <file>`.

**For SSO tests only:** add `http://localhost:8080/realms/corelocal/broker/<alias>/endpoint` next to the existing cloak URI in the Entra app registration (Authentication → Web) and the Google OAuth client. The alias is on each identity provider's page. Without it Microsoft shows `AADSTS50011`.

Start core-web-api, then core-web, and test in a **private window** so cookies from cloak don't interfere.

## Step 6: Theme settings

`Hexagon-New` (the Keycloak 20 theme) does not work on 26: its login pages lose their styling (404s on old shared PatternFly paths) and its admin/account themes show raw label keys such as `roleName` in the console. `Hexagon-v2` replaces it. It is built on Keycloak's own `keycloak.v2` login theme, with only Hexagon changes marked `HEXAGON:`, and contains a `login` and an `email` theme. Its `README.md` explains the files.

In **corelocal → Realm settings → Themes**:

| Theme | Set to | Why |
| --- | --- | --- |
| Login | `Hexagon-v2` | Hexagon sign-in pages |
| Email | `Hexagon-v2` | Hexagon frame for reset, verify and Keycloak 26's own emails |
| Account | empty (default `keycloak.v3`) | Old account console v1 removed in 26 |
| Admin | empty (default `keycloak.v2`) | A custom admin theme causes the raw label keys |

A theme only appears in a dropdown if it has a folder of that type, so `Hexagon-v2` shows under Login and Email only.

**After editing the theme**, re-copy it. With the mount from step 2, `start-dev` picks up changes on refresh. If the theme was copied in rather than mounted:

```powershell
robocopy "C:\Users\CULI\OneDrive - Hexagon\Desktop\keycloak-theme\Hexagon-v2" C:\temp\themes\Hexagon-v2 /E
docker cp C:\temp\themes\Hexagon-v2 kc26-local:/opt/keycloak/themes/
docker restart kc26-local
```

Then hard-refresh the browser (Ctrl+F5).

**For a later Keycloak version:** diff that version's `keycloak.v2/login/template.ftl` and `login.ftl` against the copies in `Hexagon-v2`, re-apply the `HEXAGON:` blocks, and check every login page and a reset email. Hexagon-New can be dropped from the image once all realms use Hexagon-v2.

## Step 7: Test checklist

Run in order, in a private window, and stop at the first failure. Untick the boxes for each new run.

**Sign-in**

- [ ] `li.cui@admin.com` via `/Signin` → "Enter password" page, signed in, all sites visible
- [ ] `li.cui@siteuser.com` → only its own site visible (`site_id` reaches the API)
- [ ] Wrong password, and an unknown email → "Invalid email or password" under the field
- [ ] Sign out → back at `/Signin`, no redirect error
- [ ] SSO user `testuser@…onmicrosoft.com` → Microsoft sign-in, back in CORE with its site (needs the localhost redirect URI)
- [ ] "Forgot your password?" as the SSO user → denied, no email sent
- [ ] Cancel on Microsoft's page → deny message, not a password box
- [ ] Login pages in all five languages (en-AU, en-US, fr-CA, pt-BR, es) via the picker

**User management through CORE** (use new test users such as `li.cui+kctest1@hexagon.com`, not the four real ones). Check corelocal → Users after each step.

- [ ] Create a local user with a site → exists, `site_id` set, password credential, ID matches CORE's `KcUserMapping`
- [ ] Create an SSO user → no password, `auth_method=sso`, email verified
- [ ] Edit name/email → changed, `site_id` still there (the GET → PUT path)
- [ ] Add then remove a second site → attribute follows
- [ ] Give then remove Administrator → shown under Role mapping
- [ ] Change password: local user works, SSO user refused by CORE
- [ ] Delete both test users in CORE → gone from Keycloak and CORE

**Email** (needs working SMTP in Realm settings → Email; Test connection sends to the signed-in admin's own email address)

- [ ] Forgot password as a local user → Hexagon-framed email arrives, link opens "Update password"

On 2026-11-04 sign-in and all user-management steps passed. The email check was blocked: non-prod SMTP (`smtp.mailtrap.io`, port 2525, StartTLS) fails Test connection, and Mailtrap access is pending with IT.

Creating users here touches only `kc26-local` and your local CORE DB. Changes to the four imported users won't reach cloak's copy, so your local CORE DB drifts from cloak if you test on them.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Export fails: "SQL Server did not return a response. The connection has been closed" | Realm plus all users in one long transaction over VPN to RDS | Export realm with `--users skip`, then users with `--users different_files --users-per-file 20` (step 1) |
| Locked out of the new console after deleting the temporary admin | master realm had no other admin; cloak admins aren't exported | `docker rm -f kc26-local`, run step 2 again, create admins first (step 3), redo steps 4 and 6 |
| CORE user actions fail with a Keycloak auth error | KcClient admin missing or wrong in master | KcClient reads AWS Secrets Manager, not appsettings. Recreate that exact user (step 3) and run the curl check |
| Role page shows no ID | New console hides IDs | Read it from the address bar or the export file (step 1.5) |
| Login page unstyled, empty "Or sign in with" box | Realm still on `Hexagon-New` (Keycloak 20 template paths) | Login theme = `Hexagon-v2` (step 6) |
| Console shows raw keys (`roleName`, `realmRoles`) only in corelocal | Realm's Admin theme is a custom Keycloak 20 theme | Admin and Account themes = default (step 6) |
| Hexagon-v2 missing from Account/Admin dropdowns | Theme has only `login` and `email` folders | Expected |
| Realm import skipped | Container already had the realm from an earlier start | `docker rm -f kc26-local` and run step 2 again |
| SSO fails with `AADSTS50011` | localhost broker URI not registered | Add it in Entra / Google (step 5) |
| SMTP Test connection: "Failed to send email" | Usually host, credentials, missing admin email address, or blocked port | Check the Keycloak log line for the real error; compare with the provider's current SMTP settings |

Useful log command: `docker logs --tail 100 kc26-local`.

## Switching back and cleanup

1. Restore the two `appsettings.Development.json` files from `.kc20.bak` (or `git checkout`), and delete the `.bak` files.
2. `docker stop kc26-local`, then `docker start elegant_colden` to return to Keycloak 20 on the shared DB. Keep `kc26-local` if you'll need it again: after the AWS non-prod upgrade, `elegant_colden` can no longer run on the upgraded DB and local development moves to a Keycloak 26 container.
3. Delete `C:\temp\export` and `C:\temp\export-users` when done: they hold password hashes and client secrets.
4. Optional: `docker rmi kc20-corelocal` (the image made for the export).

## Carry forward to the AWS upgrade

- RDS snapshot of `KeycloakContainer` first, then scale the ECS service to 0 before deploying. There is no export/import in AWS: the database is upgraded in place, and the snapshot is the only way back.
- Dockerfile: `KC_PROXY=edge` → `KC_PROXY_HEADERS=xforwarded` + `KC_HTTP_ENABLED=true`; `KC_HOSTNAME` as a full URL so the issuer stays identical; `COPY` the `Hexagon-v2` theme into the image.
- In every realm (coredev, coretest, corestaging, then `core`): Unmanaged attributes = Enabled; Login and Email = `Hexagon-v2`; Account and Admin = default.
- Fix non-prod SMTP (Mailtrap) and run the email check.
