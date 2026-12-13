# The Mesmerize Lab

Six self-contained frontend experiments — imaginary businesses, real craft. Each is a **single HTML file** with inline CSS and JS, no build step, no frameworks.

Built as a creative exercise using the [frontend-agent-library](https://github.com/architgore050/frontend-agent-library) design knowledge base as the guide: motion hierarchy (one hero moment per page, few supporting, quiet micro-layer), honest scroll (the user's hand is the timeline, never hijacked), named material metaphors, and `prefers-reduced-motion` static stories on every page.

| # | File | Business (imaginary) | Style | Signature |
| --- | --- | --- | --- | --- |
| 01 | `01-halcyon.html` | Halcyon Pictures — arthouse film studio | Cinematic | Letterbox bars part, CSS dusk world, film grain, pointer-parallax ridges |
| 02 | `02-vesper.html` | Maison Vesper — Paris fragrance house | Editorial, photographic | AI-generated campaign photos embedded as base64; serif italic hero |
| 03 | `03-aether.html` | AETHER — spatial audio hardware | WebGL / immersive | Live Three.js particle orb, pointer + scroll reactive, CSS fallback |
| 04 | `04-lumen.html` | Lumen — wind-down sleep app | Pure color play | Drifting blurred color field + live palette switcher (4 themes) |
| 05 | `05-meridian.html` | Meridian Instruments — telescopes since 1911 | Scroll story | Sticky-pinned 4-stage assembly scrubbed bidirectionally by scroll |
| 06 | `06-volt-kiosk.html` | Volt Kiosk — arcade café & record bar | Neo-brutalist | Hard borders, offset shadows, snap-ins, click starbursts |

Start at [`00-index.html`](00-index.html) — the gallery.

## Craft notes

- **Compositor-only animation** — everything animates `transform` / `opacity`; no layout thrash.
- **Honest scroll** — no wheel-jacking anywhere; the one scrubbed scene (05) maps scroll position bidirectionally and is escapable in one flick.
- **Accessibility** — every page carries a `prefers-reduced-motion` static story; 03/04/05/06 include explicit motion pause controls; `:focus-visible` styles are themed per site.
- **Degradation** — WebGL page falls back to a CSS-art scene; scroll story renders a complete static layout without JS; fonts come from Google Fonts with system fallbacks.
- **Self-containment** — no dependencies except Three.js (03, CDN module) and fonts; 02's photography is base64-embedded (~190 KB of JPEG).

*An agent's creative exercise, December 2026.*
