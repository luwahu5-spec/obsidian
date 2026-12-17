---
date: 2026-12-08
updated: 2026-12-08
source: Claude Code
project: both
tags: [domain-knowledge, localization, resx, culture, i18n, core-web, core-web-api]
---

# Localization — what the feature actually does

> **Takeaway:** Localization is standard ASP.NET Core `.resx` localization, and the work happens in **core-web**. The user picks a language → core-web writes the `.AspNetCore.Culture` cookie → on each request the culture middleware sets `CurrentUICulture` → `IStringLocalizer<T>` and enum `[Display(...)]` attributes load text from the `.resx` file for that culture. **core-web-api barely localizes:** only its own leftover MVC/Identity pages (en/es/fr). Its JSON responses carry raw values (enum numbers/names), and core-web does not send a culture to it. The non-obvious part: both `Startup.Configure` methods build a **new** `RequestLocalizationOptions` for the middleware, so the cookie-plus-query-string provider list set up in `ConfigureServices` is **ignored by the middleware**. The middleware runs with the default providers, which also read the browser's `Accept-Language` header.

## The business/physical reality being modelled
- CORE is used at mine sites in several countries (AU, US, Canada, Latin America, Brazil), so the UI text, enum names and wording differ by locale (e.g. en-AU vs en-US spelling, fr-CA, pt for Brazil).
- Which languages an environment offers is an **ops decision per environment**, stored in AWS DynamoDB rather than in code (core-web only).
- Numbers and units are a separate thing. Metric/imperial comes from the **site's `MeasureSystem`**, not from the language. Changing the language does not change the units.

## The configuration chain

### core-web (where the user-facing localization lives)
1. **Supported languages come from DynamoDB**: `ConfigureLanguageServices` (`core-web/Minnovare.Core.Web/Startup.cs:318`, called at `:147`) reads item `EnvironmentLanguageSettings` → map `EnviromnetLanguageMapping` (the misspelling is the real key) → the list for the current `ASPNETCORE_ENVIRONMENT` (`Startup.cs:325-338`). Default culture is `en-AU` (`:339`).
2. **Fallback**: if that item, map or environment entry is missing, or DynamoDB errors, it logs an error and registers **only `en-AU`** (`Startup.cs:351-389`).
3. **Middleware**: `Startup.cs:425-430` builds a new `RequestLocalizationOptions` from `_languageStrings` and calls `UseRequestLocalization`.
4. **Resource lookup**: `AddLocalization(ResourcesPath = "Resources")` (`Startup.cs:82`). `IStringLocalizer<Foo>` looks for `Resources/<folder path of Foo>/Foo.<culture>.resx`.
5. **The "7 resx files" rule**: each component has `en`, `en-AU`, `en-US`, `es`, `fr`, `fr-CA`, `pt` (e.g. `Resources/Pages/Shared/_Layout.*.resx`). Some also have a neutral `Foo.resx` (e.g. `Resources/Filters/ApiPageFilter.resx`, 8 files). About 1,200 resx files and 136 files that use `IStringLocalizer<...>`.

### core-web-api
- `Startup.cs:126-144`: `Configure<RequestLocalizationOptions>` with `en-AU, en-US, es, fr`, default `en-AU`, providers Cookie + QueryString.
- `Startup.cs:146`: `AddLocalization(ResourcesPath = "Resources")`.
- `Startup.cs:171-178`: `AddControllersWithViews(...).AddViewLocalization(Suffix).AddDataAnnotationsLocalization()`.
- `Startup.cs:483-488`: hard-coded `en-AU, en-US, es, fr` → new options → `UseRequestLocalization`.
- Its resx files cover only its own server-rendered pages: `Minnovare.Core.WebApi/Resources/Views/...` and `Resources/Areas/Identity/Pages/Account/...`, in **en/es/fr only** (3 files each). These are the old IdentityServer login/forgot-password/reset pages and the Home/Layout views, read through `@inject IViewLocalizer` (e.g. `Views/Shared/_Layout.cshtml:1`).

### Shared submodule (compiled into both apps)
- Enum labels: `[Display(Description = "RigType_Boom", ResourceType = typeof(Resources.Models.Enums.Enum))]` (e.g. `Minnovare.Core.Shared/Models/Rig.cs:20-28`, `Definitions/Enums.cs:8`). 149 such attributes.
- The strings are in `Resources/Models/Enums/Enum.resx` plus `Enum.en-AU / en-US / es / fr-CA / pt.resx`, with a generated `Enum.Designer.cs` (a strongly typed `ResourceManager` class).
- Per-model resx (`Resources/Models/Rig.*.resx`, `Hole.*.resx`, …) exist in **en/es/fr only**.

### Translation pipeline (core-web CI fills in missing translations)
- **Where:** `core-web/bitbucket-pipelines.yml`, `pipelines: default` = **every push to every branch** (there are no branch filters). The step's first job is `cd Minnvare.Core.LocalizationTool/ && dotnet run`. It then runs `git add ../Minnovare.Core.Web/Resources/Pages/\*.resx`, then `git diff-index --quiet HEAD || git commit -m "[skip ci] Adding new/updated translations"`, then `git push`. After that it builds, tests, publishes and uploads to S3 `core-release-package/web`.
- **`[skip ci]`** stops the bot's own push from starting the pipeline again. The bot commits **only when the tool changed something**. "No bot commit" therefore does **not** mean "pipeline did not run".
- **What the tool does** (`Minnvare.Core.LocalizationTool/LocalizationTool.cs`):
  1. Finds `*.razor.??` across the solution and `*.cshtml.??` under Pages (`:43-44`).
  2. Pulls the literal keys out with the regex `[Ll]ocalizer\["(.*?)"\]` (`:76`). Interpolated or variable keys (`Localizer[$"..."]`, `Localizer[x]`) are not seen.
  3. For each language in `appsettings.json` → `Languages` = `en-US, en-AU, fr-CA, es, pt`: opens `Resources/<same path>.<lang>.resx` and adds **only the keys that file is missing** (`:120`). Existing values are never overwritten, and unused keys are never removed.
  4. The value comes from `ReservedTranslation.json[lang][key]` if present (hand-made glossary, e.g. es "Driller" → "Operador"), otherwise from **AWS Translate** en→lang (`:201-230`).
  5. A missing resx file is created from `ResourceFileTemplate.xml` (`:140-171`).
  6. If anything was added, it uploads a delta CSV and a full CSV report to S3 `translation-resource-versioning/CORE-Translations/` (`:179-183`, `:242-319`).
- **Not maintained by the tool:** `en.resx` and `fr.resx` (not in `Languages`), Shared `Enum`/model resx, API resx, DynamoDB `EnvironmentLanguageSettings`, the Keycloak theme.
- **Tool errors do not fail the build.** `Main` logs `Fatal` and returns exit code 0 (`Program.cs:16-72`), and per-file errors are logged and skipped (`LocalizationTool.cs:135-138`).

## Where it takes effect
1. **Picking a language**: `Pages/Shared/SelectLanguagePartial.razor` shows a dropdown built from `IOptions<RequestLocalizationOptions>.SupportedUICultures` (`:39`, `:69`). It is shown only to **Administrators or signed-out visitors** on the sign-in page (`:62-63`). It posts `culture` to `Index` → `Pages/Index.cshtml.cs:28-40` writes the `.AspNetCore.Culture` cookie (1-year expiry, `IsEssential`) and redirects back.
2. **Every request**: the culture middleware reads the cookie and sets `CultureInfo.CurrentCulture/CurrentUICulture` for that request (and therefore for the Blazor Server circuit that starts from it).
3. **Text lookup**: `Localizer["Key"]` in `.razor` files (e.g. `Pages/Blazor/ArchivedDrives.razor:5`). Enum dropdowns call `GetDisplayDescription()` (`Shared/Extensions/GeneralExtensions.cs:12-17`) → `DisplayAttribute.GetDescription()` → `Enum.ResourceManager` with `CurrentUICulture` (e.g. `Pages/Blazor/Rigs/RigEdit.razor:56`).
4. **Fallback order inside .NET**: `fr-CA` → `fr` → neutral `.resx` → the key name itself. A missing key shows the **raw key** (e.g. `RigType_Boom`) in the UI, not an error.

## How it feeds the numbers/UI
- Only labels, text and enum names change. Data from the API is not translated. The API returns enum values and model data, and core-web turns them into text in its own process, under the user's culture.
- Date and number formatting also follow `CurrentCulture` wherever code calls `ToString()` without a culture. Site time zones are a separate concern (see the date rules in CLAUDE.md).

## Design subtleties & edge cases
- **`Configure<RequestLocalizationOptions>` vs `UseRequestLocalization(new options)`**: in both repos, `UseRequestLocalization(RequestLocalizationOptions)` uses the object passed to it. The `IOptions` version set in `ConfigureServices` is used only by code that injects it (the language picker). So:
  - the middleware runs with the **default providers**: QueryString (`?culture=`/`?ui-culture=`) → Cookie → **Accept-Language header**. The custom "Cookie + QueryString only" list is not used. A first-time visitor with no cookie and a French browser gets French if `fr` is supported.
  - the supported-culture list exists twice (API `Startup.cs:129-135` and `:483`). Changing one does nothing unless the other changes too.
- **Fallback environment in core-web**: when DynamoDB has no entry, `_languageStrings` stays empty. The **middleware** gets an empty supported list (every culture is rejected, so it always uses `en-AU`), while the **picker** shows `en-AU` only.
- **Culture sets do not match**:
  - core-web: 7 (`en, en-AU, en-US, es, fr, fr-CA, pt`)
  - Shared `Enum`: neutral + `en-AU, en-US, es, fr-CA, pt` (no plain `fr`, but `fr` falls back to neutral)
  - Shared per-model and API views: `en, es, fr` only
  - Keycloak login theme: `en-AU, en-US, fr-CA, pt-BR, es`

  So a `pt` user sees Portuguese enum labels but neutral/English per-model labels. Login is themed by Keycloak, not by these resx files (see the Keycloak note).
- **Adding or renaming a label** = the component plus **all 7 core-web resx files** (global rule 7). For an enum label = `Enum.resx` + its 5 culture files in the **Shared submodule**, which then needs a submodule bump in both repos.
- **Hand-written keys vs the bot**: if a commit already adds the key to all 5 tool languages (e.g. `458a95a3` RigEdit, 2026-12-02, which added all 7), the tool has nothing to add → no bot commit. If a commit misses keys (e.g. `fd2d5866` EditUser added 1 key but the razor used 4), the bot fills only the gap (`79300b97`, 2026-10-29, 3 keys × 5 files). No duplicates. But it never fills `en`/`fr`, so the gap stays in those two files (fallback shows the key text).
- **Adding a new language: checklist / trap**:
  1. Add the code to the tool's `appsettings.json` `Languages`. It must be valid both as an AWS Translate target and as a .NET culture name, because it becomes the resx suffix.
  2. **Also add a key for it in `ReservedTranslation.json` (at least `{}`).** Otherwise `Definitions.ReservedWords[language]` throws `KeyNotFoundException` (`LocalizationTool.cs:203`). The file has already been rewritten without `</root>` (`:95`, `:108-112`), or created from the template without it (`:151-155`), so it is left as **invalid XML** → the build after the tool fails.
  3. The first run creates a resx for every localized component (≈150+ files) using machine translation. Review them, and put domain terms (Driller, Rig, Ring, Dip…) into `ReservedTranslation.json` **before** that run, because the tool never overwrites a value once it is written.
  4. Separately: the Shared `Enum.<lang>.resx` (submodule), the DynamoDB `EnvironmentLanguageSettings` list per environment (or the picker won't offer it), and the Keycloak theme `messages_<lang>`.
- **Blazor Server circuit**: the culture is fixed when the circuit starts. Changing language therefore goes through a full POST + redirect (a page reload), not in-place re-rendering.

## Questions asked
- 2026-12-08 — "Could you explain how the localization works?" → cookie-based culture in core-web, languages per environment from DynamoDB, resx per component (7 cultures), enums through Shared `Enum.resx`; the API localizes only its own legacy pages. See all sections.
- 2026-12-08 — "Where is the Bitbucket translation pipeline, doesn't it duplicate keys I already added, and why didn't it trigger for my RigEdit commit?" → `bitbucket-pipelines.yml` default step runs LocalizationTool on every push; it adds only missing keys (no duplicates); RigEdit already had all languages so there was nothing to commit. See "Translation pipeline" and "Hand-written keys vs the bot"; new-language checklist added.

## Related
- [[2026-10-13 Keycloak Invalid Language Tag in Localization]] — the login-page (Keycloak theme) side of languages; a different mechanism
- [[Knowledge Priorities and Correlations]]
