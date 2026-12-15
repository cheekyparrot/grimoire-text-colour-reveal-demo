# Compass Tile Naming Scheme

## Overview

The backdrop image is sliced into a 3×3 grid of tiles. The centre tile is the **anchor**: it contains the horizon and the main content, and it is the only tile guaranteed to load in every viewport regime. The eight surrounding tiles are optional filler, loaded only in the aspect-ratio regime where they are needed:

- **Tall (portrait) viewports** load the middle column: `C` + `S` on phones (no flank needed); `C` + `E` + `S` + `SE` on vertical tablets.
- **Wide (landscape) viewports** load `C` + `E` (the anchor plus the right flank under the text column).
- Because every tile is sliced from the same original image, edges always match and the scene is continuous with no seams or cropping.

Terms used here — anchor, regime, composition, tile list, lockstep, coverage-mask twins — are defined in the project glossary (`docs/glossary.md`), the canonical vocabulary; this document does not repeat definitions.

**The scheme accommodates unused tiles by design.** Only the middle and right columns are ever intended to be generated; the left column (`W`, `NW`, `SW`) is deliberately omitted. The naming reserves those compass points anyway, so a left flank could be added later without renaming anything, but no asset, CSS layer list, or regime ever needs to reference them. A missing tile is not a hole in a coordinate system, it is simply a compass point that was never sliced.

## The grid

Each cell is named by compass position relative to the anchor:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 470" font-family="Georgia, serif">
  <style>
    .cell { fill: #f6f2e8; stroke: #9a8f7a; stroke-width: 2; }
    .anchor { fill: #e8dcc0; stroke: #7a5a20; stroke-width: 3; }
    .lbl { font-size: 20px; fill: #3a3020; text-anchor: middle; }
    .sub { font-size: 11px; fill: #8a7f68; text-anchor: middle; font-style: italic; }
    .cap { font-size: 14px; fill: #555; }
    .unused { fill: #f0ece4; stroke: #c8c0b0; stroke-width: 2; stroke-dasharray: 7 5; }
    .ulbl { font-size: 20px; fill: #b0a890; text-anchor: middle; }
    .usub { font-size: 11px; fill: #b0a890; text-anchor: middle; font-style: italic; }
  </style>
  <!-- Grid: 3 cols x 3 rows, cell 170x130, origin 40,60 -->
  <!-- Row 1 (North) -->
  <rect class="unused" x="40"  y="60" width="170" height="130"/>
  <rect class="cell" x="210" y="60" width="170" height="130"/>
  <rect class="cell" x="380" y="60" width="170" height="130"/>
  <!-- Row 2 (Centre) -->
  <rect class="unused" x="40"  y="190" width="170" height="130"/>
  <rect class="anchor" x="210" y="190" width="170" height="130"/>
  <rect class="cell" x="380" y="190" width="170" height="130"/>
  <!-- Row 3 (South) -->
  <rect class="unused" x="40"  y="320" width="170" height="130"/>
  <rect class="cell" x="210" y="320" width="170" height="130"/>
  <rect class="cell" x="380" y="320" width="170" height="130"/>

  <!-- Horizon line across anchor -->
  <line x1="210" y1="230" x2="380" y2="230" stroke="#7a5a20" stroke-width="2" stroke-dasharray="6 4"/>

  <!-- Labels -->
  <text class="ulbl" x="125" y="120">NW</text><text class="usub" x="125" y="140">reserved — not sliced</text>
  <text class="lbl" x="295" y="120">N</text><text class="sub" x="295" y="140">procedural — no file</text>
  <text class="lbl" x="465" y="120">NE</text><text class="sub" x="465" y="140">procedural — no file</text>
  <text class="ulbl" x="125" y="250">W</text><text class="usub" x="125" y="270">reserved — not sliced</text>
  <text class="lbl" x="295" y="235">C</text><text class="sub" x="295" y="275">anchor — horizon</text>
  <text class="lbl" x="465" y="250">E</text><text class="sub" x="465" y="270">flank (wide)</text>
  <text class="ulbl" x="125" y="380">SW</text><text class="usub" x="125" y="400">reserved — not sliced</text>
  <text class="lbl" x="295" y="380">S</text><text class="sub" x="295" y="400">skirt (tall)</text>
  <text class="lbl" x="465" y="380">SE</text><text class="sub" x="465" y="400">corner (vertical only)</text>

  <!-- Regime legend -->
  <text class="cap" x="40" y="30">Schematic only — cell sizes and aspect ratios are NOT uniform; names are positional, not dimensional.</text>
  <text class="cap" x="40" y="48">Starting configuration: phone loads C + S; vertical tablet loads all four sliced tiles; horizontal loads C + E.</text>
  <text class="cap" x="40" y="490">NE is procedural sky like N; SE is photographic. Tile lists are per-regime configuration, not doctrine — this is the starting point.</text>
</svg>
```

## File naming

Backdrop tiles follow the existing repo convention (`Background.jpeg`):


| File                      | Role                                                                       | Loaded when                                          |
| ------------------------- | -------------------------------------------------------------------------- | ---------------------------------------------------- |
| `Background-C.jpeg`       | Anchor: horizon + main content                                             | Always                                               |
| `Background-E.jpeg`       | Right flank (under the text column); crosses the horizon, needs mask twins | Vertical tablet and horizontal regimes               |
| `Background-S.jpeg`       | Ground below the anchor ("skirt")                                          | Phone and vertical tablet regimes                    |
| `Background-SE.jpeg`      | Corner: skirt + right flank                                                | Vertical tablet only                                 |
| —                         | `N` / `NE`: procedural white sky fill, never sliced                        | All regimes (as the sized sky-fill layer; see `docs/anchoring.md`) |
| `Background-W/NW/SW.jpeg` | Left column — **reserved names, never sliced**                             | Never (available should a left flank ever be wanted) |


## Loading regimes

Notes on the regimes (tile lists are per-regime configuration, tunable on hardware):

- **Upper row is always procedural.** `N` and `NE` represent nothing but flat white sky, so they are never sliced. Under horizon-framed anchoring the sky fill is a *sized layer* (white above, transparent below, height up to the photo-composition's top), not a whole-box `background-color` — see `docs/anchoring.md`. Photographic tiles are therefore `C`, `E`, `S`, `SE` only.
- **The horizon is always confined to the middle row (`C` + `E`).** Background images that don't conform are not usable. Consequence: `E` crosses the horizon and needs real coverage-mask twins (`Sky-Coverage-Mask-E.png` / `Land-Coverage-Mask-E.png`), horizon-accurate like the anchor's. `C` and `E` are the only two tiles requiring mask files.
- **`S` and `SE` stay photographic** but sit entirely below the horizon: no mask files, just a procedural opaque layer in the land mask sized like each tile (the cheap case per the lockstep rule).
- Loading `S` in any regime implies the horizon is *framed* rather than bottom-pinned. That decision is now settled: horizon-framed anchoring is designed and approved (`docs/anchoring.md`), including the choreography review it requires per regime.

## Required runtime assets

The complete set of image assets the page loads:

- `Background-C.jpeg`, `Background-E.jpeg`, `Background-S.jpeg`, `Background-SE.jpeg` — photographic backdrop tiles
- `Sky-Coverage-Mask-C.png` / `Land-Coverage-Mask-C.png`, `Sky-Coverage-Mask-E.png` / `Land-Coverage-Mask-E.png` — coverage-mask twins for the two horizon-crossing tiles

The upper row (`N`, `NE`) is procedural (white sky fill) and the left column (`W`, `NW`, `SW`) is never sliced, so no other image assets exist.

## Non-uniform tile geometry

Because tiles need not be uniform in size or aspect ratio, the CSS geometry is specified **per tile**, not by a single grid multiplier:

- Each tile's size and position is stated explicitly in the layer lists, keyed to the slice boundaries of the source image, and mirrored identically in all three layer lists (backdrop, sky mask, land mask) in every regime — the lockstep rule applied per tile.
- Per-tile `calc()` positions should be computed against `100%` of the inset-0 box, never `100vw`: with classic scrollbars `100vw` is wider than the box the layers paint in, and per-tile geometry is exactly where that discrepancy surfaces (already flagged in `docs/responsive-extension-tiles.md`).
- The \~2px seam allowance at each internal join is per join, and joins are no longer evenly spaced, so each edge's overlap is stated with its tile, consistently across the three layer lists.

Coverage-mask twins (needed only for tiles that cross the horizon) use the same suffix so the parallel between a tile and its masks is visible at a glance:

- `Sky-Coverage-Mask-C.png` / `Land-Coverage-Mask-C.png` — the anchor crosses the horizon, so it needs real coverage twins.
- A tile entirely on one side of the horizon needs no mask file; where it does need coverage, the mask gets a procedural opaque layer sized like the tile (per the lockstep rule in `docs/responsive-extension-tiles.md`).

## Why compass, not indexes

- **Self-describing:** the layout is legible without a legend, and the media-query regimes read naturally ("tall loads C + S").
- **Semantic:** `S` *is* the skirt, `W`/`E` *are* the flanks, matching the vocabulary in the glossary (`docs/glossary.md`). `N` names a *position*, the procedural sky point — the name reserves the slot even though no file exists.
- **Horizon-crossing is visible:** only the anchor needs mask twins, and the naming makes that obvious.
- **No negative numbers:** the anchor-centred grid avoids the `image-x-y` negative-index problem entirely; compass positions are all positive, pronounceable, and familiar.
- **Extends to masks cleanly:** `Sky-Coverage-Mask-N.png` parallels `Background-N.jpeg` with no extra conventions.

## Notes and open points

- `NE` is never needed (procedural sky, like `N`). `SE` is needed only by the vertical tablet regime; whether any viewport ever needs tiles beyond the 3×3 canvas is unlikely. The left column is not sliced at all, by design decision, though its names remain reserved.
- Rename is mechanical: the current `Background.jpeg` becomes `Background-C.jpeg` (and the masks become `*-C.png`); `git mv` preserves history.
- Once tiles are introduced, `--sky-mask-image`, `--land-mask-image`, `--mask-size`, and `--mask-position` switch per regime via `aspect-ratio` media queries, mirroring the backdrop's own layer lists, and all tiled geometry should prefer `100%` of the inset box over `100vw` (the classic-scrollbar discrepancy already flagged in the docs).