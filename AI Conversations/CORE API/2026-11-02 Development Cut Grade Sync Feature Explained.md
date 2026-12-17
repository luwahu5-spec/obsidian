---
date: 2026-11-02
updated: 2026-11-02
source: Claude Code
project: core-web-api
tags: [domain-knowledge, development, grade, drilling-details, devop-sync]
---

# Development cut grade sync — what the feature actually does

> **Takeaway:** DevOp (the tablet app) can send an optional `grade` with each development cut (one `DevelopmentDriveDrillingDetails` row). The API stores it in five nullable columns so core-web can display it. The non-obvious rule: **the POST is a full-state replace for grade — omitting `grade` (or sending `null`) CLEARS any stored grade to null; it does not "leave it unchanged".** So any client that re-posts a cut without a grade will wipe a grade that was there.

## The business reality being modelled
A development drive (tunnel) is advanced in cuts. The slope of the drive — its grade (e.g. 1 in 3, or 20.5%) and whether it inclines, declines or is flat — is recorded by the operator in DevOp and synced back to CORE with the cut, so it can be shown in core-web. Older cuts, or cuts from app versions that don't send grade, simply have no grade (null).

## The configuration chain (request → columns)
- Request model: `DevelopmentDriveDrillingCommandModel.Grade` is an optional object — `Minnovare.Core.Shared/.../Models/DevelopmentDriveDrillingDetails.cs:82-83`.
- Grade shape: `Format` (0 Fraction, 1 Percentage) and `Direction` (-1 Decline, 0 Flat, 1 Incline) are mandatory *when a grade object is sent* (`Required.Always`, `...DrillingDetails.cs:95-101`); `Numerator`, `Denominator`, `Percentage` are optional.
- Entity columns: five nullable columns, `GradeFormat/GradeDirection/GradeNumerator/GradeDenominator/GradePercentage` — `...DrillingDetails.cs:34-38`; migration `20261027055919_AddDevelopmentDrillingDetailsGrade`.

## Where it takes effect — the "clear" rule
- Controller `PostDevelopmentDriveDrillingDetails` copies all scalar fields from the request onto the entity, then calls `drilledDetail.ApplyGrade(command.Grade)` — `Minnovare.Core.WebApi/Controllers/DevelopmentController.cs:910`.
- `ApplyGrade` (`...DrillingDetails.cs:44-50`) uses `grade?.X` for every column. If `grade` is null, **every** `grade?.X` is null, so all five columns are overwritten with null. There is no "if (grade != null)" guard — that is deliberate, documented in the controller remarks (`DevelopmentController.cs:838`: "when omitted the stored grade is cleared").
- Mental model: the request is the *complete truth* about the cut. "Grade not mentioned" = "this cut has no grade", not "don't touch it". Same pattern as the other fields on that endpoint (e.g. an omitted `comment` becomes null too).

## Verified behaviour (local API test, 2026-11-02)
- Fraction 1/3 incline → stored format 0, direction 1, 1, 3.
- Percentage 20.5 decline → format 1, direction -1, percentage 20.50.
- Create with grade, then POST same `id` with **no** grade → all five columns null (clear confirmed).
- Create then POST same `id` with a *different* grade → replaced, old values gone (e.g. fraction columns went null when switched to percentage, because `ApplyGrade` overwrites all five each time).
- Grade object missing `format` or `direction` → 400 (deserialization fails); `"grade": null` → 200 and cleared.

## Design subtleties & edge cases
- **Clear vs unchanged trap:** if any client (or a retry/edit path) re-syncs a cut using an older payload without `grade`, the grade is silently erased. If "omitted = keep" were wanted, `ApplyGrade` would need a null guard — a behaviour change to decide deliberately.
- **Switching format leaves no stale values:** because all five columns are rewritten each call, a Percentage grade will null the numerator/denominator and vice versa — but only if the client sends them as null/omits them; values the client sends in unused fields are stored as received.
- **Values stored as received (not validated server-side):** out-of-range enums (`format: 5`, `direction: 9`) returned 200 and were stored; `denominator: 0` returned 200; a huge `percentage` overflowed the decimal column → 500 with exception text in the body. Validation is assumed to be DevOp's job (`...DrillingDetails.cs:41-42` comment). Open decision whether the API should reject these.

## Questions asked
- 2026-11-02 — "What does 'missing grade clears the stored one' mean?" → The POST overwrites all five grade columns from the request; no grade in request = all null. See "Where it takes effect".

## Related
- [[2026-09-03 Sync After Login Endpoints Feature Explained]]
- [[2026-12-09 Development Cut Comments Feature Explained]] - the cut's comment travels on the same POST, with the same full-replace behaviour
