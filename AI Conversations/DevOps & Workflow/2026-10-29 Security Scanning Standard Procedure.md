# Security scanning — standard procedure (how larger companies do it, mapped to Minnovare CORE)

As of 2026-10-29. Related: [[2026-10-28 NET and Node Security Audit]], [[2026-10-28 NET and Node Security Upgrade Plan]].

**Takeaway:** larger companies don't run "a security scan". They run **six kinds of scan at four points in the pipeline**, give every finding a **deadline based on its severity**, and keep a written list of **accepted exceptions**. What we did this week was a manual one-off of the first kind (dependency scanning). The procedure below makes it automatic and repeatable. Start with the steps in **Phase 1**: they're free and fit Bitbucket, TeamCity, Octopus and AWS as they are today.

## 1. The six kinds of scan

| # | Kind | What it finds | Example in CORE | Free tools that fit our stack |
|---|---|---|---|---|
| 1 | **SCA**: dependency / software composition analysis | Known CVEs in NuGet and npm packages, including transitive ones | IdentityServer4, jsPDF, System.Text.Json 6.0.0 | `dotnet list package --vulnerable --include-transitive`, NuGetAudit (built into restore), `npm audit`, **OSV-Scanner**, **Trivy** |
| 2 | **Secrets scanning** | Passwords, keys and tokens committed to git | The `sa` password in `TestDatabaseFixture.cs`, connection strings in `appsettings*.json`, the `AWS-credentials` file in core-web-api | **Gitleaks**, TruffleHog |
| 3 | **SAST**: static code analysis | Vulnerable code patterns: SQL injection, XSS, path traversal, weak crypto | Dynamic LINQ with user input, raw SQL, `MarkupString` in Blazor | .NET analyzers (`AnalysisMode`), **Semgrep**, SonarQube/SonarCloud (Community/free tier) |
| 4 | **Artifact / image scanning** | CVEs in what actually ships: runtimes, bundled JS, OS packages in containers | Self-contained Lambda zips, copied-in `wwwroot` JS, the Keycloak Docker image | **Trivy** (`trivy fs`, `trivy image`), Grype; **Amazon Inspector** for ECR images and Lambda |
| 5 | **DAST**: scanning the running app | Missing security headers, cookie flags, exposed endpoints, injection reachable over HTTP | Dev/staging API and Web, the Keycloak login | **OWASP ZAP** baseline scan |
| 6 | **Host / runtime scanning** | Missing OS patches and outdated runtimes on servers | EC2 Windows/IIS servers, the TeamCity agent | **Amazon Inspector** (EC2, through the SSM agent), AWS Systems Manager Patch Manager |

Plus one that isn't a scanner but makes all of them work: an **SBOM** (software bill of materials). It's a machine-readable list of every component in a build. With an SBOM per release, "are we affected by CVE-X?" takes minutes, not a day like this week. Tools: **Syft**, `trivy sbom`, CycloneDX for .NET and npm.

## 2. When each scan runs (the four checkpoints)

| Checkpoint | What runs | Blocks? | Where, for us |
|---|---|---|---|
| **Every PR / push** | Secrets (Gitleaks), SCA on changed lock files, SAST on changed code | **Yes** for new Critical/High and any secret | Bitbucket Pipelines (already runs on every push) |
| **Every release build** | Full SCA, artifact scan of the build output, SBOM generated and stored with the release | **Yes** for Critical; High needs an exception to ship | TeamCity (Build Api / Build Web), before *Upload Octopus Packages* |
| **Nightly / weekly** | Full SCA and artifact scan of **every supported release branch**, against the newest advisory data | No: creates tickets | TeamCity scheduled trigger, or a Bitbucket scheduled pipeline |
| **Monthly** | Host patching (Windows Update, .NET Hosting Bundle), DAST on staging, Keycloak and base-image review, exception review | No: creates tickets | Patch window per environment (dev → test → staging → PROD) |

Plus:
- **Yearly or before big releases:** an external **penetration test**.
- **When a big CVE drops** (like the 13 and 25 Oct .NET releases): the **"zero-day drill"**. Search the SBOMs, list what's affected, and patch within the SLA.

The **nightly** run matters most. A dependency that was clean on release day gets a CVE a month later, and only a re-scan of the *already shipped* branches catches that. That's exactly how IdentityServer4 and jquery-validation slipped through.

## 3. Severity → deadline (SLA)

Common industry practice, roughly in line with FedRAMP's continuous-monitoring deadlines (High 30 days, Moderate 90, Low 180) and CISA's *Known Exploited Vulnerabilities* rule (2 weeks for actively exploited CVEs):

| Severity | Fix by | Notes |
|---|---|---|
| **Critical**, or on the CISA KEV list (actively exploited) | **7 days** (KEV: as fast as possible, max 14) | Hotfix branch from the release PROD runs if needed |
| **High** | **30 days** | Usually goes into the next release |
| **Medium** | **90 days** | |
| **Low** | **180 days**, or accept | |

**Adjust by real exposure, then write the reason down.** Examples from this week:
- moment's path traversal is High, but it only affects Node servers. In the browser it isn't reachable, so the effective severity is Low.
- jquery-validation's XSS is Moderate, but it's reachable in the browser, so fix it first.

That adjustment is normal practice; doing it **without a written reason** is not.

## 4. Exceptions (accepted risk)

Every finding you can't fix by its deadline goes into an **exceptions list** (a file in the repo, or a Jira label) with:

| Field | Example |
|---|---|
| Finding | IdentityServer4 4.1.2: GHSA-55p7-v223-x366, GHSA-ff4q-64jc-gx98 |
| Why it can't be fixed now | Abandoned upstream with no patched version; replacement is a project |
| Mitigation | Only internal clients; tokens short-lived; replacement ticket MC-xxxx |
| Approved by / date | Tech lead, 2026-11-xx |
| **Expires** | 2027-02-xx (review then; an exception never lasts forever) |

In tooling, the same list becomes `<NuGetAuditSuppress Include="<advisory URL>" />` entries in the csproj, or a `.trivyignore` / `osv-scanner.toml`, **each with a comment pointing to the exception**. Then the build can block on *new* findings without being red forever because of known ones.

## 5. Who does what

- **Developer:** fixes findings in their PR. Doesn't merge with new Critical/High or secrets.
- **Tech lead / reviewer:** approves exceptions and checks that the dependency changes in a PR look right. A new package with `"hasInstallScript": true` in `package-lock.json` is the cue to look closer (native binaries, see 4.1 of the upgrade plan).
- **Release owner:** checks the release build's scan result and SBOM before the Octopus deploy to PROD.
- **Infra / ops owner:** monthly host patching, Inspector findings, TeamCity agent and Keycloak image updates.
- **Monthly 30-minute review:** open findings vs SLA, exceptions about to expire, and what's new.

## 6. Metrics people actually track

- Open Critical/High findings per repo (trend should go down).
- Findings past their SLA (target: 0).
- **Time to remediate** (CVE published → fix in PROD), median per severity.
- Number of active exceptions and how many expire this month.
- Coverage: % of repos and release branches scanned nightly; % of releases with an SBOM.

## 7. Roadmap for Minnovare CORE

### Phase 1: free, low effort, start now (about 1–2 days)
- [ ] **Secrets scan** of both repos' full history with Gitleaks, once. Then rotate anything real it finds (likely candidates: the test `sa` password, anything in `AWS-credentials` and `appsettings*.json`). Then add Gitleaks to `bitbucket-pipelines.yml` so new secrets fail the push.
- [ ] **SCA in Bitbucket Pipelines:** add `dotnet list package --vulnerable --include-transitive` and `npm audit --omit=dev --audit-level=high`, failing on Critical/High. Add the exceptions list (section 4) first, so the build doesn't fail because of IdentityServer4 on day one.
- [ ] **OSV-Scanner or Trivy over the whole repo** (`osv-scanner -r .` / `trivy fs .`). They read csproj, lock files *and* copied-in JS, so this covers last week's `wwwroot` gap automatically.
- [ ] **Turn on Amazon Inspector** in the AWS account(s) for EC2, Lambda and ECR (Keycloak image). This needs an AWS admin. It continuously reports missing OS patches and runtime CVEs on the servers and in the Lambdas, which is what we did by hand this week.

### Phase 2: per release (about 1 week)
- [ ] TeamCity Build Api / Build Web: a step that runs `trivy fs` on the publish output and generates an **SBOM** (CycloneDX), attached to the build and pushed to Octopus with the package.
- [ ] A TeamCity **nightly** trigger that re-scans every supported `release/*` branch and opens Jira tickets for new findings.
- [ ] **Renovate** (works with Bitbucket) or a monthly dependency-bump ticket, so updates arrive in small, regular PRs instead of one big patch every two years.

### Phase 3: maturity (ongoing)
- [ ] SAST: SonarCloud or Semgrep on PRs, starting with the security rules only, so the first run isn't 2,000 warnings.
- [ ] OWASP ZAP baseline scan against staging, monthly or per release.
- [ ] Monthly patch window per environment as a calendar routine (Windows Update + Hosting Bundle + TeamCity agent + Keycloak image).
- [ ] External penetration test before major releases; replace IdentityServer4.

## 8. Reference frameworks (to cite when proposing this)

- **NIST SSDF** (Secure Software Development Framework, SP 800-218): the US standard for "secure development practices". Most enterprise security questionnaires map to it. https://csrc.nist.gov/pubs/sp/800/218/final
- **OWASP SAMM** (Software Assurance Maturity Model): a maturity ladder to measure where a team is and plan the next step. https://owaspsamm.org
- **OWASP ASVS** (Application Security Verification Standard): a checklist of what the app itself must do (auth, sessions, input validation). Useful for the Keycloak/IdentityServer and API work. https://owasp.org/www-project-application-security-verification-standard/
- **CISA Known Exploited Vulnerabilities catalog**: the list of CVEs being exploited right now; anything on it jumps the queue. https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- **SLSA** (Supply-chain Levels for Software Artifacts): build integrity, i.e. proof that what's deployed was built from the reviewed code. Relevant later for TeamCity → Octopus. https://slsa.dev

Hexagon, as a large group, very likely already has a security team, an approved scanner (often a commercial one: Snyk, Mend, Black Duck, Checkmarx, Veracode, Microsoft Defender) and its own SLA policy. **Ask them first.** If they have one, use their tool and SLAs and keep this note as the "how it fits our pipeline" part.
