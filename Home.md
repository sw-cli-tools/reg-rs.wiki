# reg-rs

**reg-rs** (pronounced "regress") is a command-line tool for creating, running, and reporting on regression tests. It captures command output and exit codes as golden baselines, then compares subsequent runs to detect regressions.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '16px', 'primaryColor': '#4a90d9', 'primaryTextColor': '#ffffff', 'lineColor': '#333333', 'secondaryColor': '#f0f0f0', 'tertiaryColor': '#e8e8e8'}}}%%
flowchart LR
    A["reg-rs create"] --> B["Baseline\n.rgt + .out + .err"]
    B --> C["reg-rs run"]
    C --> D{"Diff?"}
    D -- No --> E["PASS"]
    D -- Yes --> F["FAIL"]
    F --> G["reg-rs report"]
    F --> H["reg-rs rebase"]
    H --> B

    style A fill:#2d6a4f,stroke:#1b4332,color:#ffffff
    style B fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
    style C fill:#2d6a4f,stroke:#1b4332,color:#ffffff
    style D fill:#e9c46a,stroke:#b08b2e,color:#333333
    style E fill:#52b788,stroke:#2d6a4f,color:#ffffff
    style F fill:#e76f51,stroke:#b84a3a,color:#ffffff
    style G fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
    style H fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
```

## Key Features

- **Golden-file regression testing** for any CLI command
- **Git-friendly text format** (.rgt TOML + .out/.err baselines)
- **AI-powered** test creation and failure analysis via Claude
- **Real-time web dashboard** with live SSE updates
- **Parallel test execution** for faster feedback
- **Output preprocessing** and multiple diff modes (text, JSON, unordered lines)
- **Shell aliases** with tab completion for rapid workflows

## Wiki Pages

| Page | Description |
|------|-------------|
| [[Getting Started]] | Installation, quick start, and first test |
| [[Commands]] | Complete CLI command reference |
| [[Test Format]] | The .rgt spec, baselines, and diff modes |
| [[Architecture]] | Crate structure, data flow, and design |
| [[Configuration]] | Data directory discovery, environment variables |
| [[AI Features]] | AI-powered test creation and failure analysis |
| [[Web Status Server]] | Real-time monitoring dashboard |
| [[Shell Aliases]] | Shell integration and tab completion |
| [[Testing]] | Unit tests, integration tests, and dogfooding |
| [[Benchmarking]] | Criterion benchmarks and performance measurement |
| [[Development]] | Contributing, testing, and code quality |

## Quick Example

```bash
# Create a regression test
reg-rs create -t version_check -c "myapp --version"

# Run all tests
reg-rs run

# See what failed
reg-rs report -v

# Accept new output as baseline
reg-rs rebase -p version_check
```

## Links

- [Source Code](https://github.com/sw-cli-tools/reg-rs)
- [Issue Tracker](https://github.com/sw-cli-tools/reg-rs/issues)
