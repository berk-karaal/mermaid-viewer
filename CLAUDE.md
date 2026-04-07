# mermaid-viewer

A self-contained, single-file local Mermaid diagram viewer. No build step, no backend, no telemetry. Open `mermaid-viewer.html` directly in a browser.

## Architecture

Everything lives in one file: `mermaid-viewer.html`

- **Rendering**: Mermaid 11 loaded as an ES module from jsDelivr CDN (`cdn.jsdelivr.net`). The diagram source never leaves the browser.
- **Layout**: CSS Grid — 48px topbar + split panels (resizable editor | canvas).
- **Pan/zoom**: Pure vanilla JS — `transform: translate() scale()` on `#diagram-wrap`. No canvas element.
- **Export**: SVG serialized directly from the DOM; PNG via an off-screen `<canvas>` element.
- **Fonts**: JetBrains Mono (editor, diagram labels) + Syne (UI chrome) via Google Fonts.

## Key DOM IDs

| ID | Role |
|----|------|
| `#editor` | `<textarea>` holding Mermaid source |
| `#diagram-wrap` | Transform target; holds rendered `<svg>` |
| `#canvas-panel` | Pan/zoom event surface |
| `#panels` | Grid container; `.fullscreen` class hides editor |
| `#status` | Status bar text; classes `ok` / `error` |
| `#zoom-level` | Zoom percentage display |

## State (globals)

```
scale, offsetX, offsetY  — current viewport transform
isDragging               — mouse drag in progress
mermaidReady             — mermaid ESM loaded flag
renderCounter            — increments per render to produce unique SVG IDs
hasContent               — whether a diagram has been rendered
```

## Mermaid integration

Mermaid is initialized once with `startOnLoad: false` and a custom dark theme. Each render call uses `mermaid.render(id, src)` where `id` must be unique across renders — handled by `renderCounter`. The returned `{ svg }` string is injected via `innerHTML`.

```js
const { svg } = await window.mermaidLib.render('mermaid-' + (++renderCounter), src);
wrap.innerHTML = svg;
```

## Adding features

- **New keyboard shortcut**: add a `case` in the `keydown` listener at the bottom of the `<script>` block (guard with `if (e.target === editor) return`).
- **New export format**: follow the `exportSVG` / `exportPNG` pattern — get the `<svg>` from `wrap`, serialize, use `downloadBlob`.
- **Theme toggle**: swap `mermaid.initialize` `theme` value and re-render. CSS vars are in `:root`.
- **Auto-render on type**: debounce `editor.addEventListener('input', ...)` calling `renderDiagram()`.
- **Local persistence**: `localStorage.setItem('diagram', editor.value)` on render; restore on load.

## Privacy

Outbound network requests:
- `cdn.jsdelivr.net` — mermaid.js (one-time load, cacheable)
- `fonts.googleapis.com` / `fonts.gstatic.com` — JetBrains Mono + Syne (one-time load)

**Diagram source is never transmitted anywhere.** To make it fully offline, bundle mermaid.js and fonts locally and remove the `@import` / CDN script.

## Constraints

- No build toolchain — keep it a single `.html` file.
- No external state, no cookies, no analytics.
- Mermaid SVG IDs must be unique per render session to avoid DOM collisions.
- `gesturechange` (Safari pinch) and `wheel` listeners use `{ passive: false }` — required for `preventDefault()` to suppress browser scroll/zoom.
