# Shell Aliases

reg-rs provides a shell script with short aliases and tab completion for faster workflows.

## Setup

Source the alias script in your shell:

```bash
source /path/to/reg-rs/bin/source-rg.sh
```

Add this to your `.bashrc` or `.zshrc` for permanent use.

## Available Aliases

| Alias | Command | Purpose |
|-------|---------|---------|
| `rnrg` | `reg-rs run` | Run tests (defaults to `.rgt` pattern) |
| `adrg` | `reg-rs create` | Create a new test |
| `lsrg` | `reg-rs list` | List tests |
| `shrg` | `reg-rs show` | Show test details |
| `uprg` | `reg-rs rebase` | Update baseline (accept latest output) |
| `rsrg` | `reg-rs reset` | Reset test results |
| `rmrg` | `reg-rs remove` | Remove a test |
| `strg` | `reg-rs status` | Start web status server |
| `mgrg` | `reg-rs migrate` | Migrate .tdb to .rgt |
| `hlrg` | `reg-rs --help` | Show help |

## Tab Completion

The alias script includes tab completion for both Zsh and Bash. It uses `reg-rs complete` internally to suggest test names:

```bash
# Type a partial name and press Tab
rnrg -p api<TAB>
# Completes to matching test names: api_list, api_create, api_health
```

## Examples

```bash
# Quick create and run cycle
adrg -t check_version -c "myapp --version"
rnrg

# Show details of a failing test, then rebase
shrg -p check_version -v
uprg -p check_version

# Monitor tests live
strg -p my_project
```

## Source

The alias script is at [bin/source-rg.sh](https://github.com/sw-cli-tools/reg-rs/blob/main/reg-rs/bin/source-rg.sh) in the repository.
