# Frontend

The frontend is plain HTML/JS/CSS — no bundler, no React, no TypeScript. It is `go:embed`-ed into the binary by `main.go` and served by the Wails asset server.

## Pages

### `index.html` — main window

Loaded once at app start, sized to the saved `window_width`/`window_height`.

- Header bar: ticker list, market status indicator, date selector, "Today" button, settings cog.
- Startup wizard modal — shown when `App.CheckFirstRun()` returns `true`.
- Settings modal — full editor for `config.yaml`.
- Loading overlay covers everything until the wizard check finishes.

Renders Chart.js sparkline thumbnails inline (loaded from CDN).

### `chart.html` — per-ticker chart popup

Opened by the backend via `App.OpenChartWindow(ticker, date)`, which creates a new Wails webview at `/chart.html?ticker=...&date=...`. One window per ticker; opening the same ticker again closes the old window first.

- Renders the [Lightweight Charts](https://tradingview.github.io/lightweight-charts/) v5 canvas.
- Reads `?ticker` and `?date` from the URL.
- Polls `/api/chart-data/{ticker}/{date}` for full history, then `?since=<lastTs>` for incremental updates.
- The bundled `lightweight-charts.standalone.production.js` is what ships; `../lightweight-charts-src/` is the upstream source kept for reference and is not loaded at runtime.

### `test.html`

Manual smoke-test page. Not part of the user flow.

## JavaScript

| File | Purpose |
|---|---|
| `main.js` | Main-window controller. Loads Wails bindings, builds the ticker list, opens chart windows, drives the settings modal and wizard |
| `chart.html` (inline) | All chart logic — initial fetch, incremental fetch, crosshair, legend, plot toggling. Self-contained so chart windows don't depend on `main.js` |
| `wails-runtime-shim.js` | Stub layer that lets bindings work even if the Wails JS runtime hasn't injected yet. Imports route through here via the `<script type="importmap">` in `index.html` |
| `bindings/market-terminal/app.js` | **Auto-generated** by `wails3 generate bindings`. Each export wraps `Call.ByID(<numeric>)`. Do not hand-edit |
| `runtime.js` / `runtime-debug.js` | Wails-supplied runtime artifacts (production / debug builds) |

`styles.css` carries the global look (dark theme, modal styling, ticker list grid). `chart.html` keeps its own `<style>` block.

## Backend ↔ frontend bridge

Two transports run side-by-side. See [../ARCHITECTURE.md](../ARCHITECTURE.md#frontend--backend-bridge) for the full table.

- **Wails RPC bindings** — used by `main.js`. `import { GetSettings } from './bindings/market-terminal/app.js'` calls into the `App` Go struct.
- **HTTP `/api/*`** — used by `chart.html` and as a fallback. Same backend methods, different transport. Adding a new HTTP route requires editing both `main.go` (handler) and the page that calls it.

### Logging back to the backend

`main.js` defines `logToBackend(level, message)` that POSTs to `/api/frontend-log`. The backend writes it into the file logger with a `[frontend-<level>]` prefix. Use this for anything you want to see in `logs/<timestamp>.log` next to backend events; raw `console.log` only shows up in DevTools.

## Adding a new backend method

1. Add a method on `App` in [`../app.go`](../app.go) (must be exported, receiver `*App`).
2. Run `wails3 generate bindings` to regenerate `bindings/market-terminal/app.js`. Or, add a hand-written HTTP route in `main.go` if you want to avoid the bindings.
3. Import it: `import { MyMethod } from './bindings/market-terminal/app.js'`.

## Conventions

- All times displayed to the user use either ET or the user's local timezone, decided by `settings.use_market_time`. Never raw UTC.
- Color fields in settings are 6-character hex without `#`. The chart code adds the `#` when it applies them.
- Plot IDs (`spot`, `zero_gamma`, `major_pos_vol`, …) match the SQLite column names exactly. Don't rename one without the other.
