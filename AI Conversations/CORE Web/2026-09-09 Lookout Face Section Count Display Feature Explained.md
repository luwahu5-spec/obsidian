---
date: 2026-09-09
updated: 2026-12-16
source: Claude Code
project: both
tags: [domain-knowledge, lookout, cut-face, svg, blazor, twin-boom, devop-v3]
---

# Lookout: what the feature actually does (face sections, data, twin boom)

> **Takeaway:** A **lookout** is the deliberate outward angle a jumbo driller puts on a hole, so the next round keeps the tunnel's full size.
> - The tablet records it per **face section** (15 sections, a 5×3 grid) as:
>   - a horizontal offset in mm, Left or Right
>   - a vertical offset in mm, Up or Down
>   - optionally, a minimum inclination
> - Each record belongs to one **cut** (one drilled round), one driller and, since MC-1843, one **boom**.
> - The Lookout page counts the records per section on an SVG face diagram, and lists the ones for the selected section.
> - Lookouts are records the driller chose to save, not one per hole. A section can have zero, one or many.

## The business/physical reality being modelled
*(The mining meaning is general development-drilling practice; the data shape below is from the code.)*

- **Development** means driving a tunnel (a "drive" or "heading"). The jumbo drills a pattern of holes into the rock face, the holes are charged and fired, and the tunnel advances by about one hole length. One drill-and-blast cycle is a **cut** (also called a round), `DevelopmentDriveDrillingDetails` in the code.
- **The geometry problem:** the boom's feed beam has thickness, so a perimeter hole can't be collared exactly on the tunnel wall and drilled perfectly parallel to it. Holes drilled straight would leave each new round slightly smaller than the last, and the tunnel would "close in". So perimeter holes are angled outward: they **look out**.
  - **Too little lookout** leaves the tunnel under-size ("tight"). The rock then has to be scaled or re-drilled.
  - **Too much lookout** causes overbreak: extra rock to muck out, more ground support, and more cost.
- **Why record it:** the driller logs the lookout achieved per area of the face, so supervisors can check drilling quality per cut, per driller, and (now) per boom.
- **The face grid:** 5 rows × 3 columns = 15 sections. `SectionIndex = row × 3 + column` (`LookoutDetails.razor.cs:80-82`, `:230-239`).

| row \ column | 0 Left Perimeter | 1 Horizontal Burn | 2 Right Perimeter |
|---|---|---|---|
| 0 **Backs** (roof) | 0 | 1 | 2 |
| 1 **Burden** | 3 | 4 | 5 |
| 2 **Vertical Burn** | 6 | 7 | 8 |
| 3 **Knees** | 9 | 10 | 11 |
| 4 **Lifters** (floor) | 12 | 13 | 14 |

  The burn is the central opening that the rest of the round breaks into. Backs, knees and lifters are the roof, lower-wall and floor holes. (The 2026-09-09 version of this note listed the rows bottom-up. The code's order is top-down: Backs = row 0.)

## What one lookout record holds (Shared `CutLookout.cs:12-39`)

| Field | Meaning |
|---|---|
| `Id` (Guid) | Created by the tablet. A resend with the same Id **updates** the record instead of duplicating it (`DevelopmentSyncService.cs:265-292`) |
| `Cut` | The round it was recorded on, and through it the rig, drive and shift |
| `SectionIndex` | 0–14, see the grid above |
| `HorizontalDistance` + `HorizontalDirection` | Sideways lookout in **mm**, `Right = 0` / `Left = 1` (`DrillDirectionType`, `:41-51`) |
| `VerticalDistance` + `VerticalDirection` | Up/down lookout in **mm**, `Up = 2` / `Down = 3` |
| `MinimumInclination` + `MinInclinationChecked` | Optional minimum-inclination check, in degrees. The page shows "-" when it wasn't checked (`LookoutDetails.razor.cs:301`) |
| `FaceCutType` | Only `BURN_CUT` exists |
| `DrilledByDriller` | Who saved it |
| `LastUpdated` | Tablet action time ("Time Saved" column) |
| `SensorPosition` (MC-1843) | **Which boom**: `Undefined` (single boom or older app), `Left`, `Right`. Stored as text (nvarchar(16), default 'Undefined') |

Watch the two different Left/Right enums:
- `DrillDirectionType.Left = 1` is a **direction of the lookout**.
- `SensorPosition.Left = 1` is **which boom** recorded it.

They are unrelated, even though both use 1 for Left.

## Data flow
1. **Tablet → API:** `POST Development/PostCutLookout/bulk` with a list of `CutLookoutCommandModel` (`DevelopmentController.cs:151-187`).
   - `ResolveLookouts` finds the rig from the first item and checks site access (DrillPlanOnly users are allowed).
   - `SaveLookoutsAsync` (`DevelopmentSyncService.cs:261-296`) upserts each record by Id. The upload field `MinIncl` maps to `MinimumInclination`, `ActionTime` to `LastUpdated`, and `SensorPosition` is copied as sent (`:282`).
2. **Web → API:** `GET Development/Cut/{cutId}/Lookouts` (`DevelopmentController.cs:189`). It checks the cut's site, then calls `CutService.GetLookoutByCutId`.
3. **Web page:** `/Sites/Development/Rigs/{rigId}/Shifts/{shiftId}/Cut/{cutId}/Lookout` (`LookoutDetails.razor:1`). It loads all of the cut's lookouts (`LookoutDetails.razor.cs:135`), groups them by `SectionIndex` for the diagram, and shows the selected section in the table. The table has these columns:
   - Horizontal Lookout, Horizontal Distance (mm), Horizontal Direction
   - Vertical Lookout, Vertical Distance (mm), Vertical Direction
   - Minimum Incl (degrees)
   - Time Saved
   
   "Export Lookout Report" downloads a CSV zip.

## Twin Boom (MC-1843)
- On a Twin Boom rig each boom drills its own side of the face, so each boom's lookouts are recorded separately. The tablet sends `SensorPosition` (agreed contract: 1 = Left, 2 = Right).
- **Web:** Left Boom / Right Boom tabs appear when `RigType == TwinBoomJumbo` **and** at least one lookout isn't `Undefined`. The selected boom then filters both the diagram counts and the table. The title shows "Lookout Details - Left Boom". The Rig and Drillers line sits above the card.
- **Old data and single-boom rigs** stay `Undefined`, so they show the original single view.

## The diagram (SVG face) — how the counts are drawn

### Grid geometry
- Grid geometry (row/column names, spacing percentages) is hard-coded in `DrawCutSections()`, not configurable per site: [CutFaceComponent.razor.cs:32-80](Minnovare.Core.Web/Pages/Blazor/Shared/CutFaceComponent.razor.cs#L32-L80).
- Each section gets an `Index = rowIndex * cols + colIndex` (0-14), used as the join key against the lookout data: [CutFaceComponent.razor.cs:74](Minnovare.Core.Web/Pages/Blazor/Shared/CutFaceComponent.razor.cs#L74).

## Where it takes effect
- Parent page `LookoutDetails.razor.cs` loads all lookouts for the cut (`GetAllLookoutDataByCut`) and groups them into `_lookoutMap` (`Dictionary<int, List<CutLookoutDisplay>>`) keyed by `lookout.SectionIndex`: [LookoutDetails.razor.cs:124-139](Minnovare.Core.Web/Pages/Blazor/Development/LookoutDetails.razor.cs#L124-L139).
- That map is passed straight into the child component as `DataSource="@_lookoutMap"`: [LookoutDetails.razor:27-31](Minnovare.Core.Web/Pages/Blazor/Development/LookoutDetails.razor#L27-L31).
- Selecting a section (`OnSelectedSectionChanged`) swaps the table's `_displayLookout` to that section's list (or all lookouts if deselected, index `< 0`), sorted by `LastUpdated` descending: [LookoutDetails.razor.cs:145-164](Minnovare.Core.Web/Pages/Blazor/Development/LookoutDetails.razor.cs#L145-L164).

## How it feeds the numbers/UI
- `CaculateLookoutCount(index)` looks up `index` in `DataSource`; returns `value.Count` if present, else `0`: [CutFaceComponent.razor.cs:83-93](Minnovare.Core.Web/Pages/Blazor/Shared/CutFaceComponent.razor.cs#L83-L93). This becomes `FaceSection.Count`.
- Each `FaceSection`'s polygon points are computed from the grid geometry; `GetCentroidX`/`GetCentroidY` run the standard polygon-centroid (shoelace-formula-based) calculation over those points: [CutFaceComponent.razor.cs:113-143](Minnovare.Core.Web/Pages/Blazor/Shared/CutFaceComponent.razor.cs#L113-L143).
- The markup draws one `<g>` per section containing a `<polygon>` (the shape, click target) and a `<text>` positioned at `(centroidX, centroidY)` with `text-anchor="middle"` / `alignment-baseline="central"`, so the count digit sits visually centered regardless of the section's irregular trapezoid shape: [CutFaceComponent.razor:6-17](Minnovare.Core.Web/Pages/Blazor/Shared/CutFaceComponent.razor#L6-L17).
- The selected section (blue highlight in the screenshot) is driven by CSS class `"selected"` vs `"stroked"` from `GetPolygonClass`, compared against the `SelectedIdx` parameter — independent of the count logic: [CutFaceComponent.razor.cs:108-111](Minnovare.Core.Web/Pages/Blazor/Shared/CutFaceComponent.razor.cs#L108-L111).

## Design subtleties & edge cases
- A section with zero lookouts still renders — `CaculateLookoutCount` falls back to `0` rather than hiding the section or its text.
- The centroid formula works for any convex/simple polygon, which matters because sections aren't uniform rectangles — the Backs row and perimeter columns are trapezoids due to the `xPointPercentages`/`rowWidthPercentages` tapering ([CutFaceComponent.razor.cs:35-37](Minnovare.Core.Web/Pages/Blazor/Shared/CutFaceComponent.razor.cs#L35-L37)), so a naive bounding-box center would be visually off-center for those.
- `SectionIndex` is the only link between the visual grid and lookout records — if the grid geometry (rows/cols) ever changes, the index math (`rowIndex * cols + colIndex`) must stay in sync with however `SectionIndex` is assigned when a lookout is created, or counts will land on the wrong section.

- **The boom tag is trusted exactly as the tablet sends it.** On 2026-12-16 a local sync of cut `69D7C5FF…` (rig 366) stored 30 lookouts, sections 0–14 twice with two sets of Ids, **all Left**.
  - The same shift's `ShiftBoomCounters` had both positions 1 and 2.
  - The API copies the value as sent, and a missing value would become `Undefined`, not Left. So the tablet most likely labelled the Right boom's lookouts as Left.
  - The web was filtering correctly: Left tab = 2 per section, Right tab = 0.
  - Pending confirmation from the app team, or a capture of the request body.

## Questions asked
- 2026-09-09 — "How are the integers displayed over each face section?" → SVG `<text>` at each polygon's centroid, value = `List<CutLookoutDisplay>.Count` per section from `_lookoutMap` grouped by `SectionIndex`. See "How it feeds the numbers/UI".
- 2026-12-16 — "Explain in detail what the lookout is." → The outward angle on holes that keeps the tunnel at full size, recorded per face section (mm horizontal/vertical, optional minimum inclination) per cut, driller and boom. See *The business/physical reality*, *What one lookout record holds*, *Data flow*, *Twin Boom*.

## Related
- [[2026-11-13 Boom Entity and ShiftBoomCounters Feature Explained]]: the Boom entity and per-boom counters (the same `SensorPosition` contract)
- [[2026-12-02 Rig Health Services and Calibration Tables Feature Explained]]: other per-boom data
