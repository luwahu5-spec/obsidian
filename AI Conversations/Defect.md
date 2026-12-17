---
date: 2026-10-21
updated: 2026-11-05
source: Claude Cowork
project: core-web, core-web-api
tags: [defect-register, known-issues, deferred]
---

# Defect（已知缺陷登记）

> 记录在开发中发现、但**本次 sprint 不处理**的缺陷。每条写清楚：问题在哪里、为什么暂不处理、修复方案放在哪里，以便以后排期时可以直接拿起来做。
> 新增条目时复制下面"条目模板"。状态取值：`待排期` / `进行中` / `已修复` / `不修复`。

## 一览

| 编号 | 标题 | 项目 | 严重程度 | 状态 | 发现日期 | 修复代码 |
|---|---|---|---|---|---|---|
| D-001 | BTokenRefresh 开放重定向（Open Redirect） | core-web | 中 | 待排期 | 2026-10-20 | 本地 git stash `D-001 BTokenRefresh open redirect` |
| D-002 | SSO user who cancels on Microsoft lands on a Keycloak sign-in form | Keycloak realm + `Hexagon-New` theme | Medium (confusing, not a security hole) | **Must fix before delivery** | 2026-10-21 | Theme snippet below (removed from the theme for now) |
| D-003 | Language changed on the Keycloak page is not carried back to CORE | `Hexagon-New` theme + core-web | Low (known limitation) | Deferred | 2026-10-22 | Not written; design below |
| D-004 | Site users created from the Site page get their `site_id` claim in Keycloak only, not in Core `AspNetUserClaims` | core-web-api (`UsersController.CreateSiteUserAsync`) | Low to medium (Core/Keycloak data inconsistency; User Details shows wrong claims; no known access loss) | Deferred (fix + backfill later) | 2026-11-04 | Not written; design below |
| D-005 | Shift Report Details is blank for a generated shift that was never synced | core-web (+ core-web-api) | Low (direct link only) | Deferred | 2026-11-05 | Not written; design below |

---

## D-001 BTokenRefresh 开放重定向（Open Redirect）

| 项 | 内容 |
|---|---|
| 项目 / 文件 | core-web：`Minnovare.Core.Web/Pages/BTokenRefresh.cshtml.cs` |
| 类型 | 安全：开放重定向（CWE-601） |
| 严重程度 | 中（可被用于钓鱼；不会泄露令牌或 Cookie） |
| 何时引入 | **2020-07-06**，提交 `9b3d49d7`（"Temp Hack to refresh token for Sensor Logs Blazor page"）。已存在六年多。 |
| 是否本次 SSO/新登录流程引入 | **否**。新登录流程没有引入它，也没有让它更严重。 |
| 发现经过 | 2026-10-20 检查新登录流程的安全风险时顺带发现（见 [[2026-10-20 Sign-in Flow Risk Review]] 第 2 项）。 |
| 暂不处理的原因 | 属于历史遗留问题，不在本次 sprint（SSO 登录）范围内。 |
| 修复代码 | 已写好并暂存（见下文"修复代码存放位置"），需要时恢复即可。 |

### 1. BTokenRefresh 是做什么的

CORE Web 的大部分页面是 **Blazor Server** 组件。

- **令牌是"一次性拿到"的：** 页面打开时，浏览器和服务器之间建立一条 SignalR 长连接（circuit）。组件调用 CORE API 用的访问令牌（access token），是在建立连接时从登录 Cookie 里取出放进内存的，之后整条连接一直用这一份。
- **令牌会过期，但组件自己刷新不了：** 访问令牌有效期很短（约 5 分钟），登录 Cookie 是 60 分钟滑动过期。刷新令牌要用 Cookie 里的 refresh token，并把新令牌写回 Cookie，而读写 Cookie 只能在真正的 HTTP 请求里做，SignalR 连接里做不到。
- **BTokenRefresh 就是"刷新令牌的出口"：** API 返回 401（令牌过期）时，`Utils.RunOrRefresh` 等代码让浏览器跳转到
  ```
  /BTokenRefresh?returnUrl=<当前页面地址>
  ```
  这是普通的 Razor Page（一次真正的 HTTP 请求）。它检查令牌，过期就用 refresh token 换新令牌、写回 Cookie，然后把用户送回 `returnUrl`。页面重新加载、用新令牌建立新连接。用户只看到页面闪一下又回到原处，不需要重新登录。

一共 10 处代码会跳到这里：`Shared/Utils.cs`（4 处）、`Shared/UserTimeService.cs`、`Pages/Blazor/Rigs/ComplianceStateView.razor.cs`（2 处）、`Pages/Blazor/Rigs/ShiftList.razor.cs`（2 处）、`Pages/Blazor/Sites/AddUser.razor.cs`。

### 2. 问题是什么

最后一步"把用户送回 `returnUrl`"**完全不检查这个地址指向哪里**：

```csharp
private void DoRedirect(string returnUrl)
{
    if (string.IsNullOrEmpty(returnUrl))
        Response.Redirect("./Index", false);
    else
        Response.Redirect(returnUrl, false);   // 不管 returnUrl 是什么，都直接跳过去
}
```

`returnUrl` 来自网址参数，任何人都可以随意填写。

### 3. 会被怎样利用

1. 攻击者给 CORE 用户发邮件，放一个链接：
   `https://core.dev.minnovare.com/BTokenRefresh?returnUrl=https://evil.example/core-login`
2. 链接开头是**真实的 CORE 域名**，邮件过滤器和用户肉眼都容易放行。
3. 用户点击：
   - 已登录 → 立刻被送到攻击者的网站；
   - 未登录 → 先被送到 `/Signin` 登录，登录完成后回到这个链接，仍然被送走。
4. 攻击者网站伪装成 CORE 的"会话已过期，请重新登录"页面，骗取 CORE 密码或 SSO 用户的微软账号密码。

`//evil.example`、`/\evil.example` 这些写法同样有效。

**危害范围：** 令牌和 Cookie 本身不会泄露，攻击者不能直接接管会话。危害是把 CORE 的真实域名变成钓鱼工具。

**和新登录流程的关系：** 旧流程中未登录用户会被直接送去 Keycloak 登录，登录后同样回到这个链接、同样被送走；新流程只是多经过一次 `/Signin`，结果一样。所以既不是新引入的，也没有变得更严重。

### 4. 同一页面上的两个小问题（一并修复）

- **返回地址里的参数会丢：** 调用方直接拼接 `"/BTokenRefresh?returnUrl=" + navManager.Uri`，没有编码。当前页面地址如果是 `.../PlanData?tab=summary&page=2`，其中的 `&page=2` 会被当成 BTokenRefresh 自己的参数，刷新后回到页面时就丢了。
- **未登录分支没有效果：** 代码执行了 `RedirectToPage("./account/accessdenied")` 但没有返回结果，等于什么都没做，页面会一片空白。实际上全局身份验证过滤器会先把未登录用户送去 `/Signin`，这段平时走不到，属于死代码。

### 5. 修复方案（已写好，暂存）

**(1) 新增 `BTokenRefreshModel.SafeReturnUrl(returnUrl, Request)`：跳转前先检查目标地址。**

| `returnUrl` 类型 | 处理 | 例子 |
|---|---|---|
| 本站相对路径 | 保留 | `/Sites/12/PlanData` |
| 完整地址，主机（含端口）就是当前 CORE 网站 | 只取路径部分 | `https://core.dev.minnovare.com/Sites/12` → `/Sites/12` |
| 其他一切 | 送回首页 `/` | 外站、`//evil`、`/\evil`、`javascript:`、仿冒域名 `core.dev.minnovare.com.evil.example`、带用户名密码的地址 |

- **为什么不能只用 ASP.NET 自带的 `Url.IsLocalUrl`：** 正常调用方传的就是完整地址（`NavigationManager.Uri` 是 `https://core.dev.minnovare.com/...`）。只允许相对路径的话，所有正常的令牌刷新都会被送回首页，用户每次令牌过期都会丢掉当前页面。
- **为什么不比较 http/https：** 服务器前面如果有负责 TLS 的代理，应用看到的可能是 http，浏览器里是 https。比较协议会误判，所以只比较主机名。

**(2) 新增 `BTokenRefreshModel.UrlFor(当前地址)`：** 先用 `Uri.EscapeDataString` 编码当前地址，再拼成刷新链接。上面 10 处调用方都改用它，返回原页面时参数不会丢。

**(3) 未登录分支改为明确跳转到 `/Signin`。**

**不变的行为：** 令牌未过期 → 直接回原页面；过期 → 刷新后回原页面；刷新失败 → 登出并回首页。

**单元测试：** `Minnovare.Core.Web.Test/SignIn/BTokenRefreshReturnUrlTests.cs`，覆盖合法地址保留、端口检查、15 种恶意写法、空地址、编码、完整往返。

### 6. 修复代码存放位置与恢复方法

修复代码放在 core-web 本地的 git stash 里（只在 Li 的电脑上，没有推送到远端），名称 `D-001 BTokenRefresh open redirect`，包含 6 个文件：

- `Minnovare.Core.Web/Pages/BTokenRefresh.cshtml.cs`
- `Minnovare.Core.Web/Shared/Utils.cs`
- `Minnovare.Core.Web/Shared/UserTimeService.cs`
- `Minnovare.Core.Web/Pages/Blazor/Rigs/ComplianceStateView.razor.cs`
- `Minnovare.Core.Web/Pages/Blazor/Rigs/ShiftList.razor.cs`
- `Minnovare.Core.Web.Test/SignIn/BTokenRefreshReturnUrlTests.cs`

**不在 stash 里（恢复时手动改一行）：** `Minnovare.Core.Web/Pages/Blazor/Sites/AddUser.razor.cs` 第 251 行左右。这个文件还有 Add User 通知的改动（属于本次 sprint），所以没有整体放进 stash。恢复修复时把

```csharp
NavigationManager.NavigateTo("/BTokenRefresh?returnUrl=" + NavigationManager.Uri, true);
```

改成

```csharp
NavigationManager.NavigateTo(Minnovare.Core.Web.Pages.BTokenRefreshModel.UrlFor(NavigationManager.Uri), true);
```

**恢复步骤（在 core-web 目录，PowerShell）：**

```
git stash list                      # 找到 "D-001 BTokenRefresh open redirect"，记下编号，如 stash@{0}
git stash apply stash@{0}           # 恢复修复代码（apply 会保留 stash，确认无误后再 git stash drop）
```

然后改上面 AddUser 那一行，编译，运行 `dotnet test --filter "FullyQualifiedName~BTokenRefreshReturnUrlTests"`。

**手动验证（登录状态下）：**
- `https://localhost:5005/BTokenRefresh?returnUrl=https://example.com` → 应停在 CORE 首页，而不是 example.com；
- `https://localhost:5005/BTokenRefresh?returnUrl=https%3A%2F%2Flocalhost%3A5005%2FSites%2FList` → 应进入 Sites 页面。

> ⚠️ stash 只保存在本地。如果换电脑、重新 clone 或清理 stash，修复代码会丢失。长期保留的话，建议把它推到一个单独的分支，例如 `git stash branch defect/D-001-btokenrefresh stash@{0}`，然后 push。

---

## D-002 SSO user who cancels on Microsoft lands on a Keycloak sign-in form

| Item | Detail |
|---|---|
| Where | Keycloak realm browser flow (every realm) and `keycloak-theme/Hexagon-New/login/login-username.ftl` |
| Type | UX / sign-in flow |
| Severity | Medium. Confusing for SSO users (they have no password), but nothing is exposed. |
| Introduced by this sprint | Yes, it is part of the new SSO sign-in flow. |
| Found | 2026-10-21, testing SSO on `corelocal` with an external (guest) user while Entra showed "Approval required". |
| Status | **Deferred, must be done before SSO is delivered.** |
| Standard docs | Recipe: [[2026-07-14 Authentication Authorization and SSO IdP Brokering Feature Explained]] Step 3c (and the admin-consent note in Step 1). Ticket: [[2026-08-27 SSO Enterprise Auth Ticket Breakdown]] 4.7 (4.1 for consent). |

### What happens

1. An SSO user types their email on CORE `/Signin` and is sent to Microsoft through `kc_idp_hint`.
2. On the Microsoft page they click **Cancel**, or send a consent request and click **Back to app** while it is pending.
3. Microsoft returns `access_denied` to Keycloak. Keycloak treats that as "the user backed out of the identity provider" and falls back to its own login forms. This is fixed Keycloak behaviour, with no setting to change it.
4. With the original flow (Username Password Form), they saw "Enter password" with the email filled in. They can't get past it, because SSO users have no password.

The Entra "Approval required" screen itself goes away once a tenant admin grants consent. **Every customer's admin must grant consent in their own tenant**, so add that to the per-customer provider checklist. Cancel / Back on the Microsoft page can still happen at any time, so this needs fixing regardless.

### Fix, part 1: Keycloak browser flow (in progress on `corelocal`)

Keycloak must identify the user from the email **before** asking for a password, so the email and password have to be separate steps. Flow `Browser (identity-first)`, bound as the realm's **Browser flow** (check "Used by"):

| Step | Requirement |
|---|---|
| Cookie | Alternative |
| Identity Provider Redirector | Alternative |
| forms (sub-flow) | Alternative |
| ↳ Username Form (not Username Password Form) | Required |
| ↳ SSO accounts use their organisation (sub-flow) | Conditional |
| ↳↳ Condition - user attribute: `auth_method` = `sso`, Negate **Off** | Required |
| ↳↳ Deny access (error message: "Your account signs in through your organisation. Return to CORE to sign in again.") | Required |
| ↳ Password Form | Required |

Result on `corelocal` (2026-10-21): after Cancel, Keycloak shows the email page (`login-username.ftl`) with the email filled in. Clicking **Sign in** then shows the Deny access message. Correct, but the user has to click once more on a page that makes no sense to them.

### Fix, part 2: theme (written, then removed from the theme for now)

`login-username.ftl` should continue by itself when CORE has already passed the email (`login_hint`) and the page has no message. Paste this directly after the closing `</form>` inside the `<#if realm.password>` block:

```ftl
<#-- CORE's /Signin has already collected the email and passed it as login_hint,
     so this page is only a pass-through: continue straight away. That also covers
     an SSO user who cancelled on their organisation's sign-in page. Only when there
     is no message: an error (e.g. unknown email) is shown instead, so it can't loop. -->
<#if (login.username!'')?has_content && !(message?has_content)>
    <script>
        (function () {
            var form = document.getElementById('kc-form-login');
            if (form) {
                form.style.visibility = 'hidden';
                form.submit();
            }
        })();
    </script>
</#if>
```

Behaviour with both parts in place:
- **SSO user cancels on Microsoft:** goes straight to the "Your account signs in through your organisation" page.
- **Local user from `/Signin`:** the email page passes straight through to the password page, so there is no extra click.
- **Unknown email or other error:** the message is shown and the page doesn't submit.
- **Keycloak opened directly** (no `login_hint`): the normal email page appears.

### Also needed before delivery

- [ ] Apply part 1 and part 2 in every realm (`corelocal`, `coredev`, `coretest`, `corestaging`, `core`).
- [ ] `login-password.ftl` (used by Password Form) needs what was built in `login.ftl`:
  - "Enter password" heading;
  - "Incorrect password" line above the translated "Forgot your password?" link;
  - 14px fonts.

  The current file is Keycloak's stock page.
- [ ] Set the `web` client's **Home URL** to CORE's `/Signin` (e.g. `https://core.dev.minnovare.com/Signin`), so the error page shows "Back to application". Without it the user is stuck on the error page.
- [ ] Optional: style the error page message (`error.ftl`) to match the card. It is currently small grey text.
- [ ] Move the Deny access message into the theme (`messages_*.properties`, all five languages) if the realm's Deny access config can reference a message key. Right now it is a plain English string set in the realm.
- [ ] Test on each realm:
  - SSO user cancels on Microsoft → error page;
  - local user → password page with no extra click;
  - unknown email → error, no loop;
  - Keycloak opened directly → email page.

---

## D-003 Language changed on the Keycloak page is not carried back to CORE

| Item | Detail |
|---|---|
| Where | `keycloak-theme/Hexagon-New/login/template.ftl` (language dropdown) and core-web OIDC handling (`SignInAccountCheck.OnTokenValidated` or a new handler next to it) |
| Type | Enhancement / known limitation of the sign-in language handover |
| Severity | Low. Only local users are affected, and only when they change language on the Keycloak page itself. |
| Introduced by this sprint | Follows from commit `4980d7ac` (2026-10-21), which passes the `/Signin` language to Keycloak as `ui_locales`. That direction works. The way back was never built. |
| Found | 2026-10-22: picked French on `/Signin` → Keycloak French → switched to English on Keycloak → CORE still French. |
| Status | **Deferred** (keep it simple at this stage). No code written. |

### What happens

1. The `/Signin` language picker writes CORE's culture cookie (`.AspNetCore.Culture`), e.g. French.
2. `SignInRedirectHints` sends it to Keycloak as `ui_locales=fr-CA`, so the Keycloak page is French.
3. The user switches to English on the Keycloak page. Keycloak keeps that only on its side: its own `KEYCLOAK_LOCALE` cookie on `cloak.minnovare.com` / `auth.minnovare.com`, and the user's `locale` attribute.
4. Keycloak redirects back to CORE with only a sign-in code. CORE never hears about the change and keeps reading its own cookie (French).

SSO users are not affected: with `kc_idp_hint` they go straight to Microsoft and never see the Keycloak language picker.

### Options considered

- **A. Use the token's `locale` claim (rejected).** Keycloak saves an explicit Keycloak-page choice on the user (`locale` attribute) and can put it in the token. The saved value is permanent, though. After a user switches to English on Keycloak once, every later sign-in comes back English, even when they picked French on `/Signin` and never touched the Keycloak page. That would break the `/Signin` → Keycloak → CORE handover from `4980d7ac`.
- **B. Short-lived shared cookie (recommended, if this is picked up).** It reacts only to a language picked on the Keycloak page during the current sign-in.

### Design for option B

- **Theme (`template.ftl`):** in the `kc-locale-select` `onchange`, before navigating to the switch URL, write
  `core_kc_locale=<tag>; Domain=.minnovare.com; Path=/; Max-Age=600; Secure; SameSite=Lax`.
  Only the five known tags (`en-AU`, `en-US`, `fr-CA`, `pt-BR`, `es`) are written, read from the option's `kc_locale=` value. Derive the parent domain from `location.hostname` rather than hard-coding it.
- **core-web (returning from Keycloak, e.g. in `OnTokenValidated` after the account check passes):**
  1. If `core_kc_locale` is present, check it against CORE's supported cultures. `pt-BR` may need to fall back to `pt`, depending on what CORE lists.
  2. Write CORE's culture cookie with `CookieRequestCultureProvider.MakeCookieValue(new RequestCulture(tag))`.
  3. Delete `core_kc_locale` (same Domain/Path).
  4. If the cookie is absent or not a supported tag, change nothing: the `/Signin` choice stands.
- **Unit tests:**
  - cookie present → culture cookie rewritten and shared cookie deleted;
  - absent → unchanged;
  - unknown tag → ignored;
  - mismatched-account path → no culture change.

### Why it works and its limits

- The sign-in callback from Keycloak to CORE (form POST) is a request within the same site, because both are under `minnovare.com`. A `SameSite=Lax` cookie on `.minnovare.com` therefore reaches CORE.
- **It cannot work for `corelocal`** (`localhost:5005` vs `cloak.minnovare.com`, which share no parent domain). Test on `coredev`.
- It depends on Keycloak and CORE staying under the same parent domain. Production: `auth.minnovare.com` and `production.core.minnovare.com` (from the API config). Confirm the real production CORE host when picking this up.

### Results with option B

- French on `/Signin`, nothing changed on Keycloak → CORE French (as today).
- French on `/Signin`, switched to English on Keycloak → CORE English.
- SSO users → unchanged.

---

## D-004 Site users created from the Site page get their site claim in Keycloak only, not in Core

| Item | Detail |
|---|---|
| Where | core-web-api `Minnovare.Core.WebApi/Controllers/UsersController.cs`: `CreateSiteUserAsync` (about line 775), `CreateCOREUser` (about line 656) |
| Type | Data inconsistency between Core DB and Keycloak |
| Severity | Low to medium. The page shows the wrong data; no known access loss, because APIs authorize from the token (`MinClaimTypes.SiteId` on `User`, e.g. `SiteAuthorizationHandler`). |
| Found | 2026-11-04 on branch MC-1880 (HEAD `0090125`), while checking where the User Details page gets its data. |
| Reproduced | **Not yet.** Found by reading the code. |
| Introduced by | Not determined. Check the history of `CreateSiteUserAsync` for an earlier Core claim write; may date from the Keycloak migration. |
| Status | **Deferred.** No code written. |

### What happens

`POST /users/CreateSiteUser?siteId=` builds the `site_id` claim (`userSiteClaim`, line 813) and passes it only to `_kcClient.MigrateUser(...)` (line 817). `CreateCOREUser` calls only `_userManager.CreateAsync`; nothing writes the claim to `AspNetUserClaims`. The Add Claim endpoint (`POST /users/{id}/AddClaim`) writes to both stores, so the two paths disagree.

Pages read different stores:
- Site user list (`GetUsersForSite`) builds claims from Keycloak attributes (`site_id`, `drill_plan_site_id`): the site shows.
- User Details (`GET /users/{id}`) reads `_userManager.GetClaimsAsync`, the Core table (Administrators see the Claims section): empty, or missing the site, for a site-created user until the claim is added again on the Security page.

### Everywhere `AspNetUserClaims` is written (core-web-api, searched 2026-11-04)

- Add Claim endpoint (`_userManager.AddClaimAsync`), order: Core first, then Keycloak.
- Remove Claim endpoint (`_userManager.RemoveClaimAsync`), order: Keycloak first, then Core.
- User delete (`_userManager.DeleteAsync` removes the claim rows).
- `SeedData.cs` line 105 (dev/local seeding).
- Create Site User: **no write (this defect).**
- `KcUserMigrator/UserManager.cs` line 189 only **reads** the table and pushes to Keycloak.

Not covered: SQL scripts, jobs or support tools outside the repo.

### Proposed fix (later)

1. In `CreateSiteUserAsync`, right after `CreateCOREUser` succeeds, call `_userManager.AddClaimAsync(user, new Claim(MinClaimTypes.SiteId, siteId.ToString()))` (or reuse `SetCoreClaimAsync`). Same order as Add Claim: Core first, then Keycloak.
2. If the claim write fails, call `CompensateFailedUserCreationAsync(user)` and return a `UserCreationError`, as the other failure branches do. `DeleteAsync` removes claim rows with the user, so the existing Keycloak and mapping rollbacks already clear the claim.
3. Keycloak stays as is: `MigrateUser` still gets the claim.
4. **Backfill** existing site users: every site user created before the fix has no Core claim row. Keycloak holds `site_id` / `drill_plan_site_id` attributes, so a one-off job (start from `KcUserMigrator`, in the opposite direction) adds the missing Core claims. Decide first which store wins when they disagree.
5. **Tests:** `SSOUserTest.CreateSiteUserAsync_EnterpriseSsoSuccess_StoresUserAndReturnsSafeContract` needs an `AddClaimAsync` setup on the `_userManager` mock. Add: claim written on success; user rolled back when the claim write fails.
6. Leave alone: the global-user create path adds no claims, probably correctly.

### Open questions

- Which store is the source of truth for site access claims after the Keycloak migration? Should User Details read Keycloak attributes like `GetUsersForSite`?
- How many existing site users have a Keycloak `site_id` but no Core claim row? (Count before sizing the backfill.)
- Does anything else read Core `AspNetUserClaims` for site access (e.g. the `AppClaimsPrincipalFactory` path)?

### To confirm (staging)

Create a site user from the Site page, then (a) open User Details as Administrator and check the Claims section, (b) query `AspNetUserClaims` for that user id. Defect confirmed if there is no `site_id` row in Core while the site user list shows the site.

Related: [[2026-10-07 Users Missing in Keycloak Feature Explained]], [[2026-07-14 Authentication Authorization and SSO IdP Brokering Feature Explained]] (dual-store user management).

---

## D-005 Shift Report Details is blank for a generated shift that was never synced

| Item | Detail |
|---|---|
| Where | core-web `Minnovare.Core.Web/Pages/Blazor/Rigs/ShiftDetails.razor` line 58 (crash); core-web-api `ShiftsController.cs`, `ShiftRepository.cs`, summary processors (why the summary is missing) |
| Type | Functional: unhandled NullReferenceException while rendering → blank page |
| Severity | Low reach. Only reachable by direct link; Shift History hides these shifts. |
| Found | 2026-11-05 on coretest, security-patch load test (release 2.23, run `2026-11-05T03-38-46-187Z`, 1 TIMEOUT of 289 journeys) |
| Reproduced | **Yes**, manually: the URL is blank every time. Record: site 108 Tropicana, rig 371 (DR3266), shift `334839f9-626e-46f8-3079-08de69b977c6`, `IsSynced = 0` (working shifts have `IsSynced = 1`). |
| Introduced by | MC-901 / MC-902 (Desmond Ma, 2022-12-29, commit `c5890928`). In every release branch 2.04 → 2.23. Not related to the 2.23 refactor or the security patch. |
| Status | **Deferred.** No code written. |

### What happens

1. `GenerateUpcomingShifts` (`ShiftsController.cs` ~line 2086) pre-creates shifts with `IsGenerated = true, IsSynced = false`.
2. If a device never syncs that shift back, no ShiftSummary is ever calculated: `ShiftRepository` (lines 43, 80), `CalculateSiteSummaryData` and `ComplianceSummaryProcessor` all filter `!IsGenerated || IsSynced`, and the shift update endpoint (~line 1238) only starts the summary step function `if (dbShift.IsSynced)`.
3. Holes sync separately, so holes can still be drilled in that shift's window (the dataset builder counted it as "has drilling").
4. `GetShiftDetailsReportRenderData` (`ShiftsController.cs` ~line 1020) does **not** filter on `IsSynced` and returns the shift with `ShiftSummary = null`.
5. `ShiftDetails.razor.cs` line 159 stores it unchecked; `ShiftDetails.razor` line 58 `@if (_shiftSummary.HasHandOverNotes)` (Production only) throws during render. The header/breadcrumb were already set from `_rig`, so the page shows the header and an empty body: no spinner, no red error box.

Shift History hides these shifts (`ShiftHistoryOverviewQuery.cs` line 61 requires `IsSynced`), so users only hit it via a saved/shared link.

### To confirm (MinnovareTest)

```sql
SELECT s.IsGenerated, s.IsSynced, s.EndTime,
       (SELECT COUNT(*) FROM ShiftSummary ss WHERE ss.ShiftId = s.Id) AS Summaries
FROM Shifts s WHERE s.Id = '334839f9-626e-46f8-3079-08de69b977c6';
```

Expected: `IsGenerated = 1`, `IsSynced = 0`, `Summaries = 0`.

**Update 2026-11-05:** reproduced again in the next load-test run (`2026-11-05T05-11-10-566Z`, 1 TIMEOUT of 293) on a different shift: site 70 Enterprise, rig 485 (DL039), shift `16d0e315-7286-425b-69ba-08de45f62cbf`, same blank body. A check of all 37 shifts in the rebuilt `test.json` (filter `IsSynced = 0 OR no ShiftSummary row`) returned **3 rows**, so this is a recurring data shape, not a one-off record. Load-test builder fixed the same day (item 4 below applied).

### Proposed fix (later)

1. **Web (minimal):** line 58 → `@if (_shiftSummary?.HasHandOverNotes == true)`. The API already returns "-" for the summary times when there is no summary. Check the rest of the page (incl. Development) for other unguarded `_shiftSummary` / `_shiftDetail` reads.
2. **Product decision:** should a generated, never-synced shift be viewable at all? Either keep it viewable (fix 1 is enough) or make the API return 404, consistent with Shift History and `ShiftRepository.GetExplicitlyLoaded`, and show a clear "shift not available" message in the web instead of a blank page.
3. **API hardening:** `GetShiftDetailReportDisplayAndExport` dereferences `shift.Rig` before the null check, so an unknown shiftId gives 500 instead of `BadRequest("Invalid shiftId")`. Check null first.
4. **Load-test dataset (done 2026-11-05):** add `AND (s.IsGenerated = 0 OR s.IsSynced = 1)` to the four shift lookups in `core-load-test/run/build-dataset.ps1` and rebuild `datasets/test.json`, so the test only opens shifts a user can reach.

### Test plan

- Open the shift above: renders with "-" summary values (fix 1) or shows a clear not-available message (fix 2).
- Open a normal synced shift with handover notes: "Yes" + eye icon still work.
- Repeat on a Development rig.
- Rebuild the dataset and rerun the load-test smoke run.

Related: [[2026-06-12 When the Blazor Error Banner Appears]], [[2026-06-16 Playwright Web Client Load Testing]].

---

## 条目模板

```
## D-00X 标题

| 项 | 内容 |
|---|---|
| 项目 / 文件 | |
| 类型 | |
| 严重程度 | 高 / 中 / 低 |
| 何时引入 | 日期、提交 |
| 是否本次 sprint 引入 | 是 / 否 |
| 发现经过 | |
| 暂不处理的原因 | |
| 修复代码 | 无 / stash 名 / 分支名 |

### 问题是什么
### 影响
### 修复方案
### 恢复 / 实施步骤
```
