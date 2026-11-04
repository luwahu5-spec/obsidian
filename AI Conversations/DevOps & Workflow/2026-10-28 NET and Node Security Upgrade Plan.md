# .NET and Node Security Upgrade Plan — local → pipeline → AWS

As of 2026-10-28. Findings: [[2026-10-28 NET and Node Security Audit]].

**Takeaway:** Patch everything to **.NET 8.0.33 / SDK 8.0.427** and **Node 24.22.1** this week, and fix **jsPDF**. Move the Lambdas straight to **.NET 10**: the AWS `dotnet8` runtime is deprecated on the same day as .NET 8 (**2026-11-10**), so moving them to .NET 8 would mean a second migration within days. The API and Web (EC2, Windows/IIS) get their .NET 10 move in Phase 2.

**Status 2026-10-29:**
- **Target branch is now `release/2.24`.** 2.23 is about to be released, so the patch goes into the release after it.
  - Both `security-patch-2026-10` branches were moved onto the newest `release/2.24`: core-web-api `f57af2d`, Shared `e547e2e`; core-web `74fe564f`, Shared `48b2732`.
  - 2.24 contains all of 2.23. The only overlap with the patch was the version lines in the two main csproj files, so there were no conflicts.
  - Verified on 2.24: strict `--no-incremental` warnings-as-errors builds pass in both repos. core-web tests: 182/182. The re-scan showed the same findings as on 2.23 (nothing new).
  - Still uncommitted.
- **Quarterly re-audit is automated.** The skill `~/.claude/skills/security-audit/SKILL.md` runs this whole audit read-only. The scheduled task **"Quarterly security audit (CORE)"** runs it at 09:00 on 10 Jan / 10 Apr / 10 Jul / 10 Oct (first run 2027-01-10). Each run writes `<date> Quarterly Security Audit.md` to this folder, with a delta against the previous one.

## How things actually get deployed (from the repos)

| Piece               | Build                                                                                                  | Deploy                                                                                                          | Runtime comes from                                                                                        |
| ------------------- | ------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| API + Web           | TeamCity (`BuildResources/PrepareAPIPackages.ps1`, `PrepareWebPackages.ps1`, `%build.number%`)         | Plain **EC2 Windows Server + IIS** for dev, test, staging and PROD (sites `CORE API` / `CORE Web`). The Beanstalk env is unused since 2022 | The **ASP.NET Core Hosting Bundle on the instance**: framework-dependent publish, nothing pins it         |
| Bitbucket pipelines | API: build + test + publish artifact only. Web: build + test + upload to S3 `core-release-package/web` | No deploy step in either                                                                                        | The CI image (`dotnet/sdk:8.0`, or `8.0.417` for web)                                                     |
| Lambdas (8)         | TeamCity zips (`*Lambda.%build.number%.zip`)                                                           | Not in the repo (TeamCity config)                                                                               | `dotnet6` → AWS managed runtime. `provided` → the runtime bundled at build time (`--self-contained true`) |

Unknowns to settle first, each with an owner:
- [x] Which release branch PROD runs: `release/2.22`. The exact deployed commit still needs confirming, because the tip of `release/2.22` doesn't compile; check the DLL version on the PROD server.
- [ ] Who owns the TeamCity build/deploy configs for API, Web and Lambdas. Owner: ___
- [x] Where API/Web run: EC2 Windows/IIS in every environment (confirmed 2026-10-28).
- [ ] Which AWS account holds the PROD EC2 instance, and who has RDP/SSM access to it. Owner: ___

## Phase 1 — Patch within .NET 8 (this week)

### 1. Local machine

- [ ] Install **.NET SDK 8.0.427**, which includes runtime 8.0.33 and the ASP.NET Core 8.0.33 runtime:
  ```
  winget install Microsoft.DotNet.SDK.8
  ```
  Or download it from https://dotnet.microsoft.com/download/dotnet/8.0.
- [ ] Install **Node 24.22.1** (https://nodejs.org, LTS installer).
- [ ] Verify:
  ```
  dotnet --list-runtimes
  dotnet --list-sdks
  node -v
  ```
  Expect `Microsoft.AspNetCore.App 8.0.33`, `Microsoft.NETCore.App 8.0.33`, SDK `8.0.427`, `v24.22.1`.
- [ ] Optional: uninstall runtimes 8.0.31, 8.0.32 and 6.0.36 via Apps & features. Not needed; apps use the highest installed patch.

### 2. Branch

- [ ] In core-web-api, stash or commit the open MC-1819 work first (uncommitted migration on that branch).
- [ ] Create a ticket branch in **both** repos from the PROD release branch, e.g. `MC-xxxx-security-patch-2026-10` from `release/2.25`.

### 3. core-web-api repo

- [ ] `global.json`: set `"version": "8.0.427"` and keep `"rollForward": "latestPatch"`. A build with an older SDK then fails instead of quietly using an unpatched one.
- [ ] `bitbucket-pipelines.yml`: keep `image: mcr.microsoft.com/dotnet/sdk:8.0`. Add `- dotnet --info` as the first script line, as proof in the build log.
- [ ] NuGet bumps (Microsoft packages; no EF migration is needed for a patch bump, and **never** run `dotnet ef database update` for this):
  - [ ] `Microsoft.EntityFrameworkCore*` and `Microsoft.AspNetCore.Diagnostics.EntityFrameworkCore`: 8.0.23 → **8.0.33** in every csproj.
  - [ ] `Microsoft.EntityFrameworkCore.InMemory` / `.Sqlite`: put every test project on **8.0.33**, including the 6.0.x copies and the `7.0.0-preview.2` one.
  - [ ] `Microsoft.AspNetCore.Identity.EntityFrameworkCore`, `.Identity.UI`, `.Mvc.NewtonsoftJson`, `.TestHost`, `Microsoft.Extensions.*` (6.0.x) → latest **8.0.x**.
  - [ ] Remove `Microsoft.AspNetCore.Identity` 2.2.0 and `Microsoft.AspNetCore.Http.Abstractions` 2.2.0; they're already in the ASP.NET Core shared framework. Build to confirm.
- [ ] Transitive vulnerable packages. For each package, find who pulls it in, then bump the parent or add a direct `PackageReference` at a fixed version:
  ```
  dotnet nuget why Minnovare.Core.WebApi.sln System.Text.Json
  ```
  Repeat for `AutoMapper`, `SQLitePCLRaw.lib.e_sqlite3`, `System.Net.Http`, `System.Text.RegularExpressions` and `System.Security.Cryptography.Xml`. AutoMapper: check the license of newer majors before bumping. If it's blocked, record it as accepted risk.
- [ ] Lambdas: see step 6.
- [ ] Verify:
  ```
  dotnet build -c Release
  dotnet test
  dotnet list package --vulnerable --include-transitive
  ```
  The goal is no Critical/High left, or each remaining one explained.
  - Tests use the local SQL Server via `TestDatabaseFixture`, so a `UnitTest` database appearing is expected.
  - Set `$env:ASPNETCORE_ENVIRONMENT = 'Development'` before running anything that reads config.

### 4. core-web repo

- [ ] `global.json`: `"version": "8.0.427"`.
- [ ] `bitbucket-pipelines.yml`:
  - [ ] `image: mcr.microsoft.com/dotnet/sdk:8.0.417` → `mcr.microsoft.com/dotnet/sdk:8.0`. Or pin `8.0.427`, but first confirm the tag exists on MCR.
  - [ ] `curl -fsSL https://deb.nodesource.com/setup_16.x | bash -` → `setup_24.x`.
  - [ ] Add `- dotnet --info` next to the existing `- node -v`.
  - [ ] Check whether the global `npm install -g sass@1.39.0` and `npm install -g rollup` lines are still needed. `Minnovare.Core.Web.csproj:105` runs the local `npm run build` in `NodeJs/`. Remove them only if a build works without them.
- [ ] jsPDF and npm (in `Minnovare.Core.Web/NodeJs`, using Node 24 locally):
  ```
  npm install jspdf@4.2.1
  npm audit fix
  npm run build-prod
  ```
  - Don't use `npm audit fix --force`; it would also bump the build tools to new majors.
  - Commit both `package.json` and `package-lock.json`. The csproj runs `npm install`, so the lock file decides what CI gets.
  - Retest every PDF export. jsPDF is used only in `NodeJs/src/ChartWrapper.js` (`new jsPDF(` at lines 714 and 767), so test the chart/report pages that export to PDF and check the output.
  - Check that `npm audit --omit=dev` shows no critical issues.
- [ ] NuGet bumps:
  - [ ] `Microsoft.AspNetCore.Authentication.OpenIdConnect`, `.Authorization`, `Microsoft.Extensions.*` (6.0.x) → latest 8.0.x.
  - [ ] Remove `Microsoft.AspNetCore.Cors` 2.3.9 if the build passes without it (shared framework).
  - [ ] Transitive: run `dotnet nuget why` for `System.Drawing.Common` (Critical), `System.Text.Json`, `System.Formats.Asn1`, `Microsoft.AspNetCore.Components` 6.0.3 and `System.IdentityModel.Tokens.Jwt`, then bump the parent or pin.
- [ ] Verify: `dotnet build -c Release`, `dotnet test`, `dotnet list package --vulnerable --include-transitive`, and run the app locally.

#### 4.1 npm packages with native C/C++ binaries (checked 2026-10-29)

**Why:** a native npm package ships its own C/C++ library. It's either compiled during `npm install` (`binding.gyp`) or downloaded as a prebuilt binary by an install script. Examples: `sharp` → libvips, `node-sass` → libsass, `sqlite3` → SQLite, `canvas` → cairo, `bcrypt`. `npm audit` only checks the npm package version, so **a CVE in the bundled C library is usually not reported**. Native add-ons are also compiled for one Node version, so a Node upgrade (16 → 24 here) can break them.

**Result: no native C/C++ packages in either repo.**

| Check | core-web `Minnovare.Core.Web/NodeJs` (used by the build) | core-web `Minnovare.Core.Web/package.json` | core-web-api |
|---|---|---|---|
| Compiled binaries (`*.node` files in `node_modules`) | none | not installed | no `package.json` at all |
| Built from C/C++ source (`binding.gyp`) | none | not installed | — |
| Packages with install scripts (`hasInstallScript` in `package-lock.json`) | `core-js` 3.51.0, `fsevents` 2.3.2 (dev) | `fsevents` 2.3.2 | — |
| Known native packages (sharp, node-sass, sqlite3, canvas, bcrypt, esbuild, @parcel/watcher, …) | only `fsevents` | only `fsevents` | — |

- `fsevents`: a native file-watcher for **macOS only**. It's optional, and npm skips it on Windows (no `.node` file on the dev machine, the build agent or the servers). It's a build-tool dependency and never ships.
- `core-js`: its install script is plain JavaScript that prints a donation message. No C code.
- `Minnovare.Core.Web/package.json`: lists only postcss tools (plain JS). It isn't installed or used by the build, which only runs npm in `NodeJs/`. Probably a leftover; candidate for removal.
- So the TeamCity agent's switch to Node 24 can't break any native binaries.

**How to re-check** (read-only, run in each folder that has a `package-lock.json`). Do this whenever `package-lock.json` changes:
```bash
find node_modules -name "*.node"
find node_modules -name binding.gyp
node -e "const l=require('./package-lock.json');for(const [k,v] of Object.entries(l.packages||{}))if(v.hasInstallScript)console.log(k,v.version,v.dev?'(dev)':'')"
```
In a PR, a newly added package that shows `"hasInstallScript": true` in the lock file is the signal to look closer. Find out which C library it bundles and that library's version, then check it for CVEs, or scan it with Trivy/Grype.

**Not covered by this check or by `npm audit`:** JS libraries **copied straight into the repo**. In core-web these are `wwwroot/lib/jquery`, `jquery-validation`, `popper.js`, `wwwroot/js/bootstrap.bundle`, `moment-with-locales.min.js` and `tempusdominus-bootstrap-4`, plus the Keycloak theme's bundled `web_modules` in core-web-api. They need a manual version check or a scanner such as Trivy.
- [x] Checked the versions of the copied-in JS libraries against known advisories (2026-10-29, see 4.2).

#### 4.2 Copied-in and CDN JS libraries (checked 2026-10-29)

Versions come from each file's header. Advisories come from the [OSV database](https://osv.dev), which includes the GitHub advisories. "Loaded by" comes from the `<script src>` tags in `Pages/_Host.cshtml` (Blazor pages), `Pages/Shared/_Layout.cshtml` (legacy Razor Pages) and `Pages/Shared/_ValidationScriptsPartial.cshtml`.

**core-web: needs action**

| Library | Version | Where it comes from / loaded by | Advisories | Fix |
|---|---|---|---|---|
| **jquery-validation** | 1.17.0 | Legacy Razor Pages, through `_ValidationScriptsPartial`: PROD loads `ajax.aspnetcdn.com/.../1.17.0` with fallback `wwwroot/lib/jquery-validation`; Development loads the local copy | **2 High** ReDoS (CVE-2022-31147, CVE-2021-21252), **1 Moderate XSS** (CVE-2025-3573, fixed 1.20.0), 1 Low ReDoS | **1.22.1** (latest). Update the CDN URL *and* the local fallback |
| **moment** | 2.29.1 (CDN, `_Host.cshtml:204`), 2.24.0 (`wwwroot/js/moment-with-locales.min.js`, `_Layout.cshtml`), 2.27.0 (`wwwroot/lib/moment.js`, not referenced) | 3 different copies | **2 High** each: path traversal in `moment.locale` (CVE-2022-24785, fixed 2.29.2) and ReDoS (CVE-2022-31129, fixed 2.29.4) | **2.31.0** (latest), one copy. Delete the unused `wwwroot/lib/moment.js` |

Practical risk of these: the moment path traversal only works when moment runs **on a Node server** loading locale files. In the browser it isn't exploitable. The ReDoS issues (moment, jquery-validation) can only freeze the user's own browser tab with crafted input. The **jquery-validation XSS is the real one**, so upgrade it first.

**core-web: no known advisories**

| Library | Version | Loaded by |
|---|---|---|
| jQuery | 3.5.1 (`wwwroot/lib/jquery`) and 3.5.1 slim (CDN, with SRI `integrity`) | `_Layout.cshtml:13`, `_Host.cshtml:59/62` |
| jquery-validation-unobtrusive | 3.2.9 | `_ValidationScriptsPartial` |
| Bootstrap | **5.3.0-alpha1**, a pre-release from 2022 | `_Host.cshtml`, `_Layout.cshtml` |
| popper.js | 1.16.1 | not referenced directly (Bootstrap's bundle includes its own Popper) |
| tempusdominus-bootstrap-4 | 5.38.0 | `_Layout.cshtml` |
| Chart.js | 2.9.4 (CDN, `_Host.cshtml:205`) | `_Host.cshtml` |
| Ladda | 0.9.4, from 2014 and abandoned | `_Host.cshtml:65`, `_Layout.cshtml:66` |

No advisories doesn't mean maintained: Bootstrap alpha, Ladda (2014) and Chart.js 2.x are old. Upgrade them when convenient, not for security.

**Supply-chain gap:** the CDN scripts for **moment 2.29.1** (cdnjs) and **Chart.js 2.9.4** (jsdelivr) have **no `integrity` (SRI) attribute**. If the CDN served a tampered file, the browser would run it. Either add `integrity="sha384-…" crossorigin="anonymous"` the way the jQuery tag does, or serve the files from `wwwroot` instead.

**core-web-api: Keycloak theme**

`KeyCloak/Dockerfile:36` copies `KeyCloak/MinnovareTheme` into the Keycloak image as theme **"Minnovare"**. It includes a full copy of an old Keycloak `common/resources` folder:

| Library | Version | Advisories |
|---|---|---|
| **AngularJS** (`angular` + plugins) | 1.8.0 | **10** (2 High, 5 Moderate, 3 Low), **no fix**: AngularJS has been end-of-life since Jan 2022 |
| **Bootstrap** | 3.4.1 | **2 Moderate XSS**, **no fix** (Bootstrap 3 is end-of-life) |
| jQuery | 3.5.1 | none |
| PatternFly | 3.59.3 | none |
| React / React DOM | 16.13.0 | none |
| ng-file-upload | 12.2.13 | none |

Most likely **not used by any page**, though not verified:
- Every `theme.properties` (account, admin, email, login, welcome) says `import=common/keycloak`, which is **Keycloak's own built-in** common resources, not this copy (that would be `common/Minnovare`).
- AngularJS was for the old admin console. The Dockerfile uses the Quarkus layout (`/opt/keycloak/lib/quarkus`), and Quarkus-based Keycloak no longer uses that console.
- The files are still **inside the image**, so they could be reached by URL.

Next steps:
- [ ] core-web: upgrade **jquery-validation → 1.22.1**, in both the CDN URL and `wwwroot/lib/jquery-validation`. Smoke-test the legacy forms that use client-side validation.
- [ ] core-web: use one **moment 2.31.0** (CDN with `integrity`, or local), replace `moment-with-locales.min.js` 2.24.0, and delete the unused `wwwroot/lib/moment.js` 2.27.0. Test the date pickers (tempusdominus) and the charts.
- [ ] core-web: add `integrity` (SRI) to the Chart.js CDN tag.
- [ ] Keycloak: confirm which theme each realm uses for login, account and admin. The 2026-09-15 Keycloak note says the live login theme is **Hexagon**. If no realm uses "Minnovare", remove `MinnovareTheme` (or at least its `common/` folder) from the image.
- [ ] Keycloak: find the real `Keycloak_Version` the image is built with (it's a Docker build arg, not set in the repo). The Keycloak server itself is a much bigger security surface than these theme files.

Not covered yet: the JS that NuGet packages serve under `_content/…` (Blazored.Typeahead, BlazorDateRangePicker, ChartJs.Blazor.Fork). Those come from the NuGet scan's packages and are small, but no tool has checked their JS separately. *(Checked 2026-10-29: no advisories for any of these, see 4.3.)*

#### 4.3 Upgrade done + full re-scan (2026-10-29)

**Changed on core-web `security-patch-2026-10`** (uncommitted):
- `wwwroot/lib/jquery-validation/dist/*` + `LICENSE.md`: **1.17.0 → 1.22.1**.
- `Pages/Shared/_ValidationScriptsPartial.cshtml`: non-Development now loads the **local** `~/lib/jquery-validation/dist/jquery.validate.min.js` (with `asp-append-version`) instead of `ajax.aspnetcdn.com/.../1.17.0`. The Microsoft CDN doesn't host 1.22.1 (404). The unobtrusive 3.2.9 tag is unchanged.
- `wwwroot/js/moment-with-locales.min.js` (legacy `_Layout`): **2.24.0 → 2.31.0**.
- `wwwroot/lib/moment.js/*`: **2.27.0 → 2.31.0**, and `Pages/_Host.cshtml` now loads this local copy instead of the cdnjs 2.29.1 tag. One moment version everywhere. `libman.json` updated to `moment.js@2.31.0`.
- `Pages/_Host.cshtml`: Chart.js 2.9.4 CDN tag now has `integrity="sha384-zNy6FEbO50N+Cg5wap8IKA4M/ZnLJgzc6w2NqACZaK0u0FXfOWRRJOnQtpZun8ha" crossorigin="anonymous"`. The hash is computed from the CDN file, which is byte-identical to the npm-registry-verified `chart.js@2.9.4` package.
- Files came from `npm pack`, and their sha512 matches the registry's `dist.integrity`.
- Verified: `dotnet build -c Release -warnaserror` gives 0 errors and 0 warnings; **49/49 tests pass**; the publish output contains 1.22.1 and 2.31.0.
- **Not verified in a browser:** legacy Razor Pages forms with client-side validation (1.20+ now escapes error-message HTML, so messages that relied on HTML show as text), tempusdominus date pickers and Chart.js time-axis charts.

**Re-scan: everything High or Critical that's left, and its status**

| Finding | Severity | Where | Actually loaded at runtime? | Status |
|---|---|---|---|---|
| **.NET runtime 8.0.23 on test, staging and PROD EC2** (Oct CVEs incl. remote code execution) | **Critical** | Servers, not the code | Yes | ❌ **Open.** Dev done (8.0.33); the other servers need step 5 |
| **3 Lambdas on `dotnet6`**; 5 `provided` (Amazon Linux 1) Lambdas still running zips built with SDK 8.0.417 (old runtime) | **Critical** (no patches) | AWS Lambda | Yes | ❌ **Open.** Step 6. `provided` ones get 8.0.33 on their next build and deploy from the updated agent |
| **jquery-validation 1.17.0** | **High** (2× ReDoS) + Moderate XSS | **core-web-api** `wwwroot/lib/jquery-validation`, `Areas/Identity/Pages/_ValidationScriptsPartial.cshtml` (PROD → `ajax.aspnetcdn.com/.../1.17.0`) | Yes, on the API's Identity pages | ✅ **Fixed 2026-10-29**, see "core-web-api change" below |
| **AutoMapper 10.0.0** | **High** | core-web-api, via IdentityServer4.EntityFramework.Storage | Yes (`AutoMapper.dll` 10.0.0 in the output) | ⚠️ **Exception needed.** Can't be fixed without replacing IdentityServer4 |
| **AngularJS 1.8.0** | **High** ×2 (+ 8 lower) | core-web-api `KeyCloak/MinnovareTheme/common` → Keycloak image | Probably not (themes import `common/keycloak`) | ⚠️ **Verify, then remove** the theme's `common/` from the image |
| System.Text.Json 6.0.0 | High | Both repos (Shared's `Microsoft.Extensions.Hosting` 6.0.0, IdentityServer4) | **No.** DLL absent from all build outputs; .NET 8's own 8.0.33 copy is used | ✅ Not exploitable. Optional: pin 8.0.6 to quiet the scanner |
| System.Net.Http 4.3.0, System.Text.RegularExpressions 4.3.0 | High | core-web-api, via NSubstitute → Castle.Core → NETStandard.Library 1.6.1, including the production Lambda projects | **No.** DLLs absent; .NET 8's own copies are used | ✅ Not exploitable. **Odd:** `NSubstitute` (a test library) is referenced by production projects such as `Minnovare.Core.MwdDataPurger` |
| serialize-javascript (via rollup-plugin-terser 7) | High | core-web `NodeJs` build tools | **No:** build-time only, never shipped | ⚠️ Low risk. Fix: replace `rollup-plugin-terser` with `@rollup/plugin-terser` |
| Newtonsoft.Json 9.0.1, System.Text.Json 8.0.4, System.Net.Http/RegEx 4.3.0 (core-web) | High | Test projects only | No | ✅ Test-only. Update xunit/bunit/test SDK when convenient |
| *(none)* | **Critical** | NuGet or npm | — | ✅ No Critical package findings in either repo |

**Moderate, shipped (for the next round):**
- **core-web-api views:** jQuery **3.3.1** (local + `ajax.aspnetcdn.com` CDN, 3 XSS CVEs, fixed 3.5.0) and Bootstrap **3.3.7** (CDN, 7 XSS CVEs) / **3.4.0** (local, 2 XSS CVEs) in `Views/Shared/_Layout.cshtml` and `_NoNavLayout.cshtml`.
- JwtBearer 3.0.0 (IdentityServer4).
- Swashbuckle.AspNetCore.SwaggerUI 6.2.3 (fix: ≥ 6.3.0).
- core-web: Microsoft.AspNetCore.Components 6.0.3 (not loaded; DLL absent from the output).
- Bootstrap 3.4.1 (Keycloak theme).

**Clean now:** core-web shipped npm packages (0); core-web's copied-in and CDN JS (jquery-validation 1.22.1, moment 2.31.0, jQuery 3.5.1, Bootstrap 5.3.0-alpha1, popper, tempusdominus, Chart.js 2.9.4, Ladda); NuGet JS packages (BlazorDateRangePicker 4.1.0, Blazored.Typeahead 4.7.0, BlazorTimePicker 1.2.0, ChartJs.Blazor.Fork 2.0.2); no native npm binaries (4.1).

Next steps:
- [ ] Step 5 on test → staging → PROD (Hosting Bundle 8.0.33). This is the biggest open risk.
- [x] core-web-api: jquery-validation 1.17.0 → 1.22.1, the same way as core-web (local file, drop the CDN tag). Done 2026-10-29, see below.

**core-web-api change (2026-10-29, `security-patch-2026-10`, uncommitted):**
- `Minnovare.Core.WebApi/wwwroot/lib/jquery-validation/dist/*`: **1.17.0 → 1.22.1** (same npm-verified files as core-web). `LICENSE.md` is unchanged apart from line endings, so git shows no diff for it.
- `Views/Shared/_ValidationScriptsPartial.cshtml`: non-Development now loads the local `~/lib/jquery-validation/dist/jquery.validate.min.js` instead of `ajax.aspnetcdn.com/.../1.17.0`.
- `Areas/Identity/Pages/_ValidationScriptsPartial.cshtml`: both environments now load the API's own `~/lib/jquery-validation/...` (1.22.1). Before, it used `~/Identity/lib/...`, the copy built into the **Identity UI package**, which is **1.19.5** in 8.0.33. That fixes the ReDoS but **not the XSS** (fixed in 1.20.0). In PROD it used the 1.17.0 CDN copy. The package still serves its 1.19.5 file at `/Identity/lib/...`, but no page references it any more.
- **Build fix caused by the package bump:** `Microsoft.Extensions.Configuration.Binder` 8.0 annotates `Get<T>()` as returning `T?`. With `<Nullable>enable</Nullable>` in `Minnovare.Core.SharedServices`, that produced CS8618 and CS8601 at `EmailSenderService.cs:21`, which **fails CI** (`TreatWarningsAsErrors`). Fixed with `Get<EmailConfig>()!`, which keeps runtime behaviour identical (a missing `email` section still gives null, as before).
- **Correction:** the earlier "CI-style build succeeded" (2026-10-28) came from an **incremental** build that didn't recompile, so it missed those warnings. Always verify with `--no-incremental` (or a clean checkout) when package versions change.
- Verified: `dotnet build -c Release --no-incremental -p:TreatWarningsAsErrors=true` succeeds for both repos (API: the only C# warning is the existing CS0618 `CompatibilityVersion.Version_3_0`, which `WarningsNotAsErrors` excludes and which also appears on `release/2.23` without my changes; core-web: 0 warnings). The API publish output contains jquery-validation 1.22.1. **API tests not run here**; run them locally against the `UnitTest` DB.
- [ ] core-web-api: jQuery 3.3.1 → 3.5.1 or newer and Bootstrap 3.x in the API's views. First check whether those MVC views and Identity pages are still used now that login is on Keycloak; if not, remove them.
- [ ] Write the AutoMapper / JwtBearer / IdentityServer4 exception (see the Security Scanning Standard Procedure note, section 4), with an expiry date tied to the IdentityServer4 replacement.
- [ ] Remove `NSubstitute` from production `.csproj` files (it belongs in test projects only).

### 5. EC2 servers (API + Web on Windows/IIS): install the 8.0.33 Hosting Bundle

Confirmed 2026-10-28: dev, test, staging and PROD all run on **plain EC2 Windows instances with IIS**. The only Beanstalk environment, `Minnovarecorewebapi-env`, was last modified in March 2022 and isn't used. The apps are published framework-dependent, so **the Hosting Bundle installed on each server decides the .NET runtime**.

You don't need a code release for this step. Installing the bundle on a server patches the runtime CVEs for the build already deployed there, because .NET 8 apps automatically use the highest 8.0.x installed.

**Order:** dev → test → staging → PROD. Do one server at a time and finish the checks before moving to the next.

Record each server as you go:

| Env     | Instance ID / name | Runtime before | Runtime after | Date | By  |
| ------- | ------------------ | -------------- | ------------- | ---- | --- |
| dev     |                    |                |               |      |     |
| test    |                    |                |               |      |     |
| staging |                    |                |               |      |     |
| PROD    |                    |                |               |      |     |

#### 5.1 Before you start (each server)
- [ ] **Downtime:** there is no load balancer, so restarting IIS takes the site offline for about a minute. For PROD, book a maintenance window and tell users.
- [ ] **Rollback point:** EC2 console → the instance → **Actions → Image and templates → Create image**, or snapshot its EBS volume. Wait until it shows *available*.
- [ ] **Connect:** RDP, or **Systems Manager → Session Manager**. Open **PowerShell as Administrator**.
- [ ] **Record the current runtime** in the table:
  ```powershell
  dotnet --list-runtimes
  ```

#### 5.2 Install the Hosting Bundle 8.0.33
The URL and SHA-512 below come from Microsoft's [.NET 8 releases.json](https://github.com/dotnet/core/blob/main/release-notes/8.0/releases.json), entry 8.0.33, file `dotnet-hosting-win.exe`. It bundles the .NET runtime, the ASP.NET Core runtime and the IIS module (ANCM 18.0.26296.33).
```powershell
New-Item -ItemType Directory -Force C:\temp | Out-Null
$out = "C:\temp\dotnet-hosting-8.0.33-win.exe"
Invoke-WebRequest "https://builds.dotnet.microsoft.com/dotnet/aspnetcore/Runtime/8.0.33/dotnet-hosting-8.0.33-win.exe" -OutFile $out

# Must print True. If it prints False, stop and delete the file.
(Get-FileHash $out -Algorithm SHA512).Hash -eq "0DA4A03349A86A2E028B26F2D0EE705F556E59BF4821FA9432EF9A7B6608E0FCCE225250829C92D58E14E57DA0758CF564B4205D4F7C69A6079658E6EE0DEA1E"

# ExitCode 0 = installed; 3010 = installed but Windows wants a reboot
(Start-Process $out -ArgumentList "/install","/quiet","/norestart","/log","C:\temp\hosting-8.0.33.log" -Wait -PassThru).ExitCode

# Restart IIS so the app pools load the new runtime
net stop was /y
net start w3svc
```
- If the server has **no internet access**, download the file on your machine, check the hash there, and copy it over (via RDP, or an S3 bucket plus `aws s3 cp` on the server). Then run the last three commands.
- **Exit code 3010:** plan a reboot in the same window. The IIS restart is usually enough for the apps, but finish what Windows asked for.

#### 5.3 Verify (each server)
- [ ] `dotnet --list-runtimes` lists `Microsoft.AspNetCore.App 8.0.33` and `Microsoft.NETCore.App 8.0.33`. Record it in the table.
- [ ] **IIS Manager → Application Pools:** `CoreApiAppPool` and `CoreWebAppPool` show *Started*.
- [ ] Open the API and Web URLs in a browser, log in, and open a report page.
- [ ] Look for start-up errors:
  - **Event Viewer → Windows Logs → Application:** no errors from *IIS AspNetCore Module V2*.
  - App logs: `C:\inetpub\AspNetCoreWebApps\api\logs` and `C:\inetpub\AspNetCoreWebApps\web\logs`.
- [ ] Leave the older 8.0.x runtimes installed for now; the apps already use 8.0.33. Remove them later via **Apps & features** once everything has been stable for a week.

#### 5.4 Roll back (only if 5.3 fails)
1. **Apps & features** → uninstall *Microsoft .NET 8.0.33 – Windows Server Hosting* plus the *Microsoft .NET Runtime 8.0.33* and *ASP.NET Core 8.0.33* entries.
2. Run `net stop was /y` and `net start w3svc`. The apps fall back to the previous 8.0.x still installed.
3. If the site still doesn't come back, restore from the image or snapshot taken in 5.1.

#### 5.5 Keep it from going stale
- [ ] Optional proof without RDP: log `System.Runtime.InteropServices.RuntimeInformation.FrameworkDescription` once at startup in the API and Web (`Startup.cs` / `Program.cs`). The logs then show e.g. `.NET 8.0.33` on every server.
- [ ] Turn on **Microsoft Update** for other Microsoft products on each server (Settings → Windows Update → Advanced options), or add this install to the monthly patch routine. Each new .NET security release then needs one more pass of 5.2–5.3.

### 6. Lambdas → .NET 10 (recommended now, not later)

Why skip .NET 8 for these:
- `dotnet6`: deprecated 2024-12-20. Updates blocked from 2027-08-31.
- `provided` (Amazon Linux 1): deprecated 2024-01-08.
- `dotnet8`: deprecated **2026-11-10**.
- `dotnet10`: supported until 2028-11-14.

A net10.0 Lambda project can still reference the net8.0 libraries (`Minnovare.Core.LambdaCommon`, Shared, Database), so only the 8 Lambda projects and their test projects change target. That needs the .NET 10 SDK (10.0.403) locally and in TeamCity.

#### 6.0 How environments are separated (found 2026-10-29)
- **One function per Lambda, shared by all environments.** Names have no env suffix (account `220546320512`, ap-southeast-2).
- **Each environment uses its own alias:** `CloudDevelopment`, `Testing`, `Staging`, `Production` (the `Alias` enum in `Minnovare.Core.LambdaPurger/Function.cs:13`). LambdaPurger deletes versions that no alias points to and are older than 1 month.
- **The environment (and so the database) comes from the event payload**, not from the alias: `input.Environment` → `Environments.Secrets.SqlServer(environment)` (`Minnovare.Core.LambdaCommon/LambdaFunctionDbAccess.cs:47-63`, `CalculateSiteSummaryData/Function.cs:122`).
  - ⇒ A dev trial is isolated **only if** the dev trigger calls the **`CloudDevelopment` alias** *and* sends `"Environment": "CloudDevelopment"`.
  - ⇒ A console **Test** event with `"Environment": "Production"` would hit the **PROD database**, whatever version you test.
- **Published versions are frozen:** a version keeps its runtime, layers and environment variables forever. Changing `$LATEST` and publishing a new version doesn't change the versions the other aliases point to. That's what makes alias-by-alias rollout and rollback safe.

What the read-only CLI showed (2026-10-29). The `s3user-staging` login can't list aliases, versions or runtime settings, so use the console with a proper role for the rest:

| Function | Runtime | Layer | Env vars | Mem / timeout | VPC | Role |
|---|---|---|---|---|---|---|
| Minnovare-Core-ComplianceSummaryProcessor | dotnet6 | — | `DOTNET_SHARED_STORE` | 256 MB / 900 s | 3 subnets | lambda_exec_MwdDataProcessor |
| Minnovare-Core-DailyEmailGenerator | dotnet6 | — | `AWS_LAMBDA_HANDLER_LOG_LEVEL` | 256 / 600 | 1 subnet | lambda_vpc_basic_execution |
| Minnovare-Core-ProductivityReportProcessor | dotnet6 | — | — | 256 / 300 | 3 | lambda_exec_MwdDataProcessor |
| Minnovare-Core-MwdDataProcessor | provided | **LayerCoreRuntime:1** | `DOTNET_SHARED_STORE` | 1024 / 899 | 3 | lambda_exec_MwdDataProcessor |
| Minnovare-Core-MwdDataPurger | provided | — | `DOTNET_SHARED_STORE` | 256 / 200 | 3 | lambda_exec_MwdDataProcessor |
| Minnovare-Core-CalculateHoleSettle | provided | — | `DOTNET_SHARED_STORE` | 1024 / 300 | 3 | lambda_exec_MwdDataProcessor |
| CalculateSiteSummaryData | provided | **LayerCoreRuntime:1** | `DOTNET_SHARED_STORE` | 256 / 600 | 3 | lambda_exec_CalculateSiteSummaryData |
| LambdaPurger | provided | — | — | 256 / 120 | 3 | lambda_exec_LambdaPurger |

**Confirmed from a downloaded package (2026-10-29), `CalculateSiteSummaryData`:**
- **Self-contained .NET 8.0.23.** `bootstrap.runtimeconfig.json` has `"tfm": "net8.0"` and `includedFrameworks` Microsoft.NETCore.App **8.0.23** + Microsoft.AspNetCore.App **8.0.23**.
- `System.Private.CoreLib.dll` 8.0.2325 and `libcoreclr.so` are inside the zip (388 files).
- Built by **Build Api #2.24.869** (commit `de95673`, Shared `e547e2e`), i.e. **before** the TeamCity agent got SDK 8.0.427. So it's **missing the 13 Oct and 25 Oct .NET fixes**, including the Brotli CVE (`libSystem.IO.Compression.Native.so` is in the package).
- The function therefore doesn't need `LayerCoreRuntime` or `DOTNET_SHARED_STORE` for .NET itself; they're probably leftovers from the .NET Core 3.1/6 days.
- The next deploy of a build made **after** 2026-10-28 (e.g. #2.24.871 or later) bundles .NET 8.0.33. It's still on Amazon Linux 1 (`provided`), though, so the move to `dotnet10` is still needed.
- How to check others: Actions → Export function → Download deployment package → open `bootstrap.runtimeconfig.json` (`includedFrameworks` = bundled .NET version) and `bootstrap.dll` → Properties → Details (= build number).

**Confirmed from a downloaded package (2026-10-29), `Minnovare-Core-DailyEmailGenerator` (`$LATEST`):**
- Also **self-contained .NET 8.0.23** (`net8.0`/`linux-x64`, 392 files including `System.Private.CoreLib.dll` and `libcoreclr.so`), **build 2.24.869**. Yet the function's runtime setting is managed **.NET 6**, and the handler is class-library style (no `bootstrap` executable).
- Calls in the last 30 days, per alias (CloudWatch `Resource` dimension): **Production 30**, Testing 2, CloudDevelopment 0, Staging 0, **`$LATEST` 0**.
- ⇒ **PROD runs an older version** (whatever the `Production` alias points to), and the 2.24.869 package on `$LATEST` has **never been called**. Check in the console: **Aliases → Production → version number**, then **Versions → that version → runtime and last modified**.
- ⇒ The TeamCity build publishes these Lambdas **self-contained** even though they use AWS-managed runtimes. For a managed runtime (`dotnet8`/`dotnet10`) the right build is **framework-dependent** (no bundled runtime). The bundled .NET 8 files may conflict with the .NET 10 host, so **test before relying on a console-only runtime switch**.

All are x86_64 Zip packages of about 34–52 MB, and no SQS/stream event-source mappings exist. `DOTNET_SHARED_STORE=/opt/dotnetcore/store/` plus `LayerCoreRuntime` means some .NET libraries come from an **old layer**, not from the zip.

#### 6.1 AWS console checks before the dev trial (per function)
Lambda console → **Functions** → the function. Write the answers down; they're your rollback information.
1. **Aliases tab:** which **version** each of `CloudDevelopment`, `Testing`, `Staging` and `Production` points to. If `CloudDevelopment` and `Production` point to the **same** version, that's fine. You'll move only `CloudDevelopment`.
2. **Versions tab:** the **runtime** of each version an alias uses (older versions show `dotnet6` / `provided`).
3. **Triggers.** Open the alias first (**Aliases → CloudDevelopment**), then **Configuration → Triggers**. Repeat for the unqualified function. A trigger on the **unqualified function / `$LATEST`** is dangerous: any change to `$LATEST` reaches it immediately. Note which environment it belongs to.
4. **What calls it and with which payload** (the console Triggers list doesn't show everything):
   - **Amazon EventBridge → Rules**, and **EventBridge → Scheduler → Schedules**: find targets with this function. Check the **target ARN suffix** (`…:CloudDevelopment`?) and the **Input** JSON (`"Environment": "CloudDevelopment"`?).
   - **Step Functions → State machines** (the API references `AWSSDK.StepFunctions`): open each definition and search for the function name/ARN and the alias suffix.
   - **Configuration → Permissions → Resource-based policy statements**: who is allowed to invoke which alias (EventBridge rules, the API's role, other accounts).
5. **Code → Runtime settings:** runtime, handler, architecture. **Edit runtime management configuration** should normally say *Auto*.
6. **Layers** (MwdDataProcessor, CalculateSiteSummaryData): **Lambda → Layers → LayerCoreRuntime → Version 1**. Note its *compatible runtimes*, created date and description. With `dotnet10` the layer and `DOTNET_SHARED_STORE` must **both be removed**.
7. **Configuration → Environment variables:** remove `DOTNET_SHARED_STORE` on the new version and keep the others (`AWS_LAMBDA_HANDLER_LOG_LEVEL`).
8. **Configuration → Asynchronous invocation:** retries, destinations or a dead-letter queue (failures may go there instead of the logs).
9. **Monitor**, with the `CloudDevelopment` alias selected: the **baseline for the last 7 days**: invocations, errors, duration, throttles. Also look at **CloudWatch → Log groups → `/aws/lambda/<function>`** for errors that already exist. Without a baseline you can't tell whether an error after the change is new.
10. **Account level:** **AWS Health Dashboard → Scheduled changes** and **Trusted Advisor → Lambda functions using deprecated runtimes**. They should list these functions, which confirms nothing is missing from our list.
11. **Your permissions:** the trial needs `lambda:UpdateFunctionConfiguration`, `UpdateFunctionCode`, `PublishVersion` and `UpdateAlias`. `s3user-staging` can't even list aliases, so use a role that can.

**Not in the AWS console, but decides everything: the Octopus deploy step.** Build Api pushes the Lambda zips to Octopus. Open the Octopus project's deployment process and check, for each Lambda step:
- which **runtime** it sets (if it's still `dotnet6`/`provided`, the next deploy undoes the change);
- whether it **publishes a version and moves an alias per environment**;
- which **handler**, **layers** and **environment variables** it applies.

The runtime change has to be made **there** (or in what Octopus reads); changing it by hand in the console only works until the next deploy.

#### 6.2 Dev trial (CloudDevelopment only)
1. **Start with one low-risk function:** `Minnovare-Core-ProductivityReportProcessor` (managed `dotnet6`, no layer, no special env vars). Avoid `LambdaPurger` (deletes versions), `MwdDataPurger` (deletes data) and `DailyEmailGenerator` (sends emails) as the first one.
2. Code: `net10.0` in the csproj and `"framework": "net10.0"`, `"function-runtime": "dotnet10"` in `aws-lambda-tools-defaults.json`. Build on the agent after SDK 10.0.403 is installed (step 7, `$Channel = '10.0'`).
3. Deploy to **CloudDevelopment only** through Octopus. That should create a **new version** and point the **`CloudDevelopment` alias** at it. Then check: Aliases tab → `CloudDevelopment` → new version → runtime `dotnet10`. `Production` still points to the old version.
4. **Test** tab → select the `CloudDevelopment` alias → test event with **`"Environment": "CloudDevelopment"`**. Never `Production` here.
5. Compare with the 6.1 baseline (errors, duration, logs) for at least one normal scheduled run.
6. **Rollback:** Aliases → `CloudDevelopment` → **Edit** → set the version back to the one you wrote down in 6.1 step 1. That takes seconds and touches no other environment.
7. When it's stable, repeat for the next function, then for `Testing` → `Staging` → `Production`.

Per function:

| Function | Now | Change to |
|---|---|---|
| Minnovare-Core-ComplianceSummaryProcessor | `dotnet6` | `dotnet10` |
| Minnovare-Core-DailyEmailGenerator | `dotnet6` | `dotnet10` |
| Minnovare-Core-ProductivityReportProcessor | `dotnet6` | `dotnet10` |
| Minnovare-Core-MwdDataProcessor | `provided` | `dotnet10` (or `provided.al2023` if it must stay self-contained) |
| Minnovare-Core-MwdDataPurger | `provided` | same |
| Minnovare-Core-CalculateHoleSettle | `provided` | same |
| CalculateSiteSummaryData | `provided` | same |
| LambdaPurger | `provided` | same |
| TestRecalc | `dotnetcore3.1`, unchanged since 2021 | Confirm it's unused, then the owner deletes it |

- [ ] In each Lambda `.csproj`: `<TargetFramework>net10.0</TargetFramework>`. Bump `Amazon.Lambda.RuntimeSupport` (→ 2.3.0), `Amazon.Lambda.Core` (→ 3.4.0) and `Amazon.Lambda.Serialization.SystemTextJson` (→ 3.0.1), all to the same versions everywhere.
- [ ] In each `aws-lambda-tools-defaults.json`:
  - [ ] `"framework": "net10.0"`.
  - [ ] `"function-runtime": "dotnet10"`.
  - [ ] Remove `"msbuild-parameters": "--self-contained true"` when moving to the managed runtime.
  - [ ] Remove the `DOTNET_SHARED_STORE` environment variable.
  - [ ] Keep the handler as it is (`bootstrap::Namespace.Function::FunctionHandler`) and test it: `dotnet10` loads the handler by assembly name.
- [ ] Run the Lambda test projects locally.
- [ ] Deploy safely. LambdaPurger shows functions use versions and aliases:
  1. Publish a new version.
  2. Invoke it on staging with a real payload.
  3. Move the alias to it.
  4. To roll back, point the alias back.
  Owner of the TeamCity Lambda deploy: ___
- [ ] Verify:
  ```
  aws lambda list-functions --region ap-southeast-2 --query "Functions[].[FunctionName,Runtime]" --output table
  ```
  The Runtime column should show only `dotnet10`.

**Fallback** if .NET 10 can't be ready in time: `net8.0` + `dotnet8`. Updates stay possible until 2027-08-31, but AWS stops patching after 2026-11-10.

### 7. TeamCity build agent: update .NET SDK and Node (reusable procedure)

Use this every time a .NET or Node security release comes out, or when a new SDK major (e.g. 10.0) is needed. The scripts look up the **latest version, download URL and official checksum** themselves, so normally you only change the first line of each script.

**The agent:** TeamCity → Agents → **Minnovare Build**. It's EC2 `i-0f95898d136a36f58` (Windows Server 2019) in the Default pool, and builds **Build Api**, **Build Web** and **Package Management**. Agent home: `C:\TeamCity\buildAgent`, work dir: `D:\TeamCity\buildAgent\work`, Windows service: **TeamCity Build Agent** (`TCBuildAgent`).

**Rules for all commands below:**
- Run them **on the agent machine** (RDP), in **Windows PowerShell as Administrator**. Not cmd: in cmd, type `powershell` first.
- Paste **one whole block at a time** into the **same window**. A new window forgets the variables (`$file`, `$hash`…), which gives *"Cannot bind argument to parameter 'Path' because it is null"*. If that happens, paste the whole block again.
- A download prints **nothing** when it works. The block prints its own result lines.

#### 7.1 Check what the agent has (no build needed)
1. In TeamCity: **Agents → Minnovare Build → Parameters → Configuration Parameters**, press **Ctrl+F**, and search `DotNet`. The SDK versions TeamCity detected are in the parameter names.
2. On the agent (PowerShell):
```powershell
dotnet --list-sdks
node -v
npm -v
Get-Service TCBuildAgent | Select-Object Name, Status
```
3. Compare with the latest secure versions. Run this on any machine with PowerShell:
```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
foreach ($ch in '8.0','10.0') {
  $m = Invoke-RestMethod "https://raw.githubusercontent.com/dotnet/core/main/release-notes/$ch/releases.json"
  "{0}: latest SDK {1}, runtime {2}, support ends {3}" -f $ch, $m.'latest-sdk', $m.'latest-release', $m.'eol-date'
}
$all = Invoke-RestMethod https://nodejs.org/dist/index.json
foreach ($major in '24','26') {
  $r = $all | Where-Object { $_.version -like "v$major.*" } | Select-Object -First 1
  "Node {0}: newest {1} ({2}), released {3}, security release: {4}" -f $major, $r.version, $r.lts, $r.date, $r.security
}
```
If the agent is already on those versions, stop here.

**How SDK versions work:** an SDK like `8.0.427` belongs to the **8.0.4xx band**. Installing a newer SDK in the **same band** *replaces* the older one (8.0.417 disappeared on 2026-10-28). An SDK from a **different band or major** (e.g. 10.0.403) is installed **next to** the existing ones.

#### 7.2 Stop builds on the agent
TeamCity → **Agents → Minnovare Build → Disable…**, with a comment like "Installing .NET SDK x / Node y". Wait until no build is running on it. It's the only agent, so **no builds run while it's disabled**: pick a quiet time and tell the team.

#### 7.3 Install the .NET SDK
Paste the whole block. Change only `$Channel`: `'8.0'` for .NET 8 patches, `'10.0'` for .NET 10.
```powershell
$Channel = '8.0'      # <-- the only line to change: '8.0' or '10.0'

$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue'
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
$meta = Invoke-RestMethod "https://raw.githubusercontent.com/dotnet/core/main/release-notes/$Channel/releases.json"
$sdkVersion = $meta.'latest-sdk'
$sdk  = $meta.releases.sdks | Where-Object { $_.version -eq $sdkVersion } | Select-Object -First 1
$asset = $sdk.files | Where-Object { $_.rid -eq 'win-x64' -and $_.name -like '*.exe' }
New-Item -ItemType Directory -Force C:\temp | Out-Null
$file = "C:\temp\dotnet-sdk-$sdkVersion-win-x64.exe"
"SDK $sdkVersion (runtime $($sdk.'runtime-version')) from $($asset.url)"
Invoke-WebRequest $asset.url -OutFile $file
$actual = (Get-FileHash $file -Algorithm SHA512).Hash
if ($actual -ne $asset.hash.ToUpper()) { Remove-Item $file; throw "CHECKSUM MISMATCH - file deleted, do NOT install" }
"Checksum OK (SHA-512 from Microsoft's releases.json)"
$exit = (Start-Process $file -ArgumentList '/install','/quiet','/norestart','/log',"C:\temp\sdk-$sdkVersion.log" -Wait -PassThru).ExitCode
"Installer exit code: $exit  (0 = OK, 3010 = OK but reboot requested; anything else: see C:\temp\sdk-$sdkVersion.log)"
& "$env:ProgramFiles\dotnet\dotnet.exe" --list-sdks
```
The install can sit silently for a few minutes. Wait for the `--list-sdks` output at the end.

#### 7.4 Install Node (newest release of the major line you choose)
Paste the whole block. `$Major = '24'` takes the newest 24.x, which is what you want for security patches. Moving to a **new major** (e.g. `'26'`, LTS since Oct 2026) is a deliberate change: test Build Web on every supported branch afterwards. To pin an exact version, set `$Version = 'v24.22.1'`.
```powershell
$Major   = '24'       # <-- the major line to stay on
$Version = ''         # <-- empty = newest of $Major; or an exact version, e.g. 'v24.22.1'

$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue'
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
if (-not $Version) { $Version = ((Invoke-RestMethod https://nodejs.org/dist/index.json) | Where-Object { $_.version -like "v$Major.*" } | Select-Object -First 1).version }
$name = "node-$Version-x64.msi"
$expected = ((Invoke-WebRequest "https://nodejs.org/dist/$Version/SHASUMS256.txt" -UseBasicParsing).Content -split "`n" | Where-Object { $_ -match "  $name$" }) -replace '\s+.*$',''
if (-not $expected) { throw "No checksum found for $name" }
New-Item -ItemType Directory -Force C:\temp | Out-Null
$file = "C:\temp\$name"
"Node $Version from https://nodejs.org/dist/$Version/$name"
Invoke-WebRequest "https://nodejs.org/dist/$Version/$name" -OutFile $file
if ((Get-FileHash $file -Algorithm SHA256).Hash -ne $expected.ToUpper()) { Remove-Item $file; throw "CHECKSUM MISMATCH - file deleted, do NOT install" }
"Checksum OK (SHA-256 from nodejs.org SHASUMS256.txt)"
$exit = (Start-Process msiexec.exe -ArgumentList '/i',$file,'/qn','/norestart','/l*v',"C:\temp\$name.log" -Wait -PassThru).ExitCode
"Installer exit code: $exit  (0 = OK, 3010 = OK but reboot requested)"
```
Then open a **new** PowerShell window (it picks up the new PATH) and check:
```powershell
node -v
npm -v
```

#### 7.5 Restart the agent and re-enable it
```powershell
Restart-Service -DisplayName 'TeamCity Build Agent'
Start-Sleep -Seconds 20
Get-Service TCBuildAgent | Select-Object Name, Status
```
- *"WARNING: Waiting for service … to start"* is normal. `Status` must show **Running**.
- If it stays stopped, check the end of the agent log: `Get-Content C:\TeamCity\buildAgent\logs\teamcity-agent.log -Tail 30`.

In TeamCity:
1. Refresh the agent page until it says **Connected** (1–2 minutes).
2. Click **Enable**.
3. Check **Parameters → Configuration Parameters** (Ctrl+F `DotNet`) shows the new SDK.

#### 7.6 Prove the builds still work
Run **Build Api** and **Build Web** on the newest `release/*` branch (Run → pick the branch). Both must be green.
- If **Build Web** fails in the `npm install` / `npm run build-prod` step after a Node major change, send the log. To roll back, see 7.7.
- Optional proof in the log: expand **Step 2 (Build API)** and search for the SDK version.

#### 7.7 Roll back (only if 7.6 fails)
- **Node:** run block 7.4 with `$Version` set to the previous version (e.g. `'v16.18.0'`). The MSI downgrades in place. Restart the agent (7.5).
- **.NET SDK:** the old same-band SDK was replaced. Set `$Channel` and pick the previous SDK from `$meta.releases.sdks` (e.g. `| Where-Object version -eq '8.0.417'`) in block 7.3, then restart the agent. Usually not needed: the branches' `global.json` uses `latestPatch` (see table below).

#### 7.8 After every run
- [ ] Add a row to the run log below.
- [ ] Update the "SDK used now" table if a new band or major was installed.

**Run log**

| Date | SDK before → after | Node before → after | Proof builds | By |
|---|---|---|---|---|
| 2026-10-28 | 8.0.417 → **8.0.427** (runtime 8.0.33); 2.2.104, 3.1.301, 5.0.203, 5.0.300 and 6.0.101 unchanged | v16.18.0 → **v24.22.1** (npm 11.19.1) | Build Api #2.24.871 ✅ (141 passed, 33 ignored), Build Web ✅ on `release/2.24` | CULI |

**Which SDK each branch uses after an update** (from each branch's `global.json`, checked 2026-10-28):

| Branch(es) | `global.json` | SDK used now |
|---|---|---|
| `release/2.22`–`2.25` (both repos) | `8.0.417` + `latestPatch` | **8.0.427**: newest patch in the 8.0.4xx band, no branch change needed |
| `release/2.20`, `2.21`, `master` | `6.0.101` + `feature` | **6.0.101**, unchanged |

- **Node applies to every branch.** No core-web branch pins Node (no `engines` in `NodeJs/package.json`, no `.nvmrc`). Expect extra `npm warn` lines after an npm major (e.g. `core-js` *install-scripts not covered by allowScripts*, which is harmless).
- **Bitbucket Pipelines aren't affected:** each branch installs its own Node and SDK image from `bitbucket-pipelines.yml`.
- **Self-contained Lambdas** (`provided` runtime, `--self-contained true`) bundle the agent's runtime. A new SDK reaches them only with the **next build and Octopus deploy**.

**What the build pipeline is** (Build Api #2.24.871, 15 steps): Build API → Test API → Build DB Migrator → the Lambdas (Shift Summary Generator, MWD Data Processor, MWD Data Purger, Lambda Purger, Productivity Report Processor, Hole Settle, Compliance Summary Processor, Daily Health Check) → Copy Output → **Upload Octopus Packages** → **Set build information (Octopus)**. So Build Api pushes the release packages to **Octopus Deploy** itself.

Still to do:
- [ ] Confirm why **Package Management** no longer triggers (check its **Triggers** and **Dependencies** pages), and that Octopus lists Build Api #2.24.871 as a package version.
- [ ] Optional: a first build step `dotnet --info` / `node -v` in Build Api and Build Web, so every log records the versions.
- [ ] Before the Lambda → .NET 10 step (step 6): run 7.2–7.6 with `$Channel = '10.0'`. It installs next to 8.0, nothing is replaced.
- [ ] Later cleanup: the out-of-support SDKs 2.2.104, 3.1.301, 5.0.x and 6.0.101 (6.0.101 is still needed by `release/2.20`, `2.21` and `master`).
- [ ] TeamCity server 2026.2.1 is available. That's a separate upgrade; plan it on its own.

### 8. Done when

- [ ] Local, Bitbucket and TeamCity show SDK 8.0.427, runtime 8.0.33, Node v24.22.1.
  - [x] Local machine (2026-10-28)
  - [x] TeamCity agent "Minnovare Build" (2026-10-28, see step 7)
  - [ ] Bitbucket Pipelines: only once the security branches are merged (the `dotnet --info` line will show it)
- [ ] `dotnet --list-runtimes` on the dev, test, staging and PROD EC2 servers shows ASP.NET Core 8.0.33 (the table in step 5 is filled in).
- [ ] All Minnovare Lambdas show `dotnet10`.
- [ ] `dotnet list package --vulnerable --include-transitive` and `npm audit --omit=dev` show no Critical/High, or each one left is listed as accepted.
- [ ] PDF export, login and the main report pages smoke-tested on staging.

## Phase 2 — API and Web to .NET 10 (start before 2026-11-10, finish in weeks)

.NET 8 gets no patches after 2026-11-10. .NET 10 LTS is supported until 2028-11-14.

- [ ] Branch from the PROD release. Set `global.json` to `10.0.403` and the CI image to `mcr.microsoft.com/dotnet/sdk:10.0`.
- [ ] Every csproj: `net8.0` → `net10.0`, including the Shared submodule. **The submodule change must be bumped in both repos.**
- [ ] Microsoft packages 8.0.33 → 10.0.x. EF Core 10: read the breaking changes list. Check whether `dotnet ef migrations add` produces an empty migration. If it doesn't, review it; apply only to **local** DBs with `$env:ASPNETCORE_ENVIRONMENT='Development'`, after `dotnet ef dbcontext info` shows localhost.
- [ ] Retarget or delete the net6.0 side tools (Console, Runners, KcUserMigrator, CalibrationPreProcessor, CalculateSiteSummaryDataRefactored, `Shared.Tests`, `NunitTests`).
- [ ] EC2 servers: install the 10.0.x Hosting Bundle with the step 5 procedure (URL and hash from the .NET 10 releases.json) **before** deploying the net10 build. Keep 8.0.33 installed until the net10 build is live. Order: dev → test → staging → PROD.
- [ ] Full regression on staging, including Keycloak/OIDC login, reports and CSV/PDF export.

## Out of scope

- **IdentityServer4** (API) and **IdentityModel** (Web) were removed from nuget.org and get no fixes. Replacing them (Duende, Keycloak-only or OpenIddict) is a separate architecture decision and ticket.
- Build-only npm majors (rollup, eslint 7 → 9+, chart.js 4, date-fns 4): do these when convenient, not for security.

## Sources

- [AWS Lambda runtimes and deprecation dates](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html)
- [.NET 8.0.33 release notes](https://github.com/dotnet/core/blob/main/release-notes/8.0/8.0.33/8.0.33.md)
- [.NET 8 releases.json](https://github.com/dotnet/core/blob/main/release-notes/8.0/releases.json)
- [.NET 10 releases.json](https://github.com/dotnet/core/blob/main/release-notes/10.0/releases.json)
- [Node.js October 2026 security releases](https://nodejs.org/en/blog/vulnerability/october-2026-security-releases)
