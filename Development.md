# Development

Guidelines for contributing to reg-rs.

## Prerequisites

- Rust (latest stable, edition 2024)
- SQLite development libraries

## Building

```bash
cargo build --release
```

## Testing

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '16px', 'primaryColor': '#4a90d9', 'primaryTextColor': '#ffffff', 'lineColor': '#333333'}}}%%
flowchart TD
    A["cargo test"] --> B["Unit tests\nin-crate modules"]
    A --> C["Integration tests\nassert_cmd + tempfile"]
    A --> D["Dogfood tests\ndemo shell scripts"]

    B --> E["Pure logic:\nnormalization, types,\npath utilities"]
    C --> F["Full CLI workflows:\ncreate, run, report,\nremove lifecycle"]
    D --> G["Self-testing:\nreg-rs tests its\nown help output"]

    style A fill:#2d6a4f,stroke:#1b4332,color:#ffffff
    style B fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
    style C fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
    style D fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
    style E fill:#52b788,stroke:#2d6a4f,color:#ffffff
    style F fill:#52b788,stroke:#2d6a4f,color:#ffffff
    style G fill:#52b788,stroke:#2d6a4f,color:#ffffff
```

### Running Tests

```bash
# All tests
cargo test

# Specific crate
cargo test -p reg-rs-runner

# Integration tests only
cargo test --test integration_test
```

### Test Isolation

Integration tests use the `tempfile` crate to create isolated data directories. Each test gets a fresh temporary directory that is automatically cleaned up.

Demo scripts accept environment variables for isolation:

```bash
REG_RS_BIN=./target/release/reg-rs REG_RS_DATA_DIR=/tmp/test-data ./demo/dogfood.sh
```

### Dogfooding

The [demo/](https://github.com/sw-cli-tools/reg-rs/tree/main/reg-rs/demo) directory contains shell scripts that use reg-rs to test itself:

| Script | Purpose |
|--------|---------|
| `dogfood.sh` | Creates regression tests for each subcommand's help output |
| `test_basic.sh` | Basic create/run/report/remove lifecycle |
| `test_workflow.sh` | Regression detection end-to-end scenario |

## Code Quality

### Pre-Commit Checklist

All of these must pass before committing:

```bash
cargo test              # All tests pass
cargo clippy --tests    # Zero warnings
cargo fmt --check       # Code formatted
```

### Enforced Standards

- `#![deny(warnings, missing_docs)]` in all crates
- File size under 500 lines (prefer 200-300)
- Function size under 50 lines (prefer 10-30)
- Every public item must have documentation

### Dependency Injection

The `CommandExecutor` trait ([exec/src/executor.rs](https://github.com/sw-cli-tools/reg-rs/blob/main/reg-rs-engine/crates/exec/src/executor.rs)) allows substituting mock command execution in tests:

```rust
pub trait CommandExecutor {
    fn execute(&self, command: &str, timeout: Duration) -> Result<Output>;
}
```

`RealCommandExecutor` runs actual shell commands. Tests can provide a `MockCommandExecutor` with predetermined output.

## Project Structure

See [[Architecture]] for the full crate dependency graph and layer responsibilities.

## Documentation

In-repo documentation lives in [docs/](https://github.com/sw-cli-tools/reg-rs/tree/main/reg-rs/docs):

| File | Content |
|------|---------|
| `commands.md` | Command reference |
| `user-guide.md` | User guide |
| `server.md` | Status server docs |
| `prd.md` | Product requirements |
| `process.md` | Development process |
| `gaps.md` | Known gaps and issues |
