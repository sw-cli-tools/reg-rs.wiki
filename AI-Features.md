# AI Features

reg-rs integrates with the Claude API for AI-powered test creation and failure analysis.

## Setup

Set your API key as an environment variable:

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
```

Optionally override the model (default: `claude-sonnet-4-20250514`):

```bash
export REG_RS_AI_MODEL="claude-haiku-4-5-20251001"
```

## AI Test Creation

Use the `-D` (describe) flag with `create` to generate a shell command from a natural language description:

```bash
reg-rs create -t disk_usage -D "check disk usage of /tmp in human-readable format"
```

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '16px', 'primaryColor': '#4a90d9', 'primaryTextColor': '#ffffff', 'lineColor': '#333333'}}}%%
sequenceDiagram
    participant User
    participant RegRS as reg-rs
    participant Claude as Claude API

    User->>RegRS: create -t name -D "description"
    RegRS->>Claude: Generate shell command
    Note right of Claude: Prompt includes description,<br/>optional context, system info
    Claude-->>RegRS: Shell command
    RegRS->>RegRS: Execute generated command
    RegRS->>RegRS: Store baseline
    RegRS-->>User: Test created with AI-generated command
```

### Adding Context

The `--context` flag lets you include the output of another command as additional context for the AI:

```bash
reg-rs create -t api_health \
  -D "check if the API health endpoint returns ok" \
  --context "cat config.json"
```

This pipes the output of `cat config.json` into the AI prompt so it can reference actual project configuration when generating the test command.

### How It Works

1. reg-rs sends the description (and optional context output) to the Claude API
2. Claude generates an appropriate shell command
3. reg-rs executes the generated command
4. The output is stored as the test baseline

The AI considers the system environment and the description to produce a working shell command.

## AI Failure Analysis

The `analyze` command sends test failure details to Claude for diagnosis:

```bash
reg-rs analyze -p failing_test
```

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '16px', 'primaryColor': '#4a90d9', 'primaryTextColor': '#ffffff', 'lineColor': '#333333'}}}%%
sequenceDiagram
    participant User
    participant RegRS as reg-rs
    participant Claude as Claude API

    User->>RegRS: analyze -p pattern
    RegRS->>RegRS: Gather failure context
    Note right of RegRS: Test spec, baselines,<br/>latest output, diffs
    RegRS->>Claude: Analyze these failures
    Claude-->>RegRS: Diagnosis and suggestions
    RegRS-->>User: Display analysis
```

### What Gets Sent

The analysis prompt includes:
- Test specification (command, settings)
- Expected baselines (stdout/stderr)
- Latest actual output
- Detected differences

### Use Cases

- Understanding why a test started failing after a code change
- Diagnosing flaky tests with intermittent failures
- Getting suggestions for better preprocessing to handle acceptable variation

## API Details

- **Endpoint:** `https://api.anthropic.com/v1/messages`
- **Authentication:** `x-api-key` header with `ANTHROPIC_API_KEY`
- **HTTP client:** `ureq` (synchronous)
- **Source:** [ai/](https://github.com/sw-cli-tools/reg-rs/tree/main/reg-rs-app/crates/ai/src)
