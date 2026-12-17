# Text Colour Reveal Demo

A small demo of a CSS **text colour reveal** technique: paragraphs scroll up a page with a fixed landscape backdrop, flipping from the land-side colour to the sky-side colour as they cross the horizon — per pixel, following the horizon's actual ragged silhouette. The only JavaScript is a few lines at page load; the browser's scroll-driven animations do all the syncing. No blend modes, no scroll listeners.

Safari/iOS 26 added CSS scroll-driven animations, in particular the `animation-timeline` property (2023 for Edge and Chrome) making this CSS-only technique possible. (JavaScript is used to sync text across twin layers, but that's ancillary.) It's pretty new tooling and not fully supported. Pure fallback on Firefox.

The technique works responsively: the backdrop is sliced into **extension tiles** and placed by **horizon-framed anchoring** across four viewport regimes, and the text column's placement is derived from the same configuration (see below). This demo has seen limited testing (passing) on desktop Safari and Chrome, iOS 26, simulated iOS 26, and simulated Android.

Serve the directory over HTTP and open the page from `http://localhost:8000`:

```sh
python3 -m http.server 8000
```

or host it anywhere static (it works as a [GitHub Pages](https://pages.github.com/) site as-is).

**Do not open `index.html` directly via `file://`** — the page will be blank. `mask-image: url()` is a CORS-mode resource load, and a `file://` page has an opaque origin, so every browser (Safari, Chrome, Firefox) silently blocks the mask images; a blocked mask masks the whole overlay out — and with both overlays gone, the invisible-ink base is all that remains, so nothing is visible at all. Gradients are unaffected (they are not resources), which is why this can masquerade as a Safari-only bug. The old `background-clip: text` demo did not have this constraint: background images are not CORS-checked. Serving over HTTP is load-bearing, not a convenience.

## The four-layer structure

The effect is built from four layers, the mask-bearing three pixel-aligned with each other:

1. **The backdrop** — a fixed, full-viewport `.background` div painting the regime's **photo-composition** (a set of sliced tiles, plus a sized white sky strip above them) behind everything, with `z-index: -1` so it stays beneath the unpositioned content.
2. **The base copy** — `.content`, scrolling normally. While it is the fallback (no JS, no scroll-driven animations) it paints the land-side colour (`#FFFAD8`); once the twins are live it becomes **invisible ink** — still carrying layout (the document height the sync math depends on), selection, and screen-reader text, but painting nothing.
3. **The sky twin** — `.twin-overlay.sky`, a `position: fixed`, `inset: 0` overlay containing a JavaScript clone of `.content` in the sky-side colour (`#925006`, brown against the bright sky), painted through the sky **coverage masks**: alpha masks opaque over the sky.
4. **The land twin** — `.twin-overlay.land`, the same arrangement in the land-side colour, painted through the land coverage masks, opaque over the land.

The two masks are exact complements — their alpha channels sum to 1.0 at every pixel — so each colour of text is confined to its own side of the horizon and no copy can ever paint the wrong colour in the wrong region. That confinement is the point: the twins no longer need frame-exact glyph coverage to look right. Scrolling pans the text up the viewport; an `animation-timeline: scroll(root)` keyframe animation translates both clones by the same amount, so they stay in lockstep with zero per-frame code.

## Responsive design: tiles, anchoring, regimes

The backdrop is no longer one image bottom-pinned to the viewport. The original photograph is sliced into an **anchor tile `C`** plus **extension tiles** (`E` east, `S` south, `SE` southeast; there are no `W` tiles, so `C` always sits at the left edge), each with matching sky/land coverage masks (see [`docs/responsive-extension-tiles.md`](docs/responsive-extension-tiles.md) and [`docs/compass-tile-naming-scheme-responsive-extension-tiles.md`](docs/compass-tile-naming-scheme-responsive-extension-tiles.md)).

**Horizon-framed anchoring** (full spec: [`docs/horizon-framed-anchoring-design-responsive-extension-tiles.md`](docs/horizon-framed-anchoring-design-responsive-extension-tiles.md)) pins the horizon — a single source row — at `viewport-horizon-target × 100svh` from the top of the viewport. The photo-composition's top edge is then derived from that pinned position, and the backdrop and both masks move together in lockstep: the same custom properties drive all three, so a value written twice is a bug by construction. A sized white sky strip covers the space above the photo-composition; below it the body's black background shows through intentionally, and no text paints there — region confinement means no text ever floats over a backdrop-less band.

Configuration is layered:

- **Layer 1 — per-backdrop tile facts**: aspects, the anchor tile's horizon offset, seam size, and the text placement boundaries, from `sliced/slice-facts.json`. Authored once per image.
- **Layer 2 — per-composition definitions**: base (C alone), single-stack (C over S), row (C + E), and full grid (C + E over S + SE), each with its backdrop and mask layer lists.
- **Layer 3 — per-regime blocks**: media queries aliasing compositions and tuning values. Four regimes: base, phone, vertical-tablet, and horizontal (landscape), distinguished by orientation and width.

A dev-only regime badge (fixed top-left) displays the active regime's name via the same aliases the media queries set, so it can only ever agree with the active media query. It is kept deliberately: this is a demo, and seeing the regime while resizing is the point.

## Text placement

The text column's placement is configuration, not layout hardcoding (full documentation: [`docs/text-placement-responsive-extension-tiles.md`](docs/text-placement-responsive-extension-tiles.md)):

- **Vertical**: the first paragraph starts just below the horizon. The top padding is derived as `viewport-horizon-target × 100svh` plus a small per-regime clearance knob, so the start tracks the anchored horizon in every regime.
- **Horizontal**: both column boundaries are authored as **fractions** **of the anchor tile's horizontal extent** (`--text-left-anchor-boundary`, `--text-right-anchor-boundary`), so the same value points at the same image content in every regime — the photograph is the coordinate system. Values past 1.0 span the C/E seam; the sentinel 1000 pins a side to the viewport edge. Each side is clamped to an edge inset, so a column can never spill off-screen.
- Deliberately **no validation and no fallbacks**: a bad authored value fails loudly rather than silently degrading.

## Key CSS

```css
.twin-overlay {
  position: fixed;
  inset: 0;
  overflow: hidden;
  mask-repeat: no-repeat;
}
.twin-overlay.sky {
  mask-image: var(--sky-mask-images);
  mask-size: var(--sky-mask-sizes);
  mask-position: var(--sky-mask-positions);
}
.twin-overlay.land {
  mask-image: var(--land-mask-images);
  mask-size: var(--land-mask-sizes);
  mask-position: var(--land-mask-positions);
}
.twin-overlay .content {
  animation: twin-scroll linear both;
  animation-timeline: scroll(root);
}
@supports (animation-timeline: scroll()) {
  .twins .content p { color: transparent; }
}
@keyframes twin-scroll {
  to { transform: translateY(calc(-100% + 100dvh)); }
}
```

The end keyframe is what makes the sync measurement-free: the clone stack's height equals the document's scroll height, so translating it by `-100% + 100dvh` at the end of the scroll range scrolls it by exactly the amount the page itself has scrolled. The `@supports` rule turns the in-flow base into invisible ink, but only while scroll-driven animations exist — and only when the script's `twins` class says the clones were built, so every failure path keeps the visible fallback. The mask geometry variables are the same ones the backdrop consumes, which is what keeps the masks pixel-aligned with the tiles in every regime.

## The tiny JS clone

```js
if (CSS.supports('animation-timeline', 'scroll()')) {
  const base = document.querySelector('.content');
  for (const overlay of document.querySelectorAll('.twin-overlay')) {
    const twin = base.cloneNode(true);
    twin.setAttribute('aria-hidden', 'true');
    overlay.appendChild(twin);
  }
  document.documentElement.classList.add('twins');
}

// WebKit captures the scroll timeline's range and the transform's
// percentage base when the animation binds, and does not re-read them
// after a resize — so re-bind each clone once the window settles.
let rebind;
addEventListener('resize', () => {
  clearTimeout(rebind);
  rebind = setTimeout(() => {
    for (const twin of document.querySelectorAll('.twin-overlay .content')) {
      twin.style.animationName = 'none';
      void twin.offsetWidth;
      twin.style.animationName = '';
    }
  }, 150);
});
```

It runs once at page load, plus a one-shot re-bind per clone whenever the window is resized (see the findings bullet below). Everything is gated on the feature test: the clones are built only if scroll-driven animations exist, and the `twins` class — which turns the base into invisible ink — is added last, so any failure above leaves the visible base as the fallback. The clones inherit the same stylesheet and lay out against the same viewport width (the overlays are `inset: 0`), so line breaks come out identical to the original. The overlays are `pointer-events: none; user-select: none` so selection and clicks only ever hit the base copy, and the twins carry `aria-hidden` so screen readers do not read the text twice.

Without JavaScript there are no clones, no overlay content — the page is just the base text in a single colour.

## Details worth knowing

- **iOS Safari works here, by construction.** The technique never touches `background-attachment: fixed` combined with `background-clip: text` — the one intersection WebKit refuses to paint (see [`docs/ios-safari-fixed-attachment.md`](docs/ios-safari-fixed-attachment.md) for the original diagnosis). The backdrop is `position: fixed` and the twin is clipped by `mask-image`, both of which iOS honours.
- **Support window.** The reveal needs scroll-driven animations (Safari 26 / iOS 26+, Chrome/Edge 115+). Browsers without it — and browsers without JavaScript — keep the static base colour: `@supports not (animation-timeline: scroll())` hides the overlays so stationary twins never sit over the wrong text. The feature test is a real one, unlike `background-attachment` on iOS, where parse success and behavior diverge.
- **The lockstep sync no longer has to be frame-exact.** Earlier versions needed the brown twin to cover the cream base glyph-for-glyph every frame, and any per-frame divergence flashed cream glyph edges through the brown mid-scroll. The complementary masks remove that requirement structurally: no copy paints outside its own region, so divergence between the twins can only show as a brief vertical tear where a glyph straddles the horizon, never as the wrong colour in the wrong region. What still needs care, measured on Safari 26.6: WebKit captures the scroll timeline's range and the transform's percentage base when an animation binds and never re-reads them, so a window resize permanently desyncs the twins until each animation is re-bound — hence the resize handler in the script above, which re-binds both. `will-change: transform` gives each clone its own composited layer so the twins' frame updates commit together. If the text ever becomes dynamic (CMS, client-side rendering), re-clone on mutation or font load.
- **Selection and semantics live on the invisible base.** The twins are `aria-hidden` and unselectable (`pointer-events: none; user-select: none`), so reading and copy/paste are carried by the in-flow copy whose glyphs are transparent — selecting it paints the highlight on invisible text, but selects and copies correctly.
- The negative `z-index` on `.background` is load-bearing: `.content` is unpositioned, so without it the positioned backdrop div would paint on top of the paragraphs and the text would vanish.
- The first paragraph gets a viewport-based bottom margin (`30svh`) so the second always starts below the fold, no matter how the first wraps.
- **Viewport-anchored geometry must measure the live viewport, never** **`vh`.** On iOS, the URL bar expands and collapses the viewport that the scroll timeline's range and fixed boxes measure against, while `100vh` stays pinned to the large viewport height. Two `vh`-based measurements broke before this rule was established: the backdrop's `height: 100vh` anchored its image below the visible bottom, out of step with the mask at the top of the scroll; and the twin's end keyframe (`-100% + 100vh`) travelled a large-viewport distance across a live-viewport timeline range, desyncing the two copies in proportion to scroll depth. Both are fixed by the live measure — `inset: 0` for the backdrop's box, `100dvh` in the keyframe — and the anchoring target and content's paddings use `svh`, so the document height the clone mirrors stays stable across toolbar states.
- **Beyond the masks' coverage, text vanishes — by design.** The page falls back to `body`'s black background below the photo-composition (the intentional black gap), and nothing paints outside the masks' coverage. Region confinement means no text ever floats over a backdrop-less band.
- **Regime boundaries are width-and-orientation media queries**; the phone and vertical-tablet cut-offs overlap in a narrow band where the vertical-tablet block wins by source order. The badge shows which regime is active while resizing.

## History

This demo evolved from an earlier `mix-blend-mode` experiment, then a `background-clip: text` mask-image approach (invisible text on iOS Safari), then **fixed-mask twin text** from [`docs/technique-alternatives.md`](docs/technique-alternatives.md): the mask repurposed as the clip of a fixed twin-text overlay, with the old `Text-Color-Mask.png` colour mask as the source asset for the coverage mask's silhouette. The complementary-mask refinement — one twin per side of the horizon, each confined by an exact-complement coverage mask, with the in-flow base as invisible ink — came out of the frame-timing glitches of the single-twin version: confinement removed the frame-exactness requirement the glitches fed on. The responsive extension-tiles work (slicing, horizon-framed anchoring, regimes, and anchor-tile text placement) then made the technique work across viewport classes instead of one fixed composition.