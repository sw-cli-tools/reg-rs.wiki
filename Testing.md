# Testing

reg-rs uses a multi-layered testing strategy: unit tests for isolated logic, integration tests for end-to-end CLI workflows, and dogfood scripts that verify real-world usage patterns.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '16px', 'primaryColor': '#4a90d9', 'primaryTextColor': '#ffffff', 'lineColor': '#333333'}}}%%
flowchart TD
    CT["cargo test"] --> U["Unit Tests"]
    CT --> I["Integration Tests"]
    CT --> D["Dogfood Scripts"]

    U --> U1["types-tests\nnormalization, DiffMode"]
    U --> U2["store-tests\nSQLite read/write"]
    U --> U3["runner-tests\ndiff engine"]
    U --> U4["exec-tests\nmock executor"]
    U --> U5["config-tests\nbuilder, logging"]

    I --> I1["CLI workflows\ncreate, run, report"]
    I --> I2["Exit code validation\n0, 1, 2"]
    I --> I3["Web status server\nHTTP, SSE"]

    D --> D1["dogfood.sh\nself-test help output"]
    D --> D2["test_basic.sh\nlifecycle walkthrough"]
    D --> D3["test_workflow.sh\nregression detection"]

    style CT fill:#2d6a4f,stroke:#1b4332,color:#ffffff
    style U fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
    style I fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
    style D fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
    style U1 fill:#52b788,stroke:#2d6a4f,color:#ffffff
    style U2 fill:#52b788,stroke:#2d6a4f,color:#ffffff
    style U3 fill:#52b788,stroke:#2d6a4f,color:#ffffff
    style U4 fill:#52b788,stroke:#2d6a4f,color:#ffffff
    style U5 fill:#52b788,stroke:#2d6a4f,color:#ffffff
    style I1 fill:#e9c46a,stroke:#b08b2e,color:#333333
    style I2 fill:#e9c46a,stroke:#b08b2e,color:#333333
    style I3 fill:#e9c46a,stroke:#b08b2e,color:#333333
    style D1 fill:#e76f51,stroke:#b84a3a,color:#ffffff
    style D2 fill:#e76f51,stroke:#b84a3a,color:#ffffff
    style D3 fill:#e76f51,stroke:#b84a3a,color:#ffffff
```

## Running Tests

```bash
# All tests across every workspace
cargo test

# Specific crate
cargo test -p reg-rs-runner

# Single test by name
cargo test integration_test_create_and_run

# With output visible
cargo test -- --nocapture
```

## Test Crate Architecture

Each library crate has a dedicated companion `*-tests` crate rather than inline `#[cfg(test)]` modules. This keeps test code out of library binaries and allows test-only dependencies to stay isolated.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '16px', 'primaryColor': '#4a90d9', 'primaryTextColor': '#ffffff', 'lineColor': '#333333'}}}%%
flowchart LR
    subgraph LIB["Library Crates"]
        types["types"]
        store["store"]
        store_rgt["store-rgt"]
        exec["exec"]
        runner["runner"]
        report["report"]
        args["args"]
        config["config"]
        discover["discover"]
        commands["commands"]
        ai["ai"]
        status["status"]
    end

    subgraph TEST["Test Crates"]
        types_t["types-tests"]
        store_t["store-tests"]
        store_rgt_t["store-rgt-tests"]
        exec_t["exec-tests"]
        runner_t["runner-tests"]
        report_t["report-tests"]
        args_t["args-tests"]
        config_t["config-tests"]
        discover_t["discover-tests"]
        commands_t["commands-tests"]
        ai_t["ai-tests"]
        status_t["status-tests"]
    end

    types_t --> types
    store_t --> store
    store_rgt_t --> store_rgt
    exec_t --> exec
    runner_t --> runner
    report_t --> report
    args_t --> args
    config_t --> config
    discover_t --> discover
    commands_t --> commands
    ai_t --> ai
    status_t --> status

    style types fill:#e76f51,stroke:#b84a3a,color:#ffffff
    style store fill:#e76f51,stroke:#b84a3a,color:#ffffff
    style store_rgt fill:#e76f51,stroke:#b84a3a,color:#ffffff
    style exec fill:#e9c46a,stroke:#b08b2e,color:#333333
    style runner fill:#e9c46a,stroke:#b08b2e,color:#333333
    style report fill:#e9c46a,stroke:#b08b2e,color:#333333
    style args fill:#52b788,stroke:#2d6a4f,color:#ffffff
    style config fill:#52b788,stroke:#2d6a4f,color:#ffffff
    style discover fill:#52b788,stroke:#2d6a4f,color:#ffffff
    style commands fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
    style ai fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
    style status fill:#7b68ae,stroke:#5a4d82,color:#ffffff
    style types_t fill:#e76f51,stroke:#b84a3a,color:#ffffff
    style store_t fill:#e76f51,stroke:#b84a3a,color:#ffffff
    style store_rgt_t fill:#e76f51,stroke:#b84a3a,color:#ffffff
    style exec_t fill:#e9c46a,stroke:#b08b2e,color:#333333
    style runner_t fill:#e9c46a,stroke:#b08b2e,color:#333333
    style report_t fill:#e9c46a,stroke:#b08b2e,color:#333333
    style args_t fill:#52b788,stroke:#2d6a4f,color:#ffffff
    style config_t fill:#52b788,stroke:#2d6a4f,color:#ffffff
    style discover_t fill:#52b788,stroke:#2d6a4f,color:#ffffff
    style commands_t fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
    style ai_t fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
    style status_t fill:#7b68ae,stroke:#5a4d82,color:#ffffff
```

## Unit Tests

Unit tests live in the `*-tests` crates and validate isolated logic: normalization, parsing, diff computation, config building, and type conversions.

### Example: Normalization

```rust
use reg_rs_types::normalize::{DiffMode, apply};

#[test]
fn test_text_mode_passthrough() {
    let result = apply("hello world", &DiffMode::Text)
        .expect("failed to apply text normalization");
    assert_eq!(result, "hello world");
}

#[test]
fn test_from_str_valid() {
    assert_eq!(
        "text".parse::<DiffMode>().expect("failed to parse diff mode"),
        DiffMode::Text
    );
}
```

### Example: SQLite Store

Tests use `tempfile::TempDir` for isolated database instances that are automatically cleaned up:

```rust
#[test]
fn test_sqlite_store_and_read_results() {
    let temp_dir = TempDir::new().expect("failed to create temp dir");
    let db_path = temp_dir.path().join("test1.db");

    let results = create_test_results("test1");
    db::store_results(&db_path, &results, StatementContext::original()).unwrap();

    let read_results = db::read_original_results(&db_path).unwrap();
    assert_eq!(read_results.name, "test1");
}
```

### Example: Config Builder

```rust
#[test]
fn test_is_dry_run_true() {
    let config = Config {
        mode: Subcommands::Run {
            dry_run: true,
            pattern: "foo".to_string(),
            parallel: false,
            verbosity: 0,
            quiet: false,
        },
        debug: false,
    };
    assert!(config.is_dry_run());
}
```

## Mock Executor (Dependency Injection)

The `CommandExecutor` trait enables testing without running real shell commands. `MockCommandExecutor` provides predetermined responses:

```rust
pub struct MockCommandExecutor {
    responses: Mutex<Vec<(i32, String, String)>>,
}

impl MockCommandExecutor {
    pub fn success(stdout: &str) -> Self {
        Self::new(vec![(0, String::new(), stdout.to_string())])
    }

    pub fn failure(exit_code: i32, stderr: &str) -> Self {
        Self::new(vec![(exit_code, stderr.to_string(), String::new())])
    }
}

impl CommandExecutor for MockCommandExecutor {
    fn exec(&self, _command: &str) -> Result<(i32, String, String)> {
        let mut responses = self.responses.lock().expect("mutex poisoned");
        if responses.is_empty() {
            Ok((0, String::new(), String::new()))
        } else {
            Ok(responses.remove(0))
        }
    }
}
```

Usage in tests:

```rust
#[test]
fn test_mock_executor_success() {
    let executor = MockCommandExecutor::success("hello world\n");
    let (exit, stderr, stdout) = executor.exec("echo hello world")
        .expect("mock exec failed");
    assert_eq!(exit, 0);
    assert_eq!(stdout, "hello world\n");
}
```

## Integration Tests

Integration tests live in [`components/app/crates/bin/tests/`](https://github.com/sw-cli-tools/reg-rs/tree/main/components/app/crates/bin/tests) and exercise the compiled binary end-to-end using `assert_cmd`.

### Test Framework Stack

| Crate | Purpose |
|-------|---------|
| `assert_cmd` | Execute and assert on CLI binary output |
| `predicates` | Flexible stdout/stderr content matching |
| `tempfile` | Isolated test directories with auto-cleanup |
| `ureq` | HTTP requests for status server testing |
| `serde_json` | JSON response parsing |

### CLI Workflow Tests

```rust
use assert_cmd::Command;
use predicates::prelude::*;

fn reg_rs() -> Command {
    let mut cmd = Command::cargo_bin("reg-rs").expect("binary not found");
    cmd.env("REG_RS_DATA_DIR", common::test_data_dir());
    cmd
}

#[test]
fn integration_test_reg_rs_help() {
    reg_rs()
        .arg("-h")
        .assert()
        .success()
        .stderr("")
        .stdout(predicate::str::contains("Usage: reg-rs [OPTIONS] <COMMAND>"));
}

#[test]
fn integration_test_create_and_run() {
    let data_dir = common::test_data_dir();
    let test_db = data_dir.join("integration_test.tdb");
    let _ = fs::remove_file(&test_db);

    reg_rs()
        .args(["create", "-t", "integration_test", "-c", "echo hello"])
        .assert()
        .success();

    assert!(test_db.exists(), "Test database should exist");

    reg_rs()
        .args(["run", "-p", "integration_test"])
        .assert()
        .success();
}
```

### Exit Code Semantics

Integration tests verify the three-level exit code contract:

| Exit Code | Meaning | Test Coverage |
|-----------|---------|---------------|
| `0` | All tests passed | `assert().success()` |
| `1` | One or more regressions detected | Regression detection workflows |
| `2` | Runtime error (bad args, I/O failure) | Invalid argument tests |

### Web Status Server Tests

Server tests use RAII guards for process lifecycle management and atomic port allocation for parallelism safety:

```rust
static NEXT_PORT: AtomicU16 = AtomicU16::new(24700);

fn allocate_port() -> u16 {
    NEXT_PORT.fetch_add(1, Ordering::SeqCst)
}

struct ServerGuard {
    child: process::Child,
    port: u16,
}

impl Drop for ServerGuard {
    fn drop(&mut self) {
        let _ = self.child.kill();
        let _ = self.child.wait();
        kill_port_holder(self.port);
    }
}

#[test]
fn integration_test_status_server_landing_page() {
    let (_guard, base_url) = start_status_server_robust("test", &data_dir);

    let resp = ureq::get(&base_url).call().expect("GET failed");
    assert_eq!(resp.status(), 200);
    let body = resp.into_string().unwrap();
    assert!(body.contains("reg-rs"));
}
```

Server readiness is polled before assertions to avoid flaky tests:

```rust
fn wait_for_server(url: &str, timeout_secs: u64) -> bool {
    let start = std::time::Instant::now();
    while start.elapsed() < Duration::from_secs(timeout_secs) {
        if ureq::get(url).call().is_ok() {
            return true;
        }
        std::thread::sleep(Duration::from_millis(200));
    }
    false
}
```

### Integration Test Coverage

| Category | What Is Tested |
|----------|---------------|
| Help & version | All subcommand help output |
| Create/run/report | Full test lifecycle |
| Exit codes | 0 (pass), 1 (regression), 2 (error) |
| File formats | `.rgt` and `.tdb` creation and cleanup |
| Preprocessing | `-P` flag with shell preprocessor commands |
| Diff modes | Text, JSON, lines-unordered normalization |
| Metadata | `--desc`, `--expects`, `--flaky-note` flags |
| Status server | Landing page, SSE events, API endpoints |
| File watching | Debounce behavior, state refresh |
| Demo scripts | Dogfood execution via shell |

## Dogfooding

The [demo/](https://github.com/sw-cli-tools/reg-rs/tree/main/reg-rs/demo) directory contains shell scripts where reg-rs tests itself. These scripts run as part of `cargo test` via the integration suite.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '16px', 'primaryColor': '#4a90d9', 'primaryTextColor': '#ffffff', 'lineColor': '#333333'}}}%%
sequenceDiagram
    participant Test as cargo test
    participant Script as dogfood.sh
    participant Bin as reg-rs binary

    Test->>Script: Execute with REG_RS_BIN + REG_RS_DATA_DIR
    Script->>Bin: create -t reg_rs_help -c "reg-rs -h"
    Script->>Bin: create -t reg_rs_create_help -c "reg-rs create -h"
    Script->>Bin: create -t reg_rs_run_help -c "reg-rs run -h"
    Script->>Bin: create -t reg_rs_report_help -c "reg-rs report -h"
    Script->>Bin: run -p reg_rs
    Bin-->>Script: Results
    Script->>Bin: report -p reg_rs -v
    Bin-->>Script: Summary
    Script-->>Test: Exit 0 (all passed)
```

| Script | Purpose |
|--------|---------|
| `dogfood.sh` | Creates regression tests for each subcommand's help output |
| `test_basic.sh` | Basic create/run/report/remove lifecycle |
| `test_workflow.sh` | Regression detection end-to-end scenario |

Demo scripts accept environment variables for isolation:

```bash
REG_RS_BIN=./target/release/reg-rs \
REG_RS_DATA_DIR=/tmp/test-data \
  ./demo/dogfood.sh
```

## Test Isolation Patterns

All tests follow strict isolation principles:

- **Temporary directories** via `tempfile::TempDir` with automatic cleanup on drop
- **Unique data directories** per test via `REG_RS_DATA_DIR` environment variable
- **Port allocation** using `AtomicU16` counters for parallel server tests
- **RAII guards** (`ServerGuard`) to ensure processes are killed on test completion
- **File cleanup** helpers that remove `.rgt`, `.out`, `.err`, `.tdb`, and `.lock` files

## Pre-Commit Checklist

All three must pass before committing:

```bash
cargo test              # All tests pass
cargo clippy --tests    # Zero warnings
cargo fmt --check       # Code formatted
```

See [[Benchmarking]] for performance testing and [[Development]] for contributing guidelines.
