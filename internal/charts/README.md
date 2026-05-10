# Charts Package

A small in-memory tracker that knows which tickers currently have an open chart window.

## What it's for

The scheduler uses three priority tiers — HIGH (1 s polling), MEDIUM (6–15 s), LOW (16–30 s). Promotion to HIGH is based on whether a chart window is open for that ticker. `ChartTracker` is the lookup table.

`App.OpenChartWindow(ticker, ...)` calls `RegisterTicker(ticker)` and `App.UnregisterTickerDisplay(ticker)` removes it. The scheduler reads the set via the `getOpenCharts` callback wired up in `app.go::NewApp()`.

## API

```go
ct := charts.NewChartTracker()

ct.RegisterTicker("SPX")
ct.IsTickerDisplayed("SPX")     // true
ct.GetDisplayedTickers()        // []string{"SPX"}
ct.GetDisplayedTickerCount()    // 1
ct.UnregisterTicker("SPX")
```

All methods are guarded by `sync.RWMutex`; safe from any goroutine.

## Why it's a separate package

Keeps `app.go` from owning yet another piece of mutable shared state, and lets the scheduler depend on a tiny stable interface instead of pulling in the whole `App` struct.
