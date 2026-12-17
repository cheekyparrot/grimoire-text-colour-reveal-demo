# Responsive extension tiles

A design for making the backdrop scene work across viewport aspect
ratios without cropping, distorting, or shipping an oversized canvas:
slice the original photograph into an anchor tile plus extension
tiles — pieces of the same scene, reassembled at whatever extent the
current aspect ratio needs.

- On a **wide (landscape) viewport**, the anchor is supplemented with
  a side tile to the right (the region under the text column).
- On a **tall (portrait) viewport**, the anchor is supplemented with a
  sky fill above and a tile below ("skirt"), since anchoring is now
  horizon-framed rather than bottom-pinned (see
  *Horizon-framed anchoring design*, `docs/anchoring.md`).

The photographic tiles are compass-named (`C` anchor, `E` right
flank, `S` skirt, `SE` corner) under the 3×3 scheme documented in the
tile-naming doc; `N`/`NE` are procedural sky and never sliced, and the
left column is reserved. Terms are defined in `docs/glossary.md`.

Extension tiles need not be photographic. A tile whose content is
flat — solid sky, uniform ground — is procedural: a
`background-color` or a `linear-gradient` layer costs nothing to
download or decode. The historical "sky box" (removed in `1b791ba`,
see `git log`) is the degenerate case: its gradient was a flat fill
whose only complexity came from being an image layer that required
geometry.

Related terms: the closest established analogues are **nine-slice
scaling** (a protected centre with edges that adapt to the container —
but by stretching a single asset rather than compositing several),
**set extension** in VFX, and **outpainting** in generative imagery.
"Skirt" (from 3D terrain) names the below-the-horizon tile.

## Why tiles instead of one extended asset

Baking the extension into the assets avoids all CSS complexity, but
on a portrait phone viewport (~390×844) a landscape image (say 3:2)
renders only ~260 CSS px tall: the strip to fill is more than twice
the image itself, and an adequate baked extension roughly triples the
canvas area. Flat regions compress to almost nothing on the wire —
tens of KB against a ~1 MB backdrop — but the costs that scale with
pixels do not:

- **Decode work** scales with pixels, not bytes: a mostly-flat
  4032×9000 bitmap costs roughly 3× the decode of the scene alone.
- **Texture memory** scales the same way once rasterized
  (~49 MB → ~145 MB at 4 bytes/px before browser downsampling), held
  permanently by a fixed backdrop, on a mobile GPU.

A procedural layer avoids both entirely: zero bytes, negligible
decode, a tiny composited strip. Photographic tiles are only worth
their cost where the scene detail must visibly continue.

## The lockstep rule

Every backdrop layer must be mirrored in **both** coverage masks with
identical geometry, in every regime. The masks' only job is to align
the colour-switch boundary (the horizon) with the scene; any layer
that exists in one of the three elements (`.background`,
`.twin-overlay.sky`, `.twin-overlay.land`) and not the others breaks
that alignment. What that means per tile:

- **A tile that crosses the horizon** (e.g. a side tile containing
  both sky and field) needs real coverage-mask twins: three art
  assets per tile, horizon-accurate.
- **A tile entirely on one side of the horizon** needs no mask file.
  A below-horizon ground tile is all "land": the land mask gets a
  procedural opaque layer sized like the tile; the sky mask gets
  nothing, because uncovered mask area is already masked out. Same in
  reverse for a sky-side tile.
- **The sky fill** is fully procedural, but under horizon-framed
  anchoring it is no longer a whole-box `background-color`: the
  region below the photo-composition is an intentional black gap, so
  a whole-box fill would paint the gap white. The sky fill is a sized
  strip from the viewport top down to the photo-composition's top
  (plus the seam allowance), mirrored by one procedural opaque layer
  in the sky mask with the same geometry. Zero files. (The current
  shipped code still uses the whole-box `background-color: #fff` on
  `.background`; the sized strip lands with the anchoring change.)

So the expected file-count explosion does not happen: real
coverage-twin assets are confined to horizon-crossing tiles (`C` and
`E`).

Coverage-mask transparency caveat: a procedural underlayer shows
through anywhere the layers above it are translucent, so the anchor and
any photographic tiles must be opaque where they overlap a procedural
fill.

Lockstep is structural, not hand-enforced: the geometry is declared
once as CSS custom properties and consumed by all three elements via
per-regime alias groups, so a value written more than once is a bug
rather than a configuration (see the configuration architecture in
`docs/anchoring.md`).

## Costs

1. **Seams.** Every internal join is a potential hairline at
   fractional device pixel ratios (2×/3× rounding) and an
   art-direction problem: a photographic continuation must match the
   anchor's edge, and repeated or mirrored tiles read as visible
   symmetry. Budget a ~2px overlap at each join (the historical sky
   box used `+ 2px` for exactly this), consistently across all three
   layer lists.
2. **Per-regime configuration.** Loading tiles per aspect-ratio
   regime means `aspect-ratio` media queries switching whole
   `background-image` / `mask-image` / size / position lists. The
   configuration is layered so this stays cheap: per-backdrop tile
   facts (global) → per-composition definitions (written once) →
   per-regime blocks containing only the horizon target, scale
   policy, and a contiguous alias group selecting a composition
   (see `docs/anchoring.md`). Regime blocks are pure assignments.
3. **`100vw` vs the fixed boxes.** On desktop with classic scrollbars,
   `100vw` is wider than the `inset: 0` box the layers actually paint
   in. Today the three layers are consistently offset together, but
   per-tile `calc()` positions computed against those boxes will
   surface the discrepancy. Prefer `100%` of the inset box over
   `100vw` for tiled geometry. (The desktop case remains an open
   question: CSS has no live box-width length, so the fix is either
   `100vw` plus a scrollbar-gutter allowance or one measured custom
   property from the rebind script.)
4. **Viewport units must be live.** Any strip-sized layer must use
   `dvh` (or the inset box itself), never `100vh`: `vh` pins to the
   large viewport on iOS while the fixed boxes track the live one —
   the desync `index.html`'s comments already document in two places.
   The one `svh`-based quantity is the horizon target, chosen
   deliberately for on-screen stability under the iOS toolbar
   animation (`docs/anchoring.md`).

## Anchoring: settled

The lower tile (`S`) question is resolved: anchoring is
horizon-framed (`docs/anchoring.md`), so the skirt is part of the
phone and vertical-tablet compositions, and the tall-viewport case
is a sky strip above plus skirt below rather than a sky fill alone.
The consequence flagged when this was deferred — the reveal
choreography (`70svh` padding, `30svh` first-paragraph gap) needs
review per regime once the horizon moves relative to the fold — is
carried as an open item in the anchoring doc.