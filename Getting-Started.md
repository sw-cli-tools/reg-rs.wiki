# Getting Started

## Installation

```bash
cargo install --path reg-rs
```

Or build from source:

```bash
git clone https://github.com/sw-cli-tools/reg-rs.git
cd reg-rs
cargo build --release
```

## Your First Test

### 1. Create a test

Capture a command's output as the expected baseline:

```bash
reg-rs create -t my_first_test -c "echo hello world"
```

This creates three files in your [[Configuration|data directory]]:

| File | Purpose |
|------|---------|
| `my_first_test.rgt` | TOML spec (command, options) |
| `my_first_test.out` | Expected stdout baseline |
| `my_first_test.err` | Expected stderr (only if non-empty) |

### 2. Run the test

```bash
reg-rs run
```

The command re-executes and compares output against the baseline. You'll see:

```
my_first_test: PASS
```

### 3. Detect a regression

If the command output changes, reg-rs reports a failure:

```
my_first_test: FAIL
  stdout differences detected
```

### 4. View details

```bash
reg-rs report -v
```

Shows diffs between expected and actual output.

### 5. Accept or fix

If the new output is correct, update the baseline:

```bash
reg-rs rebase -p my_first_test
```

## Workflow Overview

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '16px', 'primaryColor': '#4a90d9', 'primaryTextColor': '#ffffff', 'lineColor': '#333333'}}}%%
flowchart TD
    A["Create test\nreg-rs create -t name -c cmd"] --> B["Baseline stored\n.rgt + .out + .err"]
    B --> C["Run tests\nreg-rs run"]
    C --> D{"Output\nmatches?"}
    D -- Yes --> E["PASS\nNo action needed"]
    D -- No --> F["FAIL\nDifferences detected"]
    F --> G{"Intentional\nchange?"}
    G -- Yes --> H["Rebase\nreg-rs rebase -p name"]
    G -- No --> I["Fix the code\nthen re-run"]
    H --> B
    I --> C

    style A fill:#2d6a4f,stroke:#1b4332,color:#ffffff
    style B fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
    style C fill:#2d6a4f,stroke:#1b4332,color:#ffffff
    style D fill:#e9c46a,stroke:#b08b2e,color:#333333
    style E fill:#52b788,stroke:#2d6a4f,color:#ffffff
    style F fill:#e76f51,stroke:#b84a3a,color:#ffffff
    style G fill:#e9c46a,stroke:#b08b2e,color:#333333
    style H fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
    style I fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
```

## Common Next Steps

- **Filter tests by pattern:** `reg-rs run -p my_test` runs only matching tests
- **List all tests:** `reg-rs list`
- **Show test details:** `reg-rs show -p my_test`
- **Use AI to generate tests:** `reg-rs create -t name -D "describe what to test"` (see [[AI Features]])
- **Set up shell aliases:** `source bin/source-rg.sh` (see [[Shell Aliases]])
- **Monitor in real-time:** `reg-rs status` (see [[Web Status Server]])

## Where Tests Live

reg-rs automatically discovers your test data directory. See [[Configuration]] for the full discovery sequence. The default locations are:

1. `$REG_RS_DATA_DIR` environment variable
2. `./work/reg-rs/` (if it exists)
3. Current directory (if it contains `.rgt` or `.tdb` files)
4. `~/.local/reg-rs/` (fallback default)
