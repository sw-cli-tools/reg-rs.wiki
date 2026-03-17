# Configuration

## Data Directory

reg-rs needs a directory to store test files. It auto-discovers this location using the following sequence:

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '16px', 'primaryColor': '#4a90d9', 'primaryTextColor': '#ffffff', 'lineColor': '#333333'}}}%%
flowchart TD
    A["Check REG_RS_DATA_DIR\nenvironment variable"] --> B{Set?}
    B -- Yes --> C["Use that path"]
    B -- No --> D["Check ./work/reg-rs/"]
    D --> E{Exists?}
    E -- Yes --> F["Use ./work/reg-rs/"]
    E -- No --> G["Check current directory\nfor .rgt or .tdb files"]
    G --> H{Found?}
    H -- Yes --> I["Use current directory"]
    H -- No --> J["Use ~/.local/reg-rs/"]

    style A fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
    style C fill:#52b788,stroke:#2d6a4f,color:#ffffff
    style D fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
    style F fill:#52b788,stroke:#2d6a4f,color:#ffffff
    style G fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
    style I fill:#52b788,stroke:#2d6a4f,color:#ffffff
    style J fill:#52b788,stroke:#2d6a4f,color:#ffffff
    style B fill:#e9c46a,stroke:#b08b2e,color:#333333
    style E fill:#e9c46a,stroke:#b08b2e,color:#333333
    style H fill:#e9c46a,stroke:#b08b2e,color:#333333
```

The directory is created automatically if it doesn't exist.

### Convention-Based Layout

The recommended project layout uses `./work/reg-rs/` within your repository:

```
my-project/
  src/
  work/
    reg-rs/           <-- data directory (auto-discovered)
      my_test.rgt
      my_test.out
      my_test.err
      my_test.tdb     <-- gitignored
      my_test.lock    <-- gitignored
```

## Environment Variables

| Variable | Purpose | Example |
|----------|---------|---------|
| `REG_RS_DATA_DIR` | Override data directory location | `/path/to/tests` |
| `ANTHROPIC_API_KEY` | API key for AI features (create -D, analyze) | `sk-ant-...` |
| `REG_RS_AI_MODEL` | Override AI model (default: `claude-sonnet-4-20250514`) | `claude-haiku-4-5-20251001` |

## Pattern Matching

Most commands accept a `-p <pattern>` flag to filter tests. Pattern matching is **substring-based** -- a test matches if its name contains the pattern string.

```bash
# Matches: api_list, api_create, test_api_v2
reg-rs run -p api

# Matches: version_check
reg-rs show -p version
```

## Verbosity

Several commands support verbosity levels via repeated `-v` flags:

| Level | Flag | Effect |
|-------|------|--------|
| Default | (none) | Minimal output |
| Verbose | `-v` | More detail (test names, categories) |
| Very verbose | `-vv` | Full detail (diffs, baselines) |
| Maximum | `-vvv` | Everything (report command only) |

Quiet mode (`-q`) suppresses non-essential output.

## Debug and Logging

| Flag | Effect |
|------|--------|
| `-d` | Print debug information to stderr |
| `-l` | Write logs to a file (via `env_logger`) |

## Timeouts

The default command timeout is **300 seconds** (5 minutes). Override per-test in the `.rgt` spec:

```toml
timeout = 60
```

Or at creation time:

```bash
reg-rs create -t slow_test -c "long-running-cmd" --timeout 600
```

## Recommended .gitignore

Add these to your `.gitignore` to keep binary cache and lock files out of version control:

```gitignore
# reg-rs runtime files
*.tdb
*.lock
```

The `.rgt`, `.out`, and `.err` files should be committed -- they are your test specs and baselines.
