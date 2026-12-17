---
date: 2026-12-09
updated: 2026-12-09
source: Claude Code
project: both
tags: [domain-knowledge, development, cut-comments, drilling-details, devop-sync, shift-report]
---

# Development cut comments — what the feature actually does

> **Takeaway:** A development cut (one `DevelopmentDriveDrillingDetails` row) has exactly **one** comment: a free-text string of up to 1000 characters. DevOp sends it as `Comment` on the cut, and CORE stores it as is in one column. There is **no timestamp, author or "phase" (start / during / end of cut)** anywhere in the contract or the table. If the app joins several remarks into that one box, CORE cannot recover when each remark was made. A chronological "Cut Comments" pop-up needs the **app to send each comment separately with its time**: that's a contract change, not a CORE-only change.

## The business/physical reality being modelled
- During a cut the driller can note problems: at the start, while drilling, or at the end (e.g. "poor water pressure", "300 backs / 300 lifters").
- Today the tablet has one comment box per cut. Whatever is in that box when the cut is synced is what CORE gets.
- Real local data (2026-12-09): 239 of 1,521 cuts have a comment, the longest is 105 characters, and multi-line comments use plain line breaks (`300 backs\n300 lifters\n...`). None carries a time.

## The configuration chain (where the comment enters CORE)
1. **Tablet sync (create or re-send a cut):** `POST /Development/PostDevelopmentDriveDrillingDetails`
   - endpoint: `Minnovare.Core.WebApi/Controllers/DevelopmentController.cs:797`
   - body is `List<DevelopmentDriveDrillingCommandModel>`; `Comment` is a plain `string` at `Minnovare.Core.Shared/Models/DevelopmentDriveDrillingDetails.cs:80`
   - copied as is: `drilledDetail.Comment = drillingDetailCommandModel.Comment;` at `Minnovare.Core.Services/ShiftSync/DevelopmentSyncService.cs:109`
2. **Tablet edit of a saved cut:** `PUT /Development/UpdateCut`
   - endpoint: `DevelopmentController.cs:130`
   - body is the whole `DevelopmentDriveDrillingDetails` entity; saved by `Update(cut)` at `DevelopmentSyncService.cs:300`, so the comment is replaced along with every other field.
3. **Storage:** `DevelopmentDriveDrillingDetails.Comment`, `[MaxLength(1000)]` at `Minnovare.Core.Shared/Models/DevelopmentDriveDrillingDetails.cs:55-56`. One column, one value per cut.

## How it feeds the UI
- Shift report drilling details table: the provider puts `detail.Comment` into the `Comments` cell (`Minnovare.Core.Services/TableData/ShiftReportDrillingDetails/Providers/DefaultDevelopmentShiftReportDrillingDetailsProvider.cs:115`).
- That column is `ColumnType.StringHover`, i.e. shown as a hover tooltip (`.../Profiles/DefaultDevelopmentShiftReportDrillingDetailsProfile.cs:79`). This is the "simple tooltip" the Cut Comments mockup wants to replace with a click-through pop-up like Targets Set.

## Design subtleties & edge cases
- **Re-send replaces, never appends.** Both the POST (re-sent cut) and the PUT overwrite the column. If the app sends the comment again after the driller adds a line, CORE keeps only the latest full string. That's why the app concatenates on its side.
- **Contrast with targets.** Targets Set already works as a list because each target is its own record with `ActionTime` (`DevelopmentTargetSet`), sent through its own endpoint (`POST /Development/RecordTargetsSet`). Comments have no equivalent record.
- **What a chronological list would need** (not decided, for discussion with the app team):
  - The app sends each comment as its own item with a time (and the phase, if the mockup's "(At Start cut)/(During Cut)/(At End Cut)" labels are kept), e.g. a `Comments: [{ time, phase, text }]` list on the cut or a separate endpoint like targets.
  - CORE stores them in a new child table (one row per comment).
  - Older app versions keep sending the single string, so CORE keeps the old column and shows it as one undated row. Splitting the old string on line breaks would give rows but **no times**, and any order is a guess.

## Questions asked
- 2026-12-09: "Which API endpoint receives the cut comments? The app concatenates all comments into one string; can it be passed with a time stamp?" → `POST /Development/PostDevelopmentDriveDrillingDetails` (plus `PUT /Development/UpdateCut` for edits). It's one string with no time, so a time per comment needs an app contract change. See *Design subtleties*.

## Related
- [[2026-11-02 Development Cut Grade Sync Feature Explained]]: same endpoint, same full-replace behaviour
- [[2026-08-05 Shift Report Drilling Details Generic Table Implementation]]: where the Comments column is rendered
