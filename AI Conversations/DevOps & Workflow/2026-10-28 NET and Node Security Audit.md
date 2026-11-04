# .NET and Node Security Audit — core-web and core-web-api

As of 2026-10-28.

**Takeaway:** Both solutions target .NET 8. But the core-web pipeline still builds with **Node 16** and an old SDK image (**8.0.417**), the Lambda deploy configs still say **.NET 6**, and **jsPDF 2.5.1** (shipped to browsers) has critical advisories. **.NET 8 support ends on 2026-11-10**, so plan the move to .NET 10 LTS.

**Update 2026-10-29:** the package fixes are done on branch `security-patch-2026-10` in both repos (based on `release/2.24`, **not yet committed**). See **[[#Package references updated (security-patch-2026-10)]]** below for every change.

## Upgrade targets

| Component | Latest secure version | Notes |
|---|---|---|
| .NET 8 runtime / SDK | **8.0.33 / 8.0.427** (25 Oct 2026, out of band) | End of support 2026-11-10 |
| .NET 10 LTS runtime / SDK | **10.0.14 / 10.0.403** | Supported until 2028-11-14 |
| Node.js 24 LTS | **24.22.1** (21 Oct 2026) | Other fixed lines: 22.23.4, 26.12.1 |
| jsPDF | **4.2.1** | Major version jump: retest PDF export |

## .NET — what we use

| What | We use | Status | Upgrade to |
|---|---|---|---|
| Projects in `Minnovare.Core.WebApi.sln` and `Minnovare.Core.Web.sln` | net8.0 | OK until 2026-11-10 | 8.0.33 now, .NET 10 next |
| `global.json` (both repos) | SDK 8.0.417 + `latestPatch` | Rolls forward once 8.0.427 is installed | Install SDK 8.0.427 |
| core-web-api pipeline (`bitbucket-pipelines.yml:6`) | `mcr.microsoft.com/dotnet/sdk:8.0` | OK, follows the latest 8.0 | — |
| **core-web pipeline** (`bitbucket-pipelines.yml:6`) | `mcr.microsoft.com/dotnet/sdk:8.0.417` | Pinned to an old SDK, misses the Oct fixes | `sdk:8.0` or `sdk:8.0.427` |
| **Lambda deploy configs** (`aws-lambda-tools-defaults.json`: CalculateHoleSettle, CalculateSiteSummaryData, ComplianceSummaryProcessor, DailyEmailGenerator, MwdDataProcessor, MwdDataPurger, LambdaPurger, ProductivityReportProcessor) | `"framework": "net6.0"`, runtime `dotnet6` or `provided` | Don't match the net8.0 `.csproj`. .NET 6 unsupported since Nov 2024; AWS has deprecated `dotnet6` | `net8.0` / `dotnet8` |
| Side tools outside the solutions (Console tools, Runners, KcUserMigrator, CalibrationPreProcessor, CalculateSiteSummaryDataRefactored, `Minnovare.Core.Shared.Tests`, core-web `NunitTests`) | net6.0 | Unsupported, but not deployed | net8.0, or delete if dead |
| Dev machine (checked 2026-10-28) | runtimes 8.0.31 / 8.0.32, SDK 8.0.426, also 6.0.36 and 10.0.12 | One release behind | 8.0.33 / 8.0.427 |

### Runtimes actually running (checked 2026-10-28)

**Dev machine:** .NET runtimes 6.0.36, 8.0.31, 8.0.32 and 10.0.12. .NET 8 apps roll forward to the highest installed patch, so they run on **8.0.32**. 8.0.33 is not installed. SDKs: 6.0.428, 8.0.426, 10.0.401.

**AWS Lambda** (account 220546320512, ap-southeast-2, read with the `s3user-staging` CLI user):

| Function | Runtime | Last deployed |
|---|---|---|
| Minnovare-Core-DailyEmailGenerator | **dotnet6** (managed, out of support) | 2026-10-26 |
| Minnovare-Core-ComplianceSummaryProcessor | **dotnet6** | 2026-10-26 |
| Minnovare-Core-ProductivityReportProcessor | **dotnet6** | 2026-10-26 |
| Minnovare-Core-MwdDataProcessor | provided (custom runtime, the .NET version is inside the package) | 2026-10-26 |
| Minnovare-Core-MwdDataPurger | provided | 2026-10-26 |
| Minnovare-Core-CalculateHoleSettle | provided | 2026-10-26 |
| CalculateSiteSummaryData | provided | 2026-10-26 |
| LambdaPurger | provided | 2026-10-26 |
| TestRecalc | **dotnetcore3.1** (out of support since Dec 2022) | 2021-05-19, looks abandoned |

The three `dotnet6` functions run on the AWS-managed .NET 6 runtime even though their `.csproj` targets net8.0. For the `provided` functions, the .NET version is whatever was bundled at build time. It can only be confirmed by inspecting the deployment package.

**Elastic Beanstalk:** not confirmed. The `s3user-staging` user sees no Elastic Beanstalk applications or environments in ap-southeast-2, and has no access to EC2 or ECS. Neither repo has an `.ebextensions` folder any more. Someone with production AWS access needs to check the environment's platform version (EB console → Environment → Platform) or run `dotnet --list-runtimes` on the host.

### Latest .NET 8 security releases

- **8.0.33 (25 Oct 2026)**:
  - CVE-2026-111497: Brotli decoder out-of-bounds write (DoS, info disclosure, privilege escalation).
  - CVE-2026-70197: `SocketAsyncEventArgs` memory corruption (re-release, because 8.0.32 didn't fully fix it).
  - CVE-2026-114148: wrong file ownership in Linux tarballs.
- **8.0.32 (13 Oct 2026)**: 42 CVEs.
  - ASP.NET Core: remote code execution (CVE-2026-96230), privilege escalation, security-feature bypass, DoS.
  - Runtime: several remote code execution issues.
  - SDK: remote code execution (CVE-2026-96237).
  - QUIC: remote code execution (CVE-2026-105016).
- **Affected:** every 8.0.x below 8.0.33. 10.0.x below 10.0.14 is affected the same way.

## Node and npm (core-web only, build-time)

Node only builds the frontend bundle (`Minnovare.Core.Web.csproj:105` runs `npm run build` with rollup). Nothing runs on Node in production, but the bundled packages do ship to users' browsers.

| What | We use | Status | Upgrade to |
|---|---|---|---|
| **core-web pipeline** (`bitbucket-pipelines.yml:20`) | **Node 16** (`setup_16.x`) | Unsupported since Sep 2023 | Node 24 LTS (24.22.1) |
| Dev machine | Node 24.13.1 | Affected by the 21 Oct release | 24.22.1 |
| **jspdf** | 2.5.1 | **Critical**: arbitrary JS execution via PDF injection, path traversal, DoS | 4.2.1 |
| dompurify (comes in through jspdf) | ≤ 3.4.16 | **Critical**: XSS | Updated by the jspdf upgrade or `npm audit fix` |
| fflate | 0.4.x | Moderate: infinite loop on bad ZIP64 | `npm audit fix` |
| chart.js 3.9.1, date-fns 2.29.3, tippy.js 6.3.7, jszip 3.10.1, file-saver 2.0.5 | — | No advisories. chart.js and date-fns are a major version behind | Optional |
| Build tools (rollup plugins, eslint 7.32, postcss 8.4.21, sass 1.60) | — | About 20 high findings, build-only | Bump when convenient |

**21 Oct 2026 Node release (22.x / 24.x / 26.x):**
- High: Brotli out-of-bounds write in `node:zlib` (CVE-2026-111497, same CVE as .NET), TLS hostname bypasses via unusual IPv4 spellings (CVE-2026-105483, CVE-2026-106069), `dns` NUL-byte truncation (CVE-2026-105482).
- Medium: keep-alive response smuggling, repeated `randomUUID` values in snapshots, DNS SANs matching IP endpoints.
- Low: Permission Model bypasses.

## NuGet packages with known vulnerabilities

Found with `dotnet list package --vulnerable --include-transitive`.

| Package                                                                 | Version                | Severity | Repo                                  |
| ----------------------------------------------------------------------- | ---------------------- | -------- | ------------------------------------- |
| System.Drawing.Common                                                   | 4.7.0                  | Critical | core-web                              |
| AutoMapper                                                              | 10.0.0                 | High     | api (most projects)                   |
| System.Text.Json                                                        | 6.0.0 (web also 8.0.4) | High     | both                                  |
| SQLitePCLRaw.lib.e_sqlite3                                              | 2.1.6                  | High     | api (WebApi, Tests, MigrationManager) |
| System.Formats.Asn1                                                     | 5.0.0                  | High     | core-web                              |
| System.Net.Http                                                         | 4.3.0                  | High     | both (test projects)                  |
| System.Text.RegularExpressions                                          | 4.3.0                  | High     | both (test projects)                  |
| Newtonsoft.Json                                                         | 9.0.1                  | High     | api (LambdaPurger.Tests)              |
| Microsoft.AspNetCore.Authentication.JwtBearer                           | 3.0.0                  | Moderate | api                                   |
| Swashbuckle.AspNetCore.SwaggerUI                                        | 6.2.3                  | Moderate | api                                   |
| System.Security.Cryptography.Xml                                        | 4.5.0                  | Moderate | api                                   |
| Microsoft.AspNetCore.Components                                         | 6.0.3                  | Moderate | core-web                              |
| System.IdentityModel.Tokens.Jwt / Microsoft.IdentityModel.JsonWebTokens | 6.10.0                 | Moderate | core-web                              |
| MessagePack                                                             | 2.1.152                | Moderate | core-web                              |
| AngleSharp                                                              | 1.1.2                  | Moderate | core-web                              |

Most of these come from old 2.2.0 and 6.0.x Microsoft package references left inside the net8.0 projects. Changing them to 8.0.x clears most of the list. Before moving AutoMapper to a newer major, check its license, because the terms changed.

Re-check with:
```
dotnet list package --vulnerable --include-transitive
npm audit
```

## NuGet — what we use vs latest (direct references)

Found with `dotnet list package --outdated` (and `--highest-patch` for the 8.0 line). "Stay on .NET 8" is the safe target now. "Latest" mostly needs .NET 10 or a new major version.

### Microsoft / framework packages

| Package                                                                                                        | We use                                     | Stay on .NET 8                | Latest  | Repo      | Note                                              |
| -------------------------------------------------------------------------------------------------------------- | ------------------------------------------ | ----------------------------- | ------- | --------- | ------------------------------------------------- |
| Microsoft.EntityFrameworkCore (+ .SqlServer, .Sqlite, .Design, .Tools, .Proxies)                               | 8.0.23                                     | **8.0.33**                    | 10.0.14 | api       | Patch bump only                                   |
| Microsoft.AspNetCore.Diagnostics.EntityFrameworkCore                                                           | 8.0.23                                     | **8.0.33**                    | 10.0.14 | api       |                                                   |
| Microsoft.EntityFrameworkCore.InMemory                                                                         | 8.0.23, 6.0.1, 6.0.36, **7.0.0-preview.2** | **8.0.33** everywhere         | 10.0.14 | api tests | Mixed versions, one is a 2022 preview             |
| Microsoft.EntityFrameworkCore.Sqlite                                                                           | 8.0.23, 6.0.14                             | **8.0.33**                    | 10.0.14 | api       | 6.0.14 is from a net6 side project                |
| Microsoft.AspNetCore.Identity.EntityFrameworkCore / .Identity.UI / .Mvc.NewtonsoftJson                         | 6.0.1                                      | latest 8.0.x                  | 10.0.14 | api       | 6.0 packages inside a net8 app                    |
| Microsoft.AspNetCore.TestHost                                                                                  | 6.0.8                                      | latest 8.0.x                  | 10.0.14 | api tests |                                                   |
| Microsoft.AspNetCore.Authentication.OpenIdConnect                                                              | 6.0.1                                      | latest 8.0.x                  | 10.0.14 | web       |                                                   |
| Microsoft.AspNetCore.Authorization                                                                             | 6.0.1                                      | latest 8.0.x, or remove       | 10.0.14 | both      | Already in the ASP.NET Core shared framework      |
| Microsoft.AspNetCore.Identity / .Http.Abstractions / .Cors                                                     | 2.2.0 / 2.2.0 / 2.3.9                      | remove                        | 2.3.13  | both      | Old 2.x packages, already in the shared framework |
| Microsoft.Extensions.* (Configuration, Hosting, Logging, FileProviders.Embedded, Identity.Stores, UserSecrets) | 6.0.0 – 6.0.1                              | latest 8.0.x                  | 10.0.14 | both      |                                                   |
| Microsoft.Extensions.Caching.Memory                                                                            | api 8.0.1, web 10.0.3                      | api latest 8.0.x, web 10.0.14 | 10.0.14 | both      |                                                   |
| System.Text.Json                                                                                               | api 10.0.2 (direct), 6.0.0 (transitive)    | 10.0.14                       | 10.0.14 | both      | The 6.0.0 transitive copy is the High advisory    |
| Microsoft.IdentityModel.Protocols.OpenIdConnect                                                                | 6.35.0                                     | 8.23.0                        | 8.23.0  | api       |                                                   |
| Microsoft.VisualStudio.Web.CodeGeneration.Design                                                               | 6.0.1                                      | latest 8.0.x                  | 10.0.2  | web       | Design-time only                                  |

### Third-party runtime packages

| Package | We use | Latest | Repo | Note |
|---|---|---|---|---|
| **IdentityServer4** (+ .AccessTokenValidation, .AspNetIdentity, .EntityFramework) | 4.1.2 / 3.0.1 | **Not on nuget.org any more** | api | Unsupported since end of 2022, so no security fixes. Replacement (Duende IdentityServer, Keycloak, OpenIddict) is a project-level decision |
| **IdentityModel** | 6.0.0 | **Not on nuget.org any more** | web | Same family as IdentityServer4 |
| Blazored.Typeahead | 4.7.0 | Not on nuget.org any more | web | Unmaintained |
| AutoMapper | 10.0.0 (transitive) | newer major | api | High advisory. Check license terms before upgrading |
| Swashbuckle.AspNetCore | 6.2.3 | 10.3.1 | api | SwaggerUI has a Moderate advisory |
| AWSSDK.* (S3, Lambda, DynamoDBv2, SecretsManager, StepFunctions, Extensions) | api 3.7.x | 3.7.5xx (same major) / 4.0.x | api | Web is already on 4.0.x |
| AWSSDK.* (S3, Lambda, DynamoDBv2, SQS, SecurityToken, Translate, Core) | web mostly 4.0.x, some 3.7.x | 4.0.1xx | web | Mixed 3.7 and 4.0 in one project |
| Amazon.Lambda.Core / RuntimeSupport / Serialization.SystemTextJson | 2.1.0 / 1.6–1.8 / 2.2–2.3 | 3.4.0 / 2.3.0 / 3.0.1 | api Lambdas | RuntimeSupport versions differ between Lambdas |
| NLog / NLog.Web.AspNetCore | api 4.7.13 / 4.14.0, web 5.1.1 / 4.14.0 | 6.2.2 | both | NLog 4.x is very old |
| NLog.Targets.Syslog | 6.0.3 | 7.0.0 | both | |
| Newtonsoft.Json | 13.0.1 | 13.0.4 | both | Patch bump only |
| CsvHelper | 27.2.1 | 33.1.0 | api | |
| TimeZoneConverter | 5.0.0, 6.0.1 | 8.0.0 | both | |
| System.Linq.Dynamic.Core | 1.7.1 | 1.7.4 | both | Patch bump |
| Polly | 7.2.3 | 8.8.1 | api | v8 has a new API |
| BlazorDateRangePicker | 4.1.0 | 6.2.0 | web | |
| Microsoft.AspNet.WebApi.Client | 5.2.7 | 5.2.9 / 6.0.0 | web | |
| McMaster.Extensions.CommandLineUtils, PasswordGenerator | 4.0.0, 2.1.0 | 5.1.0, 3.0.0 | api | Tools |

### Test-only packages

None of these ship, so they're low risk, but versions differ between projects.

| Package | We use | Latest |
|---|---|---|
| xunit / xunit.runner.visualstudio | 2.3.1 – 2.4.2 / 2.3.1 – 2.4.5 | 2.9.3 / 4.0.1 |
| Microsoft.NET.Test.Sdk | 15.5.0, 17.0.0, 17.1.0 | 18.11.0 |
| NUnit / NUnit3TestAdapter / NUnit.Analyzers | 3.13.3, 4.2.2 / 4.2.1, 4.6.0 / 3.3.0 | 5.0.0 / 6.3.1 / 4.15.0 |
| NSubstitute / Moq | 4.2.2 – 5.0.0 / 4.16.1, 4.20.72 | 6.2.0 / 4.21.0 |
| FluentAssertions / Shouldly | 6.10.0 / 4.2.1 | 8.11.0 (check license) / 4.3.0 |
| bunit / bunit.web | 1.31.3 | 2.13.3 / 1.40.0 |
| coverlet.collector / coverlet.msbuild | 3.1.0 – 6.0.2 | 10.1.0 |
| Amazon.Lambda.TestUtilities, JunitXml.TestLogger | 2.0.0, 4.0.254 | 4.3.0, 8.1.0 |

## Package references updated (security-patch-2026-10)

Made 2026-10-28 and 2026-10-29. Branch `security-patch-2026-10` in both repos, based on **`release/2.24`** (core-web-api `f57af2d`, core-web `74fe564f`). **Not committed yet.**

> **Where the changes are right now (2026-10-29):** Visual Studio stashed them when you switched branches. core-web-api: **`stash@{1}`** ("On security-patch-2026-10: Checking out MC-1819"). core-web: **`stash@{0}`** ("On security-patch-2026-10: Checking out MC-1816"). To get them back: check out `security-patch-2026-10`, then `git stash apply stash@{N}`. Stash numbers shift when new stashes are added, so check `git stash list` first.

The lists below come from `git diff release/2.24` of the stashed changes, not from memory.

### core-web-api: NuGet (20 updated, 1 removed)

| Package | Before | After | Project(s) |
|---|---|---|---|
| Microsoft.AspNetCore.Diagnostics.EntityFrameworkCore | 8.0.23 | **8.0.33** | WebApi |
| Microsoft.AspNetCore.Identity | 2.2.0 | **removed** (part of ASP.NET Core 8) | WebApi |
| Microsoft.AspNetCore.Identity.EntityFrameworkCore | 6.0.1 | **8.0.33** | Database, WebApi |
| Microsoft.AspNetCore.Identity.UI | 6.0.1 | **8.0.33** | WebApi |
| Microsoft.AspNetCore.Mvc.NewtonsoftJson | 6.0.1 | **8.0.33** | WebApi |
| Microsoft.AspNetCore.TestHost | 6.0.8 | **8.0.33** | WebApi.Tests |
| Microsoft.EntityFrameworkCore | 8.0.23 | **8.0.33** | CalculateHoleSettle |
| Microsoft.EntityFrameworkCore.Design | 8.0.23 | **8.0.33** | Database, WebApi |
| Microsoft.EntityFrameworkCore.InMemory | 7.0.0-preview.2.22153.1, 6.0.1, 6.0.36, 8.0.23 | **8.0.33** | CalculateHoleSettle.Tests, DailyEmailGenerator.Lambda.Tests, MwdDataProcessor.Tests, MwdDataPurger.Tests, ProductivityReportProcessor.Lambda.Tests, Services.Tests, WebApi.Tests |
| Microsoft.EntityFrameworkCore.Proxies | 8.0.23 | **8.0.33** | WebApi |
| Microsoft.EntityFrameworkCore.SqlServer | 8.0.23 | **8.0.33** | Database, WebApi |
| Microsoft.EntityFrameworkCore.Sqlite | 6.0.14, 8.0.23 | **8.0.33** | DailyEmailGenerator.Lambda.Tests, WebApi |
| Microsoft.EntityFrameworkCore.Tools | 8.0.23 | **8.0.33** | WebApi |
| Microsoft.Extensions.Configuration | 6.0.1 | **8.0.0** | KcUtils, SharedServices, WebApi |
| Microsoft.Extensions.Configuration.Binder | 6.0.0 | **8.0.2** | SharedServices |
| Microsoft.Extensions.Configuration.UserSecrets | 6.0.0 | **8.0.1** | WebApi |
| Microsoft.Extensions.Identity.Stores | 6.0.1 | **8.0.33** | Database |
| Microsoft.Extensions.Logging.Abstractions | 6.0.0 | **8.0.3** | SharedServices |
| Microsoft.Extensions.Logging.EventLog | 6.0.0 | **8.0.1** | WebApi |
| System.Text.Json | 10.0.2 | **10.0.14** | WebApi |

**Not changed on purpose:** IdentityServer4 (+ AccessTokenValidation, AspNetIdentity, EntityFramework), which is abandoned, so the fix is replacing it; Swashbuckle.AspNetCore 6.2.3 (Moderate; next round); everything in the Shared submodule (needs its own commit); the net6.0 side tools outside the solution.

**Code change needed by the bump:** `Minnovare.Core.SharedServices/EmailSenderService.cs:21` → `Get<EmailConfig>()!`. Binder 8.0 marks `Get<T>()` as nullable, which broke the CI build (warnings as errors). Runtime behaviour is unchanged.

### core-web: NuGet (5 updated, 1 removed)

| Package | Before | After | Removes |
|---|---|---|---|
| Microsoft.AspNetCore.Authentication.OpenIdConnect | 6.0.1 | **8.0.33** | System.IdentityModel.Tokens.Jwt 6.10.0 (Moderate) |
| Microsoft.AspNet.WebApi.Client | 5.2.7 | **6.0.0** | the old NETStandard.Library 1.6.1 chain (System.Net.Http / RegularExpressions 4.3.0, System.Formats.Asn1 5.0.0) |
| Microsoft.VisualStudio.Web.CodeGeneration.Design | 6.0.1 | **8.0.23** | System.Drawing.Common 4.7.0 (**Critical**), MessagePack, System.Text.Json 6.0.0 (design-time tool) |
| Microsoft.Extensions.Logging.EventLog | 6.0.0 | **8.0.1** | |
| Microsoft.Extensions.Caching.Memory | 10.0.3 | **10.0.14** | |
| Microsoft.AspNetCore.Cors | 2.3.9 | **removed** (part of ASP.NET Core 8) | |

### core-web: npm (`Minnovare.Core.Web/NodeJs`)

`package.json`: `"jspdf": "^2.3.1"` → **`"^4.2.1"`**, then `npm audit fix` (no `--force`). Shipped packages that changed in `package-lock.json`:

| Package | Before | After | Note |
|---|---|---|---|
| **jspdf** | 2.5.1 | **4.2.1** | Fixes the Critical findings |
| **dompurify** | 2.4.0 | **3.4.17** | Fixes the Critical XSS (comes in through jspdf) |
| **fflate** | 0.4.8 | **0.8.3** | Fixes the Moderate ZIP64 issue |
| canvg | 3.0.10 | 3.0.11 | jspdf dependency |
| @babel/runtime | 7.19.0 | 7.29.10 | |
| core-js | 3.25.5 | 3.51.0 | |
| regenerator-runtime | 0.13.9 | 0.13.11 | |
| stackblur-canvas | 2.5.0 | 2.7.0 | |
| @types/raf | 3.4.0 | 3.4.3 | |
| fast-png, iobuffer, pako (2.2.0), @types/pako, @types/trusted-types | — | new | New jspdf 4 dependencies |
| atob, btoa | 2.1.2 / 1.2.1 | removed | No longer needed by jspdf 4 |

Result: `npm audit --omit=dev` → **0 vulnerabilities**.

### Copied-in JavaScript (not NuGet/npm)

| File(s) | Before | After | Repo |
|---|---|---|---|
| `wwwroot/lib/jquery-validation/dist/*` | 1.17.0 | **1.22.1** | core-web **and** core-web-api |
| `wwwroot/js/moment-with-locales.min.js` | 2.24.0 | **2.31.0** | core-web |
| `wwwroot/lib/moment.js/*` | 2.27.0 | **2.31.0** | core-web (+ `libman.json`) |

Script tags changed:
- **core-web:**
  - `Pages/Shared/_ValidationScriptsPartial.cshtml`: local jquery-validation instead of `ajax.aspnetcdn.com/.../1.17.0`.
  - `Pages/_Host.cshtml`: local moment instead of cdnjs 2.29.1, and an `integrity` (SRI) hash on the Chart.js 2.9.4 CDN tag.
- **core-web-api:** `Views/Shared/_ValidationScriptsPartial.cshtml` and `Areas/Identity/Pages/_ValidationScriptsPartial.cshtml` now use the API's own `~/lib/jquery-validation` 1.22.1. Before, they used the CDN 1.17.0, or the Identity UI package's copy (1.19.5), which still has the XSS.

All files came from `npm pack`, with sha512 matching the npm registry.

### SDK, pipeline and tool versions

| File | Before | After | Repo |
|---|---|---|---|
| `global.json` | SDK `8.0.417` | **`8.0.427`** (`latestPatch` kept) | both |
| `bitbucket-pipelines.yml` | `dotnet/sdk:8.0` | same + `dotnet --info` step | core-web-api |
| `bitbucket-pipelines.yml` | `dotnet/sdk:8.0.417`, `setup_16.x` | **`dotnet/sdk:8.0`**, **`setup_24.x`**, + `dotnet --info` | core-web |

Not in the repos, done directly:
- **Dev machine:** SDK 8.0.427 / runtime 8.0.33, Node 24.22.1.
- **TeamCity agent "Minnovare Build":** SDK 8.0.417 → 8.0.427, Node 16.18.0 → 24.22.1. Reusable procedure: [[2026-10-28 NET and Node Security Upgrade Plan]] step 7.
- **Dev EC2 server:** Hosting Bundle 8.0.33 (was 8.0.23).

### Verification (on release/2.24)
- `dotnet build -c Release --no-incremental -p:TreatWarningsAsErrors=true`: **passes in both repos**.
- core-web tests **182/182**. API tests: run locally, not run by Claude (they use the local `UnitTest` DB).
- Still to test in a browser: PDF export (jsPDF 4), Keycloak login (OpenIdConnect 8.0.33), forms with client-side validation (jquery-validation 1.22.1 shows messages as text, not HTML), date pickers and time-axis charts (moment 2.31.0).

## Priority

| # | Item | Status (2026-10-29) |
|---|---|---|
| 1 | core-web pipeline: Node 16 → 24, and SDK image 8.0.417 → 8.0 | ✅ Changed on the branch (uncommitted) |
| 2 | jsPDF 2.5.1 → 4.2.1, then `npm audit fix`. Retest PDF export and charts | ✅ Changed; browser test pending |
| 3 | Lambda configs: net6.0 / `dotnet6` → net8.0 / `dotnet8`, then confirm the deployed runtimes in AWS | ❌ Open. The plan now targets `dotnet10` (AWS deprecates `dotnet8` on 2026-11-10) |
| 4 | ~~Elastic Beanstalk~~ EC2 servers and dev machines on 8.0.33 / SDK 8.0.427 | ⚠️ Dev machine, dev server and TeamCity agent done; **test, staging and PROD servers open** |
| 5 | NuGet package bumps | ✅ Done (see above); IdentityServer4-related findings need an exception |
| 6 | Plan the .NET 10 LTS migration (.NET 8 support ends 2026-11-10) | ❌ Open |

## Sources

- [.NET 8 releases.json](https://github.com/dotnet/core/blob/main/release-notes/8.0/releases.json)
- [.NET 8.0.33 release notes](https://github.com/dotnet/core/blob/main/release-notes/8.0/8.0.33/8.0.33.md)
- [.NET 8.0.32 release notes](https://github.com/dotnet/core/blob/main/release-notes/8.0/8.0.32/8.0.32.md)
- [.NET 10 releases.json](https://github.com/dotnet/core/blob/main/release-notes/10.0/releases.json)
- [Node.js October 2026 security releases](https://nodejs.org/en/blog/vulnerability/october-2026-security-releases)
