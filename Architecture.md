# Architecture

reg-rs is organized as a multi-crate Rust workspace. Each workspace groups related crates by layer, following a clean dependency hierarchy.

## Workspace Structure

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '16px', 'primaryColor': '#4a90d9', 'primaryTextColor': '#ffffff', 'lineColor': '#333333'}}}%%
flowchart TD
    BIN["reg-rs\nBinary entry point"]
    BIN --> APP
    BIN --> STATUS

    subgraph APP["reg-rs-app"]
        commands["commands\ncreate, run, report"]
        inspect["inspect\nshow, list, complete"]
        modify["modify\nremove, rebase, reset,\nmigrate, status"]
        ai["ai\ngenerate, analyze"]
    end

    subgraph STATUS["reg-rs-status"]
        status_crate["status\nAxum server, SSE, watcher"]
        renderer["renderer\nHTML templates, CSS, JS"]
    end

    subgraph ENGINE["reg-rs-engine"]
        exec["exec\nCommandExecutor, process"]
        runner["runner\nTest runner, diff engine"]
        report["report\nSummary, details, format"]
    end

    subgraph CLI["reg-rs-cli"]
        args["args\nClap parsing, subcommands"]
        config["config\nConfig builder, logging"]
        discover["discover\nTest finder, data dir"]
    end

    subgraph CORE["reg-rs-core"]
        types["types\nErrors, constants, normalize"]
        store["store\nSQLite read/write, locking"]
        store_rgt["store-rgt\nTOML parser, baseline I/O"]
    end

    APP --> ENGINE
    APP --> CLI
    STATUS --> ENGINE
    ENGINE --> CORE
    CLI --> CORE
    STATUS --> CORE

    style BIN fill:#2d6a4f,stroke:#1b4332,color:#ffffff
    style commands fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
    style inspect fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
    style modify fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
    style ai fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
    style status_crate fill:#7b68ae,stroke:#5a4d82,color:#ffffff
    style renderer fill:#7b68ae,stroke:#5a4d82,color:#ffffff
    style exec fill:#e9c46a,stroke:#b08b2e,color:#333333
    style runner fill:#e9c46a,stroke:#b08b2e,color:#333333
    style report fill:#e9c46a,stroke:#b08b2e,color:#333333
    style args fill:#52b788,stroke:#2d6a4f,color:#ffffff
    style config fill:#52b788,stroke:#2d6a4f,color:#ffffff
    style discover fill:#52b788,stroke:#2d6a4f,color:#ffffff
    style types fill:#e76f51,stroke:#b84a3a,color:#ffffff
    style store fill:#e76f51,stroke:#b84a3a,color:#ffffff
    style store_rgt fill:#e76f51,stroke:#b84a3a,color:#ffffff
```

## Layer Responsibilities

### reg-rs (Binary)

The thin entry point in [main.rs](https://github.com/sw-cli-tools/reg-rs/blob/main/reg-rs/src/main.rs). Parses CLI args, builds config, and dispatches to the appropriate command handler.

### reg-rs-app (Application)

Command handlers that orchestrate business logic:

| Crate | Handlers | Source |
|-------|----------|--------|
| **commands** | `create`, `run`, `report` | [commands/](https://github.com/sw-cli-tools/reg-rs/tree/main/reg-rs-app/crates/commands/src) |
| **inspect** | `show`, `list`, `complete` | [inspect/](https://github.com/sw-cli-tools/reg-rs/tree/main/reg-rs-app/crates/inspect/src) |
| **modify** | `remove`, `rebase`, `reset`, `migrate`, `status` | [modify/](https://github.com/sw-cli-tools/reg-rs/tree/main/reg-rs-app/crates/modify/src) |
| **ai** | `generate_command`, `analyze_failures` | [ai/](https://github.com/sw-cli-tools/reg-rs/tree/main/reg-rs-app/crates/ai/src) |

### reg-rs-engine (Engine)

Core execution and comparison logic:

| Crate | Purpose | Source |
|-------|---------|--------|
| **exec** | Command execution with `CommandExecutor` trait for DI | [exec/](https://github.com/sw-cli-tools/reg-rs/tree/main/reg-rs-engine/crates/exec/src) |
| **runner** | Test runner, diff engine, parallel execution | [runner/](https://github.com/sw-cli-tools/reg-rs/tree/main/reg-rs-engine/crates/runner/src) |
| **report** | Output formatting, summary and detail generation | [report/](https://github.com/sw-cli-tools/reg-rs/tree/main/reg-rs-engine/crates/report/src) |

### reg-rs-cli (CLI)

Argument parsing, configuration, and test discovery:

| Crate | Purpose | Source |
|-------|---------|--------|
| **args** | Clap-based argument parsing and subcommand definitions | [args/](https://github.com/sw-cli-tools/reg-rs/tree/main/reg-rs-cli/crates/args/src) |
| **config** | Config struct builder, logging setup, time utilities | [config/](https://github.com/sw-cli-tools/reg-rs/tree/main/reg-rs-cli/crates/config/src) |
| **discover** | Data directory auto-discovery and test file finder | [discover/](https://github.com/sw-cli-tools/reg-rs/tree/main/reg-rs-cli/crates/discover/src) |

### reg-rs-core (Core)

Foundational types and storage:

| Crate | Purpose | Source |
|-------|---------|--------|
| **types** | Error types, constants, `DiffMode`, `RegressionType`, normalization | [types/](https://github.com/sw-cli-tools/reg-rs/tree/main/reg-rs-core/crates/types/src) |
| **store** | SQLite read/write with file-based locking | [store/](https://github.com/sw-cli-tools/reg-rs/tree/main/reg-rs-core/crates/store/src) |
| **store-rgt** | .rgt TOML parser, baseline file I/O | [store-rgt/](https://github.com/sw-cli-tools/reg-rs/tree/main/reg-rs-core/crates/store-rgt/src) |

### reg-rs-status (Status Server)

Web-based monitoring:

| Crate | Purpose | Source |
|-------|---------|--------|
| **status** | Axum HTTP server, SSE, file system watcher | [status/](https://github.com/sw-cli-tools/reg-rs/tree/main/reg-rs-status/crates/status/src) |
| **renderer** | HTML templates, diff formatting, embedded CSS/JS | [renderer/](https://github.com/sw-cli-tools/reg-rs/tree/main/reg-rs-status/crates/renderer/src) |

## Data Flow: Test Execution

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '16px', 'primaryColor': '#4a90d9', 'primaryTextColor': '#ffffff', 'lineColor': '#333333'}}}%%
sequenceDiagram
    participant User
    participant Main as main.rs
    participant Cmd as commands::run
    participant Disc as discover
    participant Runner as runner
    participant Exec as exec
    participant Diff as diff
    participant Store as store

    User->>Main: reg-rs run -p my_test
    Main->>Cmd: dispatch(Run, config)
    Cmd->>Disc: find tests matching pattern
    Disc-->>Cmd: list of .rgt / .tdb paths
    loop Each test
        Cmd->>Runner: run_one(test_path)
        Runner->>Exec: execute command
        Exec-->>Runner: stdout, stderr, exit_code
        Runner->>Diff: compare against baseline
        Diff-->>Runner: differences (if any)
        Runner->>Store: persist results to .tdb cache
    end
    Cmd-->>User: PASS / FAIL summary
```

## Data Flow: Create

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '16px', 'primaryColor': '#4a90d9', 'primaryTextColor': '#ffffff', 'lineColor': '#333333'}}}%%
sequenceDiagram
    participant User
    participant Cmd as commands::create
    participant AI as ai::generate
    participant Exec as exec
    participant RGT as store-rgt

    User->>Cmd: reg-rs create -t name -c cmd
    alt AI mode (-D flag)
        Cmd->>AI: generate_command(description)
        AI-->>Cmd: generated shell command
    end
    Cmd->>Exec: execute command
    Exec-->>Cmd: stdout, stderr, exit_code
    Cmd->>RGT: write_rgt(spec)
    Cmd->>RGT: write_baseline(stdout, stderr)
    Cmd-->>User: Test created
```

## Key Design Decisions

### Format Duality (.rgt vs .tdb)

Tests can exist in either format. When both exist, `.rgt` takes precedence. The `.tdb` file serves as a runtime cache for `.rgt` tests, storing latest results and diffs without modifying the git-tracked text files.

### Dependency Injection

The `CommandExecutor` trait in the exec crate enables testing without actually running shell commands. `RealCommandExecutor` is used in production; tests can substitute a mock.

### File-Based Locking

SQLite access uses file-based locks (`.lock` files) to support concurrent access from parallel test runs and the status server's file watcher.

## Key Dependencies

| Crate | Purpose |
|-------|---------|
| `clap` | CLI argument parsing |
| `tokio` | Async runtime |
| `axum` | Web framework (status server) |
| `rusqlite` | SQLite driver |
| `serde` + `toml` | .rgt format serialization |
| `text-diff` | Diff algorithm |
| `notify` | File system watching |
| `ureq` | HTTP client (AI features) |
| `file-lock` | Concurrent access control |
| `thiserror` | Error type derivation |
