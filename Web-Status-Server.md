# Web Status Server

reg-rs includes a built-in web dashboard for real-time test monitoring. It watches test files for changes and pushes live updates to the browser.

## Quick Start

```bash
reg-rs status
```

Opens a dashboard at `http://localhost:4740` showing all tests. Filter with a pattern:

```bash
reg-rs status -p api_tests -l 8080
```

## Architecture

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '16px', 'primaryColor': '#4a90d9', 'primaryTextColor': '#ffffff', 'lineColor': '#333333'}}}%%
flowchart LR
    subgraph Terminal
        RUN["reg-rs run\n(in another terminal)"]
    end

    subgraph Server["reg-rs status"]
        WATCH["File Watcher\n(notify crate)"]
        CHAN["Broadcast\nChannel"]
        AXUM["Axum HTTP\nServer"]
    end

    subgraph Browser
        HTML["Dashboard\nHTML/CSS/JS"]
        SSE["SSE Client\n/events"]
    end

    FS[".tdb / .rgt\nfiles on disk"]

    RUN --> FS
    FS --> WATCH
    WATCH --> CHAN
    CHAN --> AXUM
    AXUM --> SSE
    SSE --> HTML
    HTML -- "fetch /api/status" --> AXUM

    style RUN fill:#2d6a4f,stroke:#1b4332,color:#ffffff
    style WATCH fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
    style CHAN fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
    style AXUM fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
    style HTML fill:#7b68ae,stroke:#5a4d82,color:#ffffff
    style SSE fill:#7b68ae,stroke:#5a4d82,color:#ffffff
    style FS fill:#e9c46a,stroke:#b08b2e,color:#333333
```

## How It Works

1. **File watching:** The `notify` crate monitors the data directory for changes to `.tdb` and `.rgt` files
2. **Broadcast channel:** Changes are pushed to a `tokio::sync::broadcast` channel
3. **SSE endpoint:** The `/events` endpoint streams notifications to connected browsers
4. **Dashboard update:** Browser JavaScript receives events and fetches updated status from `/api/status`
5. **Live indicator:** The footer shows a "live" indicator with an update counter

## Dashboard Sections

The dashboard groups tests into three categories:

| Section | Description |
|---------|-------------|
| **Not yet run** | Tests with baselines but no latest run results |
| **Passing** | Tests where latest output matches the baseline |
| **Failing** | Tests with detected differences (shown with diffs) |

Failed tests display inline diffs with color-coded additions and removals.

## API Endpoint

The server exposes a JSON API:

```
GET /api/status
```

Returns test results as JSON, suitable for integration with CI systems or custom tooling.

## Endpoints

| Path | Method | Description |
|------|--------|-------------|
| `/` | GET | HTML dashboard |
| `/api/status` | GET | JSON test results |
| `/events` | GET | SSE stream of file change notifications |

## Typical Workflow

```bash
# Terminal 1: Start the status server
reg-rs status -p my_project

# Terminal 2: Run tests (changes appear live in browser)
reg-rs run -p my_project
```

The browser updates automatically as tests complete -- no manual refresh needed.

## Options

| Flag | Default | Description |
|------|---------|-------------|
| `-p <pattern>` | (all tests) | Filter which tests to monitor |
| `-l <port>` | `4740` | HTTP port to listen on |

## Source Code

- Server and routing: [status/](https://github.com/sw-cli-tools/reg-rs/tree/main/reg-rs-status/crates/status/src)
- HTML templates and assets: [renderer/](https://github.com/sw-cli-tools/reg-rs/tree/main/reg-rs-status/crates/renderer/src)
