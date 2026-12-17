# Project Glossary

The canonical vocabulary for the Grimoire scrolling-text demo. Entries so far pertain to the horizon-framed anchoring and responsive tiling design; the glossary is expected to grow to cover the whole project.

- **Alias group** — the contiguous set of assignments in a regime block that selects a composition: the aspect, horizon offset, and layer-list aliases.
- **Black gap** — the band below the photo-composition, uncovered by any mask, where the body's black shows. Per-regime: present in the horizontal regime (no skirt tiles) and in vertical regimes only when the viewport exceeds the composition.
- **Composition** — the complete backdrop a regime paints: photographic tiles plus procedural fills and gaps, as one assembled whole, including uncovered black regions.
- **Complementary coverage masks** — the pair of mask images (sky and land) whose opaque regions exactly cover the backdrop's sky and land regions respectively; applied to the twin overlays, they determine which twin's text colour is visible at each pixel.
- **Crinkly horizon** — the actual boundary between the complementary mask regions, which is ragged and admits no parametrization by a number. A glyph's colour handover is a per-pixel crossing of this boundary, gradual, not a state change at a line.
- **Horizon datum** — a single row of the source image that pins the registration of the horizon. It does not parametrize the horizon; placing the datum places the tiles, and the masks place the boundary through their shared geometry.
- **Land-fill fallback** — a procedural layer below the composition plus a matching opaque land-mask layer; designed but disabled, switchable by a per-regime colour variable.
- **Lockstep** — the invariant that the backdrop and both twin masks share identical geometry; maintained by having all three consume the same variables.
- **Photo-composition** — the photographic portion of the composition, treated as a virtual `C` (virtual anchor) for all placement math; its dimensions dictate everything else.
- **`photo-composition-horizon-offset`** ($o$) — fraction of the photo-composition's height, from its top edge, down to the horizon datum. Authored per composition; not derivable from aspect ratios.
- **Regime** — a named viewport class (aspect-ratio category) mapping to a tile list, a scale policy, and a horizon target.
- **Scale policy** — the per-regime choice of how the photo-composition is scaled (width-keyed or height-keyed), determining its rendered size.
- **Scroll-driven twin overlays** — the core technique: two identical stacked copies of the text, each in one of the complementary text colours, scroll-synced with the content; the complementary coverage masks applied to them switch the visible colour as the backdrop's regions cross each glyph.
- **Seam allowance** — the ~2px rendered-pixel overlap at internal joins between painted surfaces, authored identically in all three layer lists.
- **Sky strip** — the procedural white fill covering everything above the photo-composition.
- **Tile list** — the photographic tiles a regime loads; per-regime configuration.
- **Tile names** — `C` (anchor), `E` (right extension), `S` (skirt below `C`), `SE` (skirt extension); the sky above is a procedural fill, not a file.
- **`viewport-horizon-target`** ($t$) — fraction of the small-viewport height (`svh`), from the top of the layer box, at which the horizon datum is placed. Per-regime.
- **Virtual `C`** — the treatment of the photo-composition as a single enlarged anchor for placement math.

## Conventions

- All fractional quantities are top-referenced; mixed top/bottom measurement conventions are banned.
- Symbols: bare letters ($t$, $o$) for configuration inputs; subscripted ($y_{top}$, $y_{bot}$) or lower-case ($h$, $w$, $s$) for derived geometry. The CSS custom properties are the real names.
- Compositions are named for their geometry (single stack, single row, full grid); regimes are named for their device class (phone, vertical tablet, horizontal, base).