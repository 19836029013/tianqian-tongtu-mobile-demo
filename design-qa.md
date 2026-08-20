# Design QA

## Comparison target

- Source visual truth: `C:\Users\CHJ19\Downloads\ChatGPT Image 2026年8月19日 19_36_51.png`.
- Final-state source asset: `assets/chapter-poster.png`, 941 × 1672 px.
- Interactive device screen: 393 × 852 CSS px; the 9:16 source canvas is centre-cropped only at the side edges to fit the physical 19.5:9 phone aperture.
- Intended state: Chapter 1 is entered from the overview, the user drags upward, and the progress reaches 100%.

## Evidence

- At 100%, the visible screen is the unmodified `chapter-poster.png` supplied by the user. Its SHA-256 exactly matches the source visual truth: `91E991927416392479A14DE6E14B6606E2E5B4BC601CD234E2080D6D611E74CB`.
- The entrance uses one generated blank old-paper sheet plus source-derived print layers for the headline, four archival cards, and timeline. These slices retain the original typography, ink, wear, and layout instead of substituting web cards.
- The map is a separately regenerated weapon-free layer (`chapter-map-print-layer-v2-no-rifle.png`), so no rifle pixel is baked into the map during motion.
- `chapter-rifle-seal-layer-v3.png` is a true RGBA layer with alpha extrema `(0,255)`; it is rendered as four clipped segments that follow the GSAP scroll progress and converge reversibly into one rifle.
- Local preview and all nine new layer assets return HTTP 200. Inline JavaScript passes `node --check`.

## Required fidelity surfaces

- Fonts and typography: the final state and every text-bearing entrance layer are taken from the supplied raster source; no web-font approximation is visible.
- Spacing and layout rhythm: all source-derived layers use the original 941 × 1672 coordinate system inside one shared poster canvas.
- Colors and visual tokens: warm aged paper, worn black ink, red seal, and black ornament come from the supplied source or the matching blank-paper sheet.
- Image quality and asset fidelity: final image is untouched. The rifle is the only generated motion-only visual and disappears before the original poster becomes fully visible.
- Copy and content: final source copy is unchanged; four transparent card regions become interactive only after the final poster settles.

## Findings

- [P2] Browser-rendered visual capture remains unavailable in this session.
  - Evidence: the local server responds correctly, but the available browser capture service cannot initialize its trusted RPC dependency.
  - Fix: capture the Chapter 1 screen at 393 × 852 after dragging to 100%, compare it directly with the source, then adjust only if the lateral crop clips a meaningful edge.

## Implementation checklist

- [x] Keep the original poster as the exact final screen.
- [x] Replace the detached CSS window/card layout with a single poster coordinate canvas.
- [x] Create and wire matching paper, headline, weapon-free map, four archive-card, four-part rifle/seal, and timeline layers.
- [x] Bind layer composition to reversible GSAP hand progress; no automatic chapter video is used.
- [x] Enable details only after the final poster settles.
- [x] Verify JavaScript, generated alpha, and served asset paths.
- [ ] Complete browser-rendered visual comparison at the target phone viewport.

final result: blocked
