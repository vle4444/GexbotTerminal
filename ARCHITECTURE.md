# Architecture

Market Terminal Gexbot is a desktop application that polls the [GEXBot](https://api.gexbot.com) API for options/gamma data, persists it locally to per-ticker SQLite databases, and renders interactive charts. This document describes how the pieces fit together.

This is a Go port of an earlier Python application; some naming and behaviours (e.g. `Tickers MM.DD.YYYY/` directories, ET-based date rollover at 8:30 AM) are preserved for compatibility.

## Stack

| Layer | Technology |
|---|---|
| Desktop shell | [Wails v3 alpha](https://github.com/wailsapp/wails) (WebView2 on Windows) |
| Backend | Go 1.25 |
| SQLite | [`modernc.org/sqlite`](https://modernc.org/sqlite) — pure Go (no CGO), so all allocations are visible to `pprof` |
| Frontend (main window) | Vanilla JS + [Chart.js](https://www.chartjs.org/) |
| Frontend (chart popups) | Vanilla JS + [Lightweight Charts](https://tradingview.github.io/lightweight-charts/) v5 |
| Settings | YAML at `<UserConfigDir>/market-terminal/config.yaml` |
| Profiling | `net/http/pprof` on `localhost:6060` |

## Process model

```
┌──────────────────────────────────────────────────────────────────┐
│ Single OS process (market-terminal.exe)                          │
│                                                                  │
│  ┌────────────────────────┐     ┌─────────────────────────────┐  │
│  │ Wails runtime          │     │ Asset server (embedded FS)  │  │
│  │ - main window          │◀────│ - frontend/* via go:embed   │  │
│  │ - chart windows (N)    │     │ - intercepts /api/* routes  │  │
│  └────────┬───────────────┘     └─────────────────────────────┘  │
│           │ JS bindings (Call.ByID)        ▲                     │
│           ▼                                │ HTTP                │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │ App (app.go) — Wails service                             │    │
│  │  ServiceStartup ─► spawns scheduler, health check,       │    │
│  │                    date rollover monitor                 │    │
│  │  ServiceShutdown ─► flushes DB, closes connections       │    │
│  └─────────┬──────────────────┬──────────────────┬──────────┘    │
│            │                  │                  │               │
│            ▼                  ▼                  ▼               │
│   ┌────────────────┐ ┌──────────────────┐ ┌─────────────────┐    │
│   │ scheduler/     │ │ coordinator/     │ │ database/       │    │
│   │ per-ticker     │ │ - data_collection│ │ - writer        │    │
│   │ goroutines     │ │ - query_planner  │ │ - loader        │    │
│   │                │ │ - write_queue    │ │ - connection    │    │
│   │ HIGH/MED/LOW   │ │ - health_check   │ │   pool          │    │
│   └────────────────┘ └────────┬─────────┘ └────────┬────────┘    │
│                               │                    │             │
│                               ▼                    ▼             │
│                        ┌─────────────┐    Tickers MM.DD.YYYY/    │
│                        │ api/        │     ├─ SPX.db             │
│                        │ - client    │     ├─ NDX.db (WAL)       │
│                        │ - query_sys │     └─ ...                │
│                        └──────┬──────┘                           │
└───────────────────────────────┼──────────────────────────────────┘
                                ▼
                          api.gexbot.com
```

There are **no separate processes**. Concurrency is goroutines on shared state guarded by `sync.RWMutex`. The pprof endpoint runs on a goroutine on `localhost:6060`.

## Components

### Backend (`/internal`)

| Package | Responsibility |
|---|---|
| [api](internal/api/README.md) | HTTP client to GEXBot, endpoint registry per subscription tier, parallel query executor with worker pool |
| [scheduler](internal/scheduler/README.md) | Per-ticker goroutines that decide *when* to fetch. Priority-based intervals (1s for visible charts, 6–30s for background). Adaptive rate-limit backoff |
| [coordinator](internal/coordinator/README.md) | Glues api+scheduler+database. Builds query plans, aggregates results, dispatches priority writes, monitors for date rollover at 8:30 AM ET, runs health checks |
| [database](internal/database/README.md) | Per-ticker SQLite files. Connection pool with idle timeout, WAL journaling, batched writes, BLOB-compressed profile arrays. `LoadChartData` skips `profiles_blob` to avoid 28 GB+ memory blowups |
| [config](internal/config/README.md) | YAML settings, ticker configs, JSON→YAML migration, ~50 named constants in `constants.go` |
| [charts](internal/charts/README.md) | In-memory tracker for which tickers currently have an open chart window (drives priority promotion) |
| [utils](internal/utils/README.md) | Per-run file logger, market-hours/timezone helpers (always ET via embedded `time/tzdata`) |

### Top-level Go files

- [main.go](main.go) — process entry. Loads settings, starts pprof, embeds `frontend/` via `go:embed`, wraps the asset handler to also serve `/api/*` HTTP routes, then `app.Run()`.
- [app.go](app.go) — the Wails service. Holds references to every subsystem and exposes ~25 methods to the frontend (see "Frontend ↔ Backend bridge" below).

### Frontend (`/frontend`)

See [frontend/README.md](frontend/README.md) for details. Two pages:

- `index.html` + `main.js` — the main window: ticker list, settings modal, first-run wizard, market status.
- `chart.html` — opened in a separate Wails window per ticker. Renders the lightweight-charts canvas. Chart-data is fetched over plain HTTP (`/api/chart-data/{ticker}/{date}?since=...`), not Wails RPC, so chart windows do not need the runtime to be ready.

## Frontend ↔ Backend bridge

Two transport mechanisms run side by side:

1. **Wails RPC bindings** (`frontend/bindings/market-terminal/app.js`). Auto-generated; calls `Call.ByID(<numeric>)` to invoke methods on the `App` struct (`GetSettings`, `SaveSettings`, `OpenChartWindow`, `CompleteSetup`, etc.). Used by the main window for everything that touches mutable state.
2. **Plain HTTP routes** mounted in `main.go` on the embedded asset server. Used by chart windows and as a fallback for the main window:
   - `GET  /api/market-date`
   - `GET  /api/market-hours-local`
   - `GET  /api/settings`
   - `GET  /api/available-dates`
   - `GET  /api/chart-data/{ticker}/{date}?since=<unix-seconds>`
   - `POST /api/frontend-log` — frontend funnels its own console output to the backend file logger
   - `GET  /api/frontend-test`

Both paths end up calling the same `App` methods.

## Data flow: a single poll

1. `scheduler.PerTickerScheduler` has one goroutine per enabled ticker. Each goroutine sleeps for the priority-derived interval, then checks `IsMarketOpen()` and rate-limit state.
2. When a ticker is "ready", `onTickerReady(ticker)` fires → `coordinator.ProcessTickerBatch([ticker])`.
3. The coordinator asks `SmartQueryPlanner` for the endpoint list (subscription-tier-filtered, plus chart-only filter when `CollectAllEndpoints=false`), then hands the plan to `api.QuerySystem.ExecuteQueryPlan` which fans out across `APIExecutorWorkers` (96) goroutines.
4. Each `api.Client.FetchEndpoint` call retries up to 3× on transient errors and parses 401/403/429 into typed errors.
5. Per-endpoint results are aggregated by ticker (`spot`, `zero_gamma`, `major_pos_vol`, profile arrays, …), then enqueued into `coordinator.PriorityWriteQueue`.
6. `database.DataWriter` batches writes and flushes by priority: HIGH (visible chart) within 100 ms, MEDIUM 1 s, LOW 5 s. Profile arrays are gzipped JSON in `profiles_blob`; scalars become dynamically-added columns.
7. Each batch goes to `Tickers MM.DD.YYYY/<TICKER>.db`, one SQLite file per ticker per trading day.

## Data flow: a chart fetch

1. User opens a chart → `App.OpenChartWindow(ticker, date)` creates a new Wails webview at `/chart.html?ticker=...&date=...`.
2. The page polls `GET /api/chart-data/{ticker}/{date}` for the initial load, then `?since=<lastTs>` for incremental updates.
3. Backend uses a **read-only** SQLite connection (`mode=ro`, `query_only=1`) and `LoadChartData` which selects only chart-needed columns — *never* `profiles_blob`.
4. `filterChartData` replaces `NaN`/`Inf` with `nil` and forward-fills gaps so the chart never shows vertical lines.
5. The chart tracker registers the ticker as displayed, which causes the scheduler to promote it to HIGH priority on the next cycle.

## Lifecycle

**Startup** (`main.go` → `App.ServiceStartup`):
1. Load `config.yaml` (or migrate `market_terminal_settings.json` if present).
2. Initialise file logger (per-run filename `logs/YYYY-MM-DD_HH-MM-SS.log`) if `enable_logging=true`.
3. Start pprof on `:6060` (best-effort).
4. Construct every subsystem in `NewApp()` — wiring is fully manual; there is no DI container.
5. After Wails fires `ServiceStartup`, create today's data directory, start the per-ticker scheduler, the health check, and the date-rollover monitor, then create the main window.

**Steady state**: scheduler goroutines drive everything; the main goroutine only services Wails events.

**Shutdown** (`App.ServiceShutdown`):
1. Set `shuttingDown=true` (a flag every subsystem checks).
2. Close every chart window first (avoids WebView2 cleanup races).
3. Stop health check, date rollover monitor, per-ticker scheduler.
4. Close `DataWriter` — this flushes all pending batches, runs `PRAGMA wal_checkpoint(TRUNCATE)`, then closes connections so `.db-wal`/`.db-shm` files don't leak.
5. Close `DataLoader` and `apiClient`.

## Concurrency contract

- Every subsystem owns a `sync.RWMutex` and never holds it across an external call.
- Shared state (`shuttingDown`, `enabledTickers`, `chartWindows`) lives on `App` and is accessed under `App`'s own mutexes.
- Callbacks passed *into* a subsystem (`getShuttingDown`, `getOpenCharts`, `debugPrint`) are the only way subsystems read upstream state; they never reach in directly.
- Goroutines started during construction have a paired `Stop()`/`Close()` that uses `chan struct{}` + `sync.WaitGroup` to drain cleanly.

## Notable behaviours

- **Market date rolls over at 8:30 AM ET**, not midnight. This matches the Python original and the directory naming. `utils.GetMarketDate()` is the single source of truth.
- **Weekend handling**: weekend dates collapse to the previous Friday (file paths, "Today" button, scheduler skips polling because `IsMarketOpen()` is false).
- **Memory profile**: `profiles_blob` columns hold gzipped option-strike arrays that can be tens of MB per row. Anything that doesn't *need* them must use `LoadChartData` / `LoadTickerData` rather than `LoadFromFile`.
- **Settings persistence is finicky** because the API key has to survive reload races. `SaveSettingsWithOptions(settings, saveAPIKey)` is the canonical write path; `app.go` reads back the file and asserts the key didn't get lost.
- **No CGO**. The whole binary statically links; `go build .` produces a self-contained `.exe`. Wails CLI (`wails3 dev`) is optional — only needed for hot reload — because the frontend is `go:embed`'ed.

## Where to look when…

| If you're working on… | Start here |
|---|---|
| Adding a new GEXBot endpoint | [internal/api/endpoints.go](internal/api/endpoints.go), then thread it through `GetEndpointsForTiers`/`GetEndpointTier` |
| Changing how often a ticker polls | [internal/scheduler/scheduler.go](internal/scheduler/scheduler.go) `CalculateInterval` |
| Adding a new column to charts | [internal/database/loader.go](internal/database/loader.go) `LoadChartData` (the column whitelist is explicit), then update [frontend/chart.html](frontend/chart.html) |
| Frontend → backend method | Add a method on `App` in [app.go](app.go); regenerate bindings (`wails3 generate bindings`) or call via `/api/*` |
| First-run wizard UI | [frontend/index.html](frontend/index.html) (`startup-wizard-modal`) + [frontend/main.js](frontend/main.js) + `App.CompleteSetup` |
| Settings schema | [internal/config/settings.go](internal/config/settings.go) `Settings` struct + [CONFIGURATION.md](CONFIGURATION.md) |
