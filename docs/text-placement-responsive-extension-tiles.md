# Text placement — anchor-tile boundary parameters

The text column's horizontal placement is developer-tuned against the
background photograph's content. Both boundaries are expressed the same
way: as a **fraction of the anchor tile C's horizontal extent**.

## Semantics

- `text-left-anchor-boundary`: the column's left edge, measured from C's left
  edge, in C-widths.
- `text-right-anchor-boundary`: the column's right edge, measured from C's left
  edge, in C-widths. **Values greater than 1.0 are legal and common**:
  the column then spans the C/E seam. There is no upper bound.
- `text-edge-inset`: the clamp margin. Each boundary is clamped so the
  column can never come closer to the viewport edge than this inset.
  A value that fits is honoured as authored; one that would spill off
  the edge is clamped. Viewport-edge placement is therefore not a
  separate mode: author a value at or beyond the edge and let the clamp
  apply.

Because there are no W tiles, C's left edge coincides with the viewport's
left edge in every composition, and C is present in every composition.
So a left-boundary value below 0.0 has no meaning, and the same authored
fraction points at the same image content in every regime: the photograph
is the coordinate system, not the viewport.

Note what 1.0 means per composition:

| Composition | C's rendered width | 1.0 is |
| --- | --- | --- |
| base, phone | 100vw | the right screen edge |
| row, grid | partial: C shares the viewport width with E (per slice-facts) | the C/E seam |

So a right boundary that stays inside the screen in base/phone may need
to exceed 1.0 to reach the same screen fraction in row/grid.

## No validation, no fallbacks

There is deliberately no legality test and no `var()` fallback in the
consuming rule. A typo or invalid value fails loudly (the declaration
becomes invalid and the column visibly misplaces itself) rather than
silently degrading to a default that makes the code appear to ignore
the authored values. Fix the value; do not expect the code to catch it.

The only silent-ish case is left >= right, which collapses the column to
zero width on screen — visible immediately while tuning on hardware.

## Worked examples

- Text in the right half of the anchor tile, not reaching the seam:
  left 0.5, right 0.95.
- Text spanning the seam in the horizontal (row) composition:
  left 0.7, right 1.2 (20% of C's width into E).
- Text pinned to the right viewport edge regardless of composition:
  right 1.5 (or any value past the edge); the clamp seats the column
  at the edge inset.
- **Deliberate edge placement uses the sentinel 1000.** Any value past the
  edge clamps identically, but 1000 is conventionally used so a future
  reader sees at a glance that the boundary is an intentional
  viewport-edge pin, not a leftover tuning value. The same applies
  symmetrically on the left: a left-boundary value at or below 0.0 pins
  the column against the left edge inset (though such values have no
  image meaning, since C's left edge is the viewport's left edge).

## Regime interaction

The boundaries are per-backdrop facts (authored once per image), not
per-regime values; regimes alias `--anchor-tile-width` (100vw where C
spans the width, `--row-c-w` where C shares it with E), and the
consuming rule multiplies. A regime override remains possible by
redefining the alias in that regime's Layer 3 block.
