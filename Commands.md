# Commands

Complete reference for all reg-rs subcommands. Each command has a short alias for quick use.

## Overview

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '16px', 'primaryColor': '#4a90d9', 'primaryTextColor': '#ffffff', 'lineColor': '#333333'}}}%%
flowchart LR
    subgraph Lifecycle
        direction TB
        create["create (c)"]
        run["run (r)"]
        report["report (p)"]
        rebase["rebase (u)"]
    end

    subgraph Inspect
        direction TB
        list["list (l)"]
        show["show (w)"]
        analyze["analyze (a)"]
    end

    subgraph Manage
        direction TB
        remove["remove (rm)"]
        reset["reset (rs)"]
        migrate["migrate (m)"]
        status["status (s)"]
    end

    style create fill:#2d6a4f,stroke:#1b4332,color:#ffffff
    style run fill:#2d6a4f,stroke:#1b4332,color:#ffffff
    style report fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
    style rebase fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
    style list fill:#7b68ae,stroke:#5a4d82,color:#ffffff
    style show fill:#7b68ae,stroke:#5a4d82,color:#ffffff
    style analyze fill:#7b68ae,stroke:#5a4d82,color:#ffffff
    style remove fill:#e76f51,stroke:#b84a3a,color:#ffffff
    style reset fill:#e76f51,stroke:#b84a3a,color:#ffffff
    style migrate fill:#e9c46a,stroke:#b08b2e,color:#333333
    style status fill:#e9c46a,stroke:#b08b2e,color:#333333
```

## Global Flags

| Flag | Description |
|------|-------------|
| `-d` | Enable debug output |
| `-l` | Enable file logging |
| `-h` | Show help |
| `-V` | Show version (includes build info) |

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | All tests passed (or command succeeded) |
| `1` | One or more regressions detected |
| `2` | An error occurred |

---

## create (c)

Creates a new test by running a command and storing its output as the expected baseline.

```bash
reg-rs create -t <name> -c <command> [options]
```

| Flag | Description |
|------|-------------|
| `-t <name>` | Test name (required unless using `-D`) |
| `-c <command>` | Shell command to run (required unless using `-D`) |
| `-D <description>` | Use AI to generate the command from a natural language description |
| `--context <cmd>` | Include output of this command as context for AI generation |
| `-P <preprocess>` | Shell command to preprocess output before diffing |
| `-M <diff_mode>` | Diff mode: `text`, `json`, or `lines-unordered` |
| `--timeout <secs>` | Command timeout in seconds (default: 300) |
| `--desc <text>` | Human-readable description of the test |
| `--expects <text>` | What the test expects to see |
| `--flaky-note <text>` | Notes about known flakiness |

**Examples:**

```bash
# Basic test
reg-rs create -t version -c "myapp --version"

# With preprocessing to normalize timestamps
reg-rs create -t api_list -c "myapp list" -P "sed 's/[0-9]*-[0-9]*-[0-9]*/DATE/g'"

# JSON output with sorted keys
reg-rs create -t config_dump -c "myapp config --json" -M json

# AI-generated command
reg-rs create -t disk_usage -D "check disk usage of /tmp in human-readable format"
```

---

## run (r)

Executes tests and compares results against stored baselines.

```bash
reg-rs run [-p <pattern>] [options]
```

| Flag | Description |
|------|-------------|
| `-p <pattern>` | Filter tests by substring match |
| `-n` | Dry run (show what would be executed, don't run) |
| `--parallel` | Run tests in parallel |
| `-v` / `-vv` | Increase output verbosity |
| `-q` | Quiet mode (minimal output) |

**Examples:**

```bash
# Run all tests
reg-rs run

# Run tests matching a pattern
reg-rs run -p api_

# Dry run with verbose output
reg-rs run -n -v

# Parallel execution
reg-rs run --parallel
```

---

## report (p)

Generates a report of test results.

```bash
reg-rs report [-p <pattern>] [options]
```

| Flag | Description |
|------|-------------|
| `-p <pattern>` | Filter tests by substring match |
| `-v` / `-vv` / `-vvv` | Increase verbosity (summary, details, full diffs) |
| `-q` | Quiet mode |

**Verbosity levels:**

| Level | Shows |
|-------|-------|
| (default) | Pass/fail counts |
| `-v` | Test names grouped by status |
| `-vv` | Failure details with diffs |
| `-vvv` | All details including passes |

---

## list (l)

Lists discovered tests with name, command, and status.

```bash
reg-rs list [-p <pattern>]
```

---

## show (w)

Displays detailed information about a test including command, metadata, baselines, and diffs.

```bash
reg-rs show -p <pattern> [-v|-vv]
```

---

## rebase (u)

Accepts the latest test output as the new expected baseline. Use this when a test fails due to an intentional change.

```bash
reg-rs rebase -p <pattern>
```

---

## remove (rm)

Deletes a test and all its associated files (.rgt, .out, .err, .tdb).

```bash
reg-rs remove -p <pattern>
```

---

## reset (rs)

Clears the latest run results from the .tdb cache while keeping baselines intact.

```bash
reg-rs reset [-p <pattern>]
```

---

## migrate (m)

Converts legacy `.tdb` (SQLite) tests to the recommended `.rgt` text format. See [[Test Format]] for details on both formats.

```bash
reg-rs migrate [-p <pattern>]
```

---

## status (s)

Starts a web server for real-time test monitoring. See [[Web Status Server]] for full details.

```bash
reg-rs status [-p <pattern>] [-l <port>]
```

| Flag | Description |
|------|-------------|
| `-p <pattern>` | Filter which tests to monitor |
| `-l <port>` | HTTP port (default: 4740) |

---

## analyze (a)

Uses AI (Claude) to analyze test failures and suggest fixes. Requires `ANTHROPIC_API_KEY`. See [[AI Features]] for details.

```bash
reg-rs analyze [-p <pattern>]
```

---

## complete

Outputs test names for shell tab completion. Used internally by [[Shell Aliases]].

```bash
reg-rs complete [-p <prefix>]
```
