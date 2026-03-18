# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview

3X-UI is a Go-based web panel for managing Xray-core proxy servers. It uses Gin (web framework), GORM+SQLite (database), and serves a Vue.js frontend via Go templates.

### Build & Run

- **Build**: `CGO_ENABLED=1 go build -o build/x-ui main.go` (CGO required for SQLite via `mattn/go-sqlite3`)
- **Run**: `XUI_DB_FOLDER=/etc/x-ui XUI_BIN_FOLDER=/workspace/bin XUI_LOG_FOLDER=/tmp ./build/x-ui`
- **Lint**: `go vet ./...` (no additional linter configured in CI)
- **Tests**: No test files exist in this codebase (`*_test.go`). The CI workflow only builds, it does not run tests.

### Key Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `XUI_DB_FOLDER` | `/etc/x-ui` | SQLite DB directory |
| `XUI_BIN_FOLDER` | `bin` | Xray-core binary location |
| `XUI_LOG_FOLDER` | `/var/log` | Log file directory |
| `XUI_DEBUG` | `false` | Enable debug logging |
| `XUI_LOG_LEVEL` | `info` | Log level (debug/info/notice/warning/error) |

### Runtime Dependencies

The Xray-core binary and geo data files must exist in `XUI_BIN_FOLDER` for the panel to manage proxies. Download them:
```bash
mkdir -p /workspace/bin && cd /workspace/bin
wget -q "https://github.com/XTLS/Xray-core/releases/download/v25.12.2/Xray-linux-64.zip"
unzip -o Xray-linux-64.zip && rm -f Xray-linux-64.zip
mv xray xray-linux-amd64
wget -q https://github.com/Loyalsoldier/v2ray-rules-dat/releases/latest/download/geoip.dat
wget -q https://github.com/Loyalsoldier/v2ray-rules-dat/releases/latest/download/geosite.dat
```

### Default Credentials

- Username: `admin`, Password: `admin`
- Web panel port: **2053** (HTTP), Sub server port: **2096**

### Gotchas

- The DB directory `/etc/x-ui` must exist and be writable before running the app. Use `sudo mkdir -p /etc/x-ui && sudo chmod 777 /etc/x-ui`.
- The build requires `gcc` (CGO). The Docker image uses Alpine with `build-base`; on Ubuntu, `build-essential` provides the equivalent.
- There is no `Makefile` or dev scripts. Build and run commands are straightforward Go commands (see above).
- The app listens on `0.0.0.0:2053` by default. After login, it redirects to `/panel/`.
