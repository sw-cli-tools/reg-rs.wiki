# Test Format

reg-rs supports two test storage formats. The `.rgt` text format is recommended for all new tests.

## Format Comparison

| Feature | .rgt (recommended) | .tdb (legacy) |
|---------|-------------------|---------------|
| Storage | TOML + text files | SQLite database |
| Git-friendly | Yes | No (binary) |
| Human-readable | Yes | No |
| Code review | Easy to diff | Not practical |
| Migration | N/A | `reg-rs migrate` |

## .rgt Format

Each test consists of a TOML spec file and companion baseline files:

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '16px', 'primaryColor': '#4a90d9', 'primaryTextColor': '#ffffff', 'lineColor': '#333333'}}}%%
flowchart TD
    A["my_test.rgt\nTOML spec file"] --> B["my_test.out\nExpected stdout"]
    A --> C["my_test.err\nExpected stderr"]
    A --> D["my_test.tdb\nRuntime cache"]

    style A fill:#2d6a4f,stroke:#1b4332,color:#ffffff
    style B fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
    style C fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
    style D fill:#888888,stroke:#666666,color:#ffffff
```

### Spec File (.rgt)

The `.rgt` file is a TOML file defining the test:

```toml
command = "myapp --version"
timeout = 300
exit_code = 0
preprocess = "sed 's/[0-9]\\{4\\}-[0-9]\\{2\\}-[0-9]\\{2\\}/DATE/g'"
diff_mode = "text"
desc = "Verify version output format"
expects = "Prints a semver version string"
flaky_note = "Build metadata suffix may vary"
```

### Spec Fields

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| `command` | Yes | - | Shell command to execute |
| `timeout` | No | 300 | Timeout in seconds |
| `exit_code` | No | - | Expected exit code (compared only if present) |
| `preprocess` | No | - | Shell command to normalize output before diffing |
| `diff_mode` | No | `text` | Diff strategy: `text`, `json`, or `lines-unordered` |
| `desc` | No | - | Human-readable description |
| `expects` | No | - | What behavior the test verifies |
| `flaky_note` | No | - | Known flakiness documentation |

### Companion Files

- **`.out`** - Expected stdout baseline. Always created (may be empty).
- **`.err`** - Expected stderr baseline. Only created if stderr is non-empty.
- **`.tdb`** - Runtime cache (SQLite). Stores latest run results and diffs. Auto-created, should be gitignored.
- **`.lock`** - File lock for concurrent access. Should be gitignored.

### Gitignore Recommendations

```gitignore
*.tdb
*.lock
```

## Diff Modes

The `diff_mode` field controls how output is normalized before comparison:

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '16px', 'primaryColor': '#4a90d9', 'primaryTextColor': '#ffffff', 'lineColor': '#333333'}}}%%
flowchart LR
    A["Raw output"] --> B["Preprocess\nExternal shell command"]
    B --> C{"diff_mode"}
    C -- text --> D["Direct text\ncomparison"]
    C -- json --> E["Sort JSON keys\nthen compare"]
    C -- lines-unordered --> F["Sort lines\nthen compare"]

    style A fill:#888888,stroke:#666666,color:#ffffff
    style B fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
    style C fill:#e9c46a,stroke:#b08b2e,color:#333333
    style D fill:#52b788,stroke:#2d6a4f,color:#ffffff
    style E fill:#52b788,stroke:#2d6a4f,color:#ffffff
    style F fill:#52b788,stroke:#2d6a4f,color:#ffffff
```

### text (default)

Exact character-by-character comparison. Best for deterministic commands with stable output.

```toml
diff_mode = "text"
```

### json

Parses output as JSON and sorts all object keys recursively before comparing. Ignores key ordering differences.

```toml
diff_mode = "json"
command = "myapp config --json"
```

### lines-unordered

Sorts all lines alphabetically before comparing. Useful when output order is non-deterministic but content is stable.

```toml
diff_mode = "lines-unordered"
command = "ls /tmp/results/"
```

## Preprocessing

The `preprocess` field specifies a shell command that filters both the baseline and actual output before diffing. The test output is piped through this command.

**Use cases:**

| Scenario | Preprocess Command |
|----------|--------------------|
| Strip timestamps | `sed 's/[0-9]\\{4\\}-[0-9]\\{2\\}-[0-9]\\{2\\}/DATE/g'` |
| Normalize JSON | `jq --sort-keys` |
| Remove variable lines | `grep -v '^timing:'` |
| Extract specific fields | `awk '{print $1, $3}'` |

Preprocessing and diff mode can be combined. The pipeline is:

1. Raw command output
2. Preprocess (external shell command)
3. Diff mode normalization (built-in)
4. Comparison against baseline

## Diff Types

When a test fails, reg-rs categorizes the differences:

| Type | Meaning |
|------|---------|
| Stdout additions | New lines in stdout |
| Stdout removals | Missing lines from stdout |
| Stderr additions | New lines in stderr |
| Stderr removals | Missing lines from stderr |
| Exit code mismatch | Different exit code than expected |

## .tdb Legacy Format

The `.tdb` format stores everything in a single SQLite database file per test. While functional, it is not git-friendly and cannot be meaningfully code-reviewed.

To convert existing `.tdb` tests to `.rgt`:

```bash
# Migrate all tests
reg-rs migrate

# Migrate specific tests
reg-rs migrate -p my_test
```

Migration extracts the command, settings, and baselines from the `.tdb` file into `.rgt` + `.out` + `.err` text files.
