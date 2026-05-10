# Market Terminal Gexbot - Go/Wails Version

<div align="center">
  <img src="MGT.png" alt="Market Terminal Gexbot Screenshot">
</div>

> **⚠️ IMPORTANT**: Please read the [DISCLAIMER.md](DISCLAIMER.md) before using this software. This software is not affiliated with Gexbot, is provided "as is" without warranty, and is not financial advice.

## Prerequisites

### Install Go
1. Download Go from https://go.dev/dl/
2. Install Go (default location: `C:\Program Files\Go`)
3. Verify installation:
   ```bash
   go version
   ```
   Should show: `go version go1.21.x windows/amd64` or similar

### Install Wails CLI
```bash
go install github.com/wailsapp/wails/v3/cmd/wails3@latest
```

Verify installation:
```bash
wails3 version
```

## Running the Application

Run these from the project root (the directory that contains `go.mod`).

### Development Mode

Plain Go (no Wails CLI required — the frontend is `go:embed`-ed):
```bash
go run .
```
Or via Taskfile:
```bash
task dev
```

For hot reload of the frontend, use the Wails CLI:
```bash
wails3 dev
```

### Production Build
```bash
go build -o bin/market-terminal.exe .
```
Or:
```bash
task            # default task = windows:build
```
Produces a single standalone `bin/market-terminal.exe`. No Python or other runtime dependencies.

To embed the icon resource into the .exe:
```bash
go install github.com/tc-hib/go-winres@latest
go-winres make
go build -o bin/market-terminal.exe .
```

## Documentation

- [ARCHITECTURE.md](ARCHITECTURE.md) — high-level system design, data flow, where to look for what
- [CONFIGURATION.md](CONFIGURATION.md) — every setting in `config.yaml`, API key precedence, first-run flow
- [QUICK_START.md](QUICK_START.md) / [SETUP.md](SETUP.md) — install instructions
- [DISCLAIMER.md](DISCLAIMER.md) — must read

Per-package docs:
- [internal/api](internal/api/README.md), [internal/scheduler](internal/scheduler/README.md), [internal/coordinator](internal/coordinator/README.md), [internal/database](internal/database/README.md)
- [internal/config](internal/config/README.md), [internal/utils](internal/utils/README.md), [internal/charts](internal/charts/README.md)
- [frontend](frontend/README.md)

## Project Structure

```
.
├── main.go            # Entry point: pprof, embedded FS, /api/* routes, app.Run()
├── app.go             # Wails service — wires every subsystem, exposes ~25 frontend methods
├── go.mod / go.sum    # Pure Go deps (no CGO; modernc.org/sqlite)
├── Taskfile.yml       # task dev / task / task tidy / task clean
├── wails.json         # Wails project metadata
├── winres/            # Windows .exe icon + manifest (go-winres)
├── internal/          # Backend packages (api, scheduler, coordinator, database, config, charts, utils)
├── frontend/          # HTML/JS/CSS — go:embed'ed into the binary
├── scripts/           # PowerShell helpers for capturing/comparing pprof profiles
└── lightweight-charts-src/  # Upstream LWC source — reference only, not loaded at runtime
```

## Memory Profiling

The app includes built-in memory profiling. While running:
- `http://localhost:6060/debug/pprof/heap` — heap profile
- `go tool pprof http://localhost:6060/debug/pprof/heap` to analyze

PowerShell helpers in `scripts/`:
- `.\scripts\capture_pprof.ps1` — snapshot the live process
- `.\scripts\compare_pprof.ps1 before.pb.gz after.pb.gz` — diff two snapshots
