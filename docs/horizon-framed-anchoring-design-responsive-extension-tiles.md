# Horizon-Framed Anchoring Design

This document specifies the replacement for the current bottom-pinned backdrop anchoring, under which the horizon's on-screen position is a function of viewport width only, `S` can never be visible, and no composition is art-directed. It sits alongside `docs/responsive-extension-tiles.md` and assumes its twin-overlay architecture and lockstep rule.

## Vocabulary

Terms used here — composition, photo-composition, tile list, regime, horizon datum, crinkly horizon, lockstep, seam allowance, scale policy, and the rest — are defined in the project glossary (`docs/glossary.md`), which is the canonical vocabulary. This document does not repeat definitions.

The one structural invariant that is *not* configuration: the horizon must stay confined to the anchor row (`C` + `E`), because the coverage masks' geometry depends on it.

## The two named fractions

All quantities are top-referenced fractions; no pixels anywhere. Mixed top/bottom conventions are deliberately avoided.

- **`viewport-horizon-target`** ($t$) — fraction of the *small-viewport* height, from the top of the layer box, at which the horizon datum is placed. Per-regime.
- **`photo-composition-horizon-offset`** ($o$) — fraction of the photo-composition's height, from its top edge, down to the horizon datum. Authored as a line in each composition definition (not derivable from aspect ratios; see Configuration architecture); for the base regime (photo-composition = `C` alone) it equals `C`'s own offset.

The datum does not parametrize the crinkly black/white boundary in the masks — that boundary cannot be parametrized. The datum *pins its registration*: placing the datum places the tiles, and the masks, sliced from the same geometry with the same placement, place the boundary automatically. The masks never consult the datum directly; lockstep does the work.

**Unit decision:** the target is `svh`-based. The twin-sync keyframe needs `dvh` for scroll-range consistency, but the horizon placement is a composition job and wants on-screen stability: an `svh` target holds the datum still while the iOS toolbar animates, and shares the reference frame of the existing `70svh` / `30svh` choreography. All three layer lists consume the same property, so the choice is made once. Requires an iOS hardware pass alongside the existing resize-rebind findings.

## The placement math

Inputs:

- Viewport width $W$, live height $H$, small-viewport height $H_{svh}$ (all layer boxes are `inset: 0` and track the live viewport).
- Per-regime: tile list, scale policy, and $t$.
- Per-backdrop tile facts: each tile's source aspect ratio, `C`'s horizon offset (fraction of `C`'s height from its top), seam size.

Scale: the scale policy determines the rendered photo-composition width $w$ (width-keyed: $w = W$; height-keyed variants per regime), and

$$h = w \cdot A \quad \text{where } A \text{ is the photo-composition's aspect ratio}$$

The one placement equation:

$$y_{top} = t \cdot H_{svh} - o \cdot h$$
$$y_{bot} = y_{top} + h$$

Each tile with source rect $(x_i, y_i, w_i, h_i)$ renders at $(x_{top} + s\,x_i,\; y_{top} + s\,y_i,\; s\,w_i,\; s\,h_i)$, where $s = w / P_w$ is the scale ratio and $(x_{top}, y_{top})$ the photo-composition's placement. Viewport edges clip; tiles are never sliced or sized to fit a viewport.

Derived regions:

- **Sky strip:** everything above the photo-composition — height $\max(0,\, y_{top})$, full box width, procedural white.
- **Black gap:** $\max(0,\, H - y_{bot})$ — the band below the photo-composition in regimes whose tile list ends above the viewport bottom. Per-regime: it exists in the horizontal regime (no `S`), and in the vertical regimes only if the viewport exceeds the composition. Uncovered by any mask, so no glyph paints there — coverage is exactly coextensive with painted backdrop, by design in every regime.
- **Seams:** the ~2px allowance applies only at internal joins between painted surfaces, in rendered pixels, identically across the three layer lists. Viewport edges clip for free.

## Coverage per regime (starting configuration, adjustable)

- **Phone (portrait):** sky fill + `C` + `S`. No `E`/`SE`: the viewport is no wider than the anchor.
- **Vertical tablet (portrait, wider):** sky fill + `C` + `E` + `S` + `SE`.
- **Horizontal (landscape):** sky fill + `C` + `E`, black below where the anchor ends.
- **Base:** `C` only, black beyond it wherever the viewport exceeds the anchor.

The land-fill fallback (a procedural layer below the composition, plus an opaque land-mask layer) is designed but **disabled**: implemented as an inert-but-present layer switched by a per-regime colour variable, so enabling it later is a one-line, reversible change per regime — provided the anchor's bottom band is visually uniform (the same move that made the sky fill seamless).

## Configuration architecture

Three layers, each authored facts appearing exactly once:

1. **Per-backdrop tile facts** (global): tile aspect ratios, `C`'s horizon offset, seam size. The only numbers updated on re-slice.
2. **Per-composition definitions** (written once each, under a prefix): the tile lists and geometry for the backdrop, sky mask, and land mask, composed from shared facts and shared derivations via `calc()`, **plus the authored photo-composition horizon offset**. Compositions, not regimes, pay the cost of enumerating layer lists.
3. **Per-regime blocks** (media queries): the horizon target, the scale policy, and the composition aliases — aspect, horizon offset, and the three layer lists — as one contiguous group of assignments, roughly ten lines per regime. Changing a regime's composition means repointing that alias group and nothing else.

**Derived, never measured:** composition *aspects* are computed from tile facts, so a re-slice propagates automatically:

- Stacked tiles (equal source width): $A = A_C + A_S$ (aspects sum).
- Side-by-side tiles (equal source height): $A = 1 / (1/A_C + 1/A_E)$ (reciprocal sum).

The **photo-composition horizon offset is not derivable this way** and is authored as an additional line in each composition definition. The correct expression depends on the arrangement (for a stacked composition the datum's distance from the top depends on `C`'s height; for a side-by-side composition the composition height equals `C`'s height and the offset is just `C`'s own; the tablet composition needs a third treatment again), and only the developer knows which arrangement a composition uses. The aspect derivations are safe because aspect is uniform across an arrangement; the offset is not. An authored offset must agree with the slice facts: if `E`'s horizon is mis-sliced relative to `C`'s, the error shows as a visible discontinuity at the join.

The consuming rules sit outside all media queries and consume the aliased variables (`background-*` on the backdrop, `mask-*` on both twins), so lockstep is structural: any value written more than once is a bug, not a configuration.

## Sample regime block (phone)

Numbers are placeholders; the structure is the deliverable.

```css
@media (orientation: portrait) and (max-width: 480px) {
  /* configuration only */
  --viewport-horizon-target: 0.5;
  --photo-comp-width:  100vw;                    /* scale policy */
  --photo-comp-aspect: var(--single-stack-aspect);
  --photo-comp-horizon-offset: var(--single-stack-horizon-offset);
  --photo-comp-height: calc(var(--photo-comp-width) * var(--photo-comp-aspect));
  --backdrop-images:   var(--single-stack-backdrop-images);
  --backdrop-sizes:    var(--single-stack-backdrop-sizes);
  --backdrop-positions: var(--single-stack-backdrop-positions);
  /* ...same aliasing for the two mask lists */
}
```

with the single-stack composition defined once:

```css
/* single-stack composition: C over S */
--single-stack-aspect: calc(var(--c-aspect) + var(--s-aspect));
--single-stack-horizon-offset: 0.373;   /* authored: stacked arrangement,
                                            developer-defined, not derived */

--single-stack-backdrop-images:
  linear-gradient(#fff 0 100%),          /* sky fill, sized to comp top */
  url("Background-C.jpeg"),
  url("Background-S.jpeg");
/* sizes and positions per tile, composed from --comp-y-top and tile facts,
   the +2px seam at the C/S join authored identically in all three lists */
```

and the placement computed once, shared by every regime:

```css
--comp-y-top: calc(var(--viewport-horizon-target) * 100svh
                  - var(--photo-composition-horizon-offset) * var(--photo-comp-height));
```

## Consequences and required changes

1. **The sky fill stops being a whole-box `background-color`.** Under bottom-pinning that was harmless; under framing it would paint the black gap white, reading as sky below the horizon. The fill becomes a sized layer (transparent below, white above, height $y_{top}$), with body black showing in the gap. The sky mask gains the matching procedural strip.
2. **Framing needs no new choreography, but the values get re-derived.** Where the boundary band sits determines when in the scroll each glyph's per-pixel colour handover happens; the `70svh` padding and `30svh` gap are re-tuned against the chosen targets on hardware, judged by where the band crosses the text.
3. **The `svh`/live split is intended behaviour:** the datum holds still under toolbar animation while the gap and strip heights, measured against the live box, absorb the toolbar delta. Verify on iOS alongside the resize rebind.
4. **Twin sync is untouched.** The clones' translate keyframe, the invisible-ink base, and the rebind script are orthogonal: placement moves backdrop and masks together, in lockstep by construction.

## Open items

- **Desktop width as a length.** Pure CSS has no box-width unit; `100vw` differs from the inset box under classic scrollbars, and percentage slots resolve against the box *height* for vertical sizing. Desktop regimes need either a `100vw` + scrollbar-gutter argument, or one measured custom property stamped by the existing rebind script.
- **Target values per regime.** Parameterized now, tuned on hardware (upper-third intuition for landscape, lower for portrait, final values chosen choreographically).
- **Regime boundaries.** The media-query breakpoints are configuration but not variables; adjacent blocks are independent overrides from base. Acceptable while each block is self-contained data.