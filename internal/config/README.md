# Config Package

Owns runtime configuration: the YAML file, the typed `Settings` struct, per-ticker configs, the legacy-JSON migration, and ~50 named constants that the rest of the codebase imports.

User-facing reference for every YAML key: see [../../CONFIGURATION.md](../../CONFIGURATION.md).

## Files

| File | Purpose |
|---|---|
| `settings.go` | `Settings` struct (full schema), `SettingsManager` (load/save), API-key precedence, canonical-path resolution, duplicate-config migration |
| `ticker_config.go` | `TickerConfig` struct + `GetEnabledTickers` helper |
| `migration.go` | One-shot conversion from the Python-era `market_terminal_settings.json` to YAML |
| `constants.go` | All compile-time tunables — worker counts, batch sizes, cache TTLs, timeouts, thresholds. Not user-editable |

## SettingsManager contract

- One canonical config path per OS (`os.UserConfigDir()/market-terminal/config.yaml`). Constructor accepts an override but always resolves it to an absolute path.
- `LoadSettings()` is the entry point. It migrates JSON → YAML if needed, parses, then layers the API key from the env var on top of the file value.
- `SaveSettingsWithOptions(s, saveAPIKey)` is the only write path you should call:
  - `saveAPIKey=false` — preserves whatever key is already in the file. Used for normal saves from the settings modal.
  - `saveAPIKey=true` — used by the first-run wizard and explicit key changes; YAML output is verified after marshalling and a `WARNING: API key not found...` triggers a forced re-marshal via `map[string]interface{}` if the field is missing.
- `SaveWindowDimensions(w, h)` is a fast path used on every resize so we don't churn the whole settings struct.
- All read/write methods take an `sync.RWMutex`. The `Settings` struct itself also has a `mu` for callers that need to mutate it in place (rare).

## Why the API-key handling is paranoid

There is a long history of the API key getting blanked during reload races (frontend ships an empty struct → save → reload → key gone). The current code defends in three places:

1. `SaveSettings` in `app.go` re-injects the existing key when the incoming struct's key is empty.
2. `SaveSettingsWithOptions` re-reads the file and preserves the existing key when `saveAPIKey=false`.
3. `SetSettings` re-injects the in-memory key when the new struct's key is empty.

Don't simplify these without auditing the full save → reload → push-to-subsystems chain in `app.go::SaveSettings`.

## Constants

Most of the codebase imports values like `config.APIExecutorWorkers` or `config.MaxChartDataPoints`. If you need to tune a knob:

- If users should be able to set it → add it to `Settings` and `getDefaultSettings()`, document it in `CONFIGURATION.md`.
- Otherwise → it belongs in `constants.go`. Keep names matched to the Python original where possible to ease cross-referencing.
