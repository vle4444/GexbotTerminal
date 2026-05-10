# Utils Package

Shared helpers that don't belong to any single subsystem.

## Files

### `logger.go`

Per-run file logger. `InitLogger(dir)` is called once from `main.go`; afterwards any package can call `utils.Logf(format, ...)` and the message goes to both stdout and `<dir>/<timestamp>.log`.

- One log file per process run (`2006-01-02_15-04-05.log`). No rotation during runtime.
- Log writer is a `MultiWriter(os.Stdout, file)` — closing one doesn't take down the other.
- Falls back to console-only if the log file is closed (e.g. during shutdown).
- All package methods are mutex-guarded; safe to call from any goroutine.

The frontend's HTTP `/api/frontend-log` handler also funnels into this logger with a `[frontend-<level>]` prefix, so backend and frontend events appear interleaved in the same file.

### `market_hours.go`

Single source of truth for market time. Every component that needs "is market open?" or "what date is the market on right now?" calls in here — never `time.Now()` directly.

Key helpers:

| Function | Returns |
|---|---|
| `NowMarketTime()` | `time.Now()` in `America/New_York` |
| `IsMarketOpen()` | `true` only Mon–Fri, 09:30–16:00 ET |
| `MarketOpenCloseTimes(date)` | (open, close) for a given ET date |
| `GetMarketDate()` | **Today's** market date — but rolls over at **08:30 AM ET**, not midnight. Before 08:30 returns yesterday |
| `GetMarketDateForDate(d)` | Normalises any date: weekend → previous Friday, before 08:30 ET → previous day |
| `GetLastTradingDay(d)` | Saturday → Friday, Sunday → Friday, otherwise unchanged |
| `IsAfterHours()` | True outside 09:25–16:05 ET or on weekends |
| `IsWeekend(d)` | Saturday or Sunday |
| `ParseDateInET(s)` | Parses `YYYY-MM-DD` *as ET*, not UTC |

The 08:30 ET rollover matches the Python original and the `Tickers MM.DD.YYYY/` directory naming. Don't move it.

The package depends on `_ "time/tzdata"` being imported in `main.go` so the IANA database is embedded — without it Windows builds would fall back to UTC and silently break market-hour calculations. The `init()` here logs a `WARNING: Failed to load America/New_York timezone` if that ever happens.
