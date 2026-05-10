# Configuration

Settings are persisted as YAML in a single canonical location and loaded once at startup. This document describes that location, the settings schema, and the precedence rules.

## Where settings live

| OS | Path |
|---|---|
| Windows | `%AppData%\market-terminal\config.yaml` |
| macOS | `~/Library/Application Support/market-terminal/config.yaml` |
| Linux | `~/.config/market-terminal/config.yaml` |

Resolved by `os.UserConfigDir()` + `market-terminal/config.yaml` ([internal/config/settings.go](internal/config/settings.go) `GetConfigPath`). The path is *canonical* — even if you run the app from different working directories, it always reads/writes the same file. If a `config.yaml` is found next to the executable or in the cwd, it is migrated into the canonical path on first run and a warning is logged.

A legacy `market_terminal_settings.json` file (from the Python version) is auto-migrated to YAML by [internal/config/migration.go](internal/config/migration.go) the first time the new app starts.

## API key precedence

The API key is loaded with this precedence:

1. **`GEXBOT_API_KEY` environment variable** — preferred, never touched on disk.
2. **`api_key` field in `config.yaml`** — used if the env var is empty. Set automatically by the first-run wizard.

If the env var is set *and* differs from the file value, the env var wins and a `NOTE: Environment variable API key differs from config file` line is logged. Normal saves preserve whichever key is already in the file (frontend never has to round-trip the key); only the first-run wizard and explicit key changes cause `saveAPIKey=true` and rewrite the field.

Avoid committing `config.yaml` — `.gitignore` already excludes `*.yaml`/`*.yml` at the repo root, but `config.yaml` is in the user config dir anyway.

## Settings schema

Defined by the `Settings` struct in [internal/config/settings.go](internal/config/settings.go). Defaults come from `getDefaultSettings()`.

### API & subscription

| Key | Type | Default | Notes |
|---|---|---|---|
| `api_key` | string | `""` | Prefer the `GEXBOT_API_KEY` env var |
| `api_subscription_tiers` | `[]string` | `["classic"]` | Valid: `classic`, `state`, `orderflow`. Filters which endpoints are queried |
| `collect_all_endpoints` | bool | `false` | `false` = chart-needed endpoints only. `true` = everything the user's tiers permit (data hoarding) |

### Polling & data

| Key | Type | Default | Notes |
|---|---|---|---|
| `active_ticker_refresh_rate_ms` | int | `5000` | Legacy hint. Per-ticker `refresh_rate_ms` overrides; otherwise the priority-based scheduler decides |
| `data_collection_refresh_rate_ms` | int | `30000` | Legacy hint for non-charted tickers |
| `data_directory` | string | `"Tickers"` | Prefix for the `Tickers MM.DD.YYYY/` per-day folders |
| `trim_data_start_time` | string | `"09:33"` | ET. Reserved for future use |
| `trim_data_end_time` | string | `"16:00"` | ET. Reserved for future use |

### Tickers

| Key | Type | Notes |
|---|---|---|
| `ticker_configs` | `map[string]TickerConfig` | Per-ticker settings (see below). Authoritative source of the enabled-ticker set |
| `ticker_order` | `[]string` | Display order in the UI. Optional |

`TickerConfig` (see [internal/config/ticker_config.go](internal/config/ticker_config.go)):

```yaml
ticker_configs:
  SPX:
    display: true            # show in main window list
    collection_enabled: true # poll the API for this ticker
    priority: "1"            # "high"/"medium"/"low" or "0"/"1"/"2"
    refresh_rate_ms: 1000    # optional override; 0/null = use scheduler defaults
```

`collection_enabled: true` is what makes a ticker "enabled" — `getEnabledTickers()` filters on this single field.

### Time & display

| Key | Type | Default | Notes |
|---|---|---|---|
| `use_market_time` | bool | `false` | Show times in ET instead of local |
| `use_24_hour_time` | bool | `true` | `false` = `2:30 PM`; `true` = `14:30` |
| `chart_timezone` | string | `""` | Override timezone for chart x-axis |
| `hidden_plots` | `[]string` | `[]` | Plot IDs hidden by default on chart open |

### Crosshair, legend, price colors

`crosshair_color`, `crosshair_text_size`, `crosshair_text_placement`, `crosshair_background_opacity`, `crosshair_axis_markers_enabled`, `crosshair_axis_marker_side`, `show_crosshair`, `legend_opacity`, `legend_font_color`, `legend_font_size`, `legend_background_transparent`, `legend_background_color`, `price_axis_location`, `price_color`, `chart_colors` (`map[string]string`), `chart_zoom_filter_percent`, `auto_follow_buffer_percent`. All forwarded directly to the lightweight-charts renderer in [frontend/chart.html](frontend/chart.html).

### Filtering

| Key | Type | Default | Notes |
|---|---|---|---|
| `price_filter_threshold_futures_percent` | float | `3.0` | Reject ticks more than X% off last value (futures) |
| `price_filter_threshold_stocks_percent` | float | `7.0` | Same for stocks/indexes |

### Diagnostics

| Key | Type | Default | Notes |
|---|---|---|---|
| `enable_debug` | bool | `false` | Verbose `debugPrint` everywhere |
| `enable_logging` | bool | `true` | Write per-run log to `./logs/<timestamp>.log`. Console logging always on |
| `hide_console` | bool | `true` | Reserved (Wails handles console suppression) |
| `show_dialog_warnings` | bool | `true` | Modal alerts for non-fatal errors |
| `alert_display_timeout_ms` | int | `60000` | How long alert banners stay visible |

### Window state

| Key | Type | Notes |
|---|---|---|
| `window_width` | int | Persisted on resize. Min 600 |
| `window_height` | int | Persisted on resize. Min 400 |

### Misc

`alerts`, `profile_settings`, `classic`, `state`, `orderflow`, `charts`, `tickers` are typed as `interface{}` and mostly carry forward Python-era data the new code does not yet read. Safe to leave at defaults.

## Code constants vs settings

Tunables that should *not* change at runtime (worker counts, batch thresholds, cache TTLs, SQLite pragma sizes, …) live in [internal/config/constants.go](internal/config/constants.go), not in `config.yaml`. Touch them only when you know why. A few load-bearing ones:

| Constant | Default | What it controls |
|---|---|---|
| `APIExecutorWorkers` | 96 | Concurrent in-flight HTTP requests |
| `WriteExecutorWorkers` | 16 | Concurrent SQLite writers |
| `DBConnectionPoolMaxSize` | 20 | Max pooled SQLite handles |
| `MaxChartDataPoints` | 50 000 | Hard cap on rows pushed to a chart |
| `ChartDecimationThreshold` | 40 000 | Decimation kicks in past this |
| `FlushIntervalPriority0Ms` | 100 | Visible-chart flush interval |
| `MaxOverflowBufferEntries` | 10 000 | Per-ticker write overflow before back-pressure |
| `APIBaseURL` | `https://api.gexbot.com` | Endpoint root |

## First-run flow

1. App starts, `LoadSettings()` finds no `config.yaml`.
2. `App.CheckFirstRun()` returns `true` → frontend shows the wizard modal in [frontend/index.html](frontend/index.html).
3. User submits API key + selected tiers.
4. Frontend calls `App.CompleteSetup(apiKey, tiers, initialTickers)`.
5. Backend writes `config.yaml` with `saveAPIKey=true`, then reads it back and asserts the key round-tripped (this paranoia exists because of historical races where the key got blanked on reload).
6. Default ticker set enabled: `SPX, ES_SPX, SPY, QQQ, NDX, NQ_NDX, IWM, VIX`.

## Editing settings while the app is running

Settings flow through one funnel: `App.SaveSettings(*Settings)`. It:

1. Preserves the existing API key if the new struct has none.
2. Writes the YAML file.
3. Reloads from disk to detect drift.
4. Pushes the new settings into `apiClient`, `querySystem`, `scheduler`, `perTickerScheduler`, `coordinator`, and `queryPlanner`.
5. Diff-compares enabled tickers and starts/stops per-ticker goroutines accordingly.

You can edit `config.yaml` by hand while the app is closed; on next start it will be loaded. There is no live-reload watcher.
