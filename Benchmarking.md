# Benchmarking

reg-rs uses [Criterion.rs](https://bheisler.github.io/criterion.rs/book/) for performance benchmarking across all component workspaces. Benchmarks measure throughput of core operations like normalization, diff computation, SQLite I/O, and test discovery.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '16px', 'primaryColor': '#4a90d9', 'primaryTextColor': '#ffffff', 'lineColor': '#333333'}}}%%
flowchart TD
    CB["cargo bench"] --> CORE["Core Benchmarks"]
    CB --> ENGINE["Engine Benchmarks"]
    CB --> CLI["CLI Benchmarks"]

    CORE --> N["normalize\ntext, JSON, lines-unordered"]
    CORE --> S["sqlite\nstore, read, query"]
    CORE --> R["rgt\nparse, write"]

    ENGINE --> D["diff\nidentical, small change,\ncompletely different"]

    CLI --> DIS["discover\nfile search, pattern matching"]

    CB --> HTML["target/criterion/\nHTML reports"]

    style CB fill:#2d6a4f,stroke:#1b4332,color:#ffffff
    style CORE fill:#e76f51,stroke:#b84a3a,color:#ffffff
    style ENGINE fill:#e9c46a,stroke:#b08b2e,color:#333333
    style CLI fill:#52b788,stroke:#2d6a4f,color:#ffffff
    style N fill:#e76f51,stroke:#b84a3a,color:#ffffff
    style S fill:#e76f51,stroke:#b84a3a,color:#ffffff
    style R fill:#e76f51,stroke:#b84a3a,color:#ffffff
    style D fill:#e9c46a,stroke:#b08b2e,color:#333333
    style DIS fill:#52b788,stroke:#2d6a4f,color:#ffffff
    style HTML fill:#4a90d9,stroke:#2c5f8a,color:#ffffff
```

## Running Benchmarks

```bash
# All benchmarks across every workspace
cargo bench

# Specific benchmark group
cargo bench normalize

# Single benchmark by name
cargo bench normalize_text_100_lines

# Only in a specific crate
cargo bench -p reg-rs-types
```

HTML reports with statistical analysis are generated in `target/criterion/`.

## Benchmark Configuration

Each benchmarked crate declares Criterion as a dev-dependency with HTML report generation:

```toml
[dev-dependencies]
criterion = { version = "0.5", features = ["html_reports"] }
tempfile = "3"

[[bench]]
name = "normalize"
harness = false
```

Setting `harness = false` tells Cargo to use Criterion's own test harness instead of the built-in one.

## Benchmark Crate Layout

Benchmarks live in two places: per-crate `benches/` directories for focused measurements, and composite `bench/` crates that aggregate related benchmarks.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '16px', 'primaryColor': '#4a90d9', 'primaryTextColor': '#ffffff', 'lineColor': '#333333'}}}%%
flowchart LR
    subgraph CORE["reg-rs-core"]
        types_b["types/benches/normalize.rs"]
        store_b["store/benches/sqlite.rs"]
        rgt_b["store-rgt/benches/rgt.rs"]
        core_bench["bench/benches/core_benchmarks.rs"]
    end

    subgraph ENGINE["reg-rs-engine"]
        diff_b["runner/benches/diff.rs"]
        engine_bench["bench/benches/engine_benchmarks.rs"]
    end

    subgraph CLI_WS["reg-rs-cli"]
        disc_b["discover/benches/discover.rs"]
        cli_bench["bench/benches/cli_benchmarks.rs"]
    end

    core_bench -.->|aggregates| types_b
    core_bench -.->|aggregates| store_b
    core_bench -.->|aggregates| rgt_b
    engine_bench -.->|aggregates| diff_b
    cli_bench -.->|aggregates| disc_b

    style types_b fill:#e76f51,stroke:#b84a3a,color:#ffffff
    style store_b fill:#e76f51,stroke:#b84a3a,color:#ffffff
    style rgt_b fill:#e76f51,stroke:#b84a3a,color:#ffffff
    style core_bench fill:#e76f51,stroke:#b84a3a,color:#ffffff
    style diff_b fill:#e9c46a,stroke:#b08b2e,color:#333333
    style engine_bench fill:#e9c46a,stroke:#b08b2e,color:#333333
    style disc_b fill:#52b788,stroke:#2d6a4f,color:#ffffff
    style cli_bench fill:#52b788,stroke:#2d6a4f,color:#ffffff
```

## Core Benchmarks

### Normalization Throughput

Measures bytes/sec for each `DiffMode` normalization path:

```rust
use criterion::{Criterion, Throughput, black_box, criterion_group, criterion_main};
use reg_rs_types::normalize::{DiffMode, apply};

fn make_text_lines(n: usize) -> String {
    (0..n)
        .map(|i| format!("Line {}: some sample text content here", i))
        .collect::<Vec<_>>()
        .join("\n")
}

fn normalize_benchmarks(c: &mut Criterion) {
    let mut group = c.benchmark_group("normalize_text");
    let input = make_text_lines(100);
    group.throughput(Throughput::Bytes(input.len() as u64));
    group.bench_function("normalize_text_100_lines", |b| {
        b.iter(|| black_box(apply(black_box(&input), &DiffMode::Text).unwrap()))
    });
    group.finish();
}

criterion_group!(benches, normalize_benchmarks);
criterion_main!(benches);
```

### SQLite I/O

Benchmarks use `iter_with_setup` to create a fresh temporary database for each iteration, isolating setup cost from the measured operation:

```rust
fn sqlite_benchmarks(c: &mut Criterion) {
    let mut group = c.benchmark_group("sqlite");
    group.sample_size(50);

    group.bench_function("store_results", |b| {
        b.iter_with_setup(
            || {
                let dir = TempDir::new().unwrap();
                let db_path = dir.path().join("bench.tdb")
                    .to_string_lossy().to_string();
                (dir, db_path)
            },
            |(_dir, db_path)| {
                let results = make_test_results();
                db::store_results(&db_path, &results,
                    StatementContext::original()).unwrap();
            },
        )
    });

    group.bench_function("read_results", |b| {
        b.iter_with_setup(
            || {
                let dir = TempDir::new().unwrap();
                let db_path = setup_db_with_results(&dir);
                (dir, db_path)
            },
            |(_dir, db_path)| {
                db::read_original_results(&db_path).unwrap();
            },
        )
    });

    group.finish();
}
```

### RGT Format I/O

Measures parse and write throughput for the `.rgt` TOML format.

## Engine Benchmarks

### Diff Algorithm

Benchmarks the diff engine across multiple scenarios and input sizes, using `Throughput::Bytes` to report bytes/sec:

```rust
fn bench_diff_identical(c: &mut Criterion) {
    let mut group = c.benchmark_group("diff_identical");
    for size in [100, 500, 1000] {
        let input = make_lines(size);
        let bytes = input.len() as u64;
        group.throughput(Throughput::Bytes(bytes));
        group.bench_function(format!("{}_lines", size), |b| {
            b.iter(|| black_box(
                reg_rs_runner::diff::get_differences(&input, &input)
            ))
        });
    }
    group.finish();
}

criterion_group!(
    benches,
    bench_diff_identical,
    bench_diff_small_change,
    bench_diff_completely_different,
    bench_diff_empty_to_content,
);
criterion_main!(benches);
```

| Benchmark Group | What It Measures |
|-----------------|-----------------|
| `diff_identical` | Best-case: no differences at 100/500/1000 lines |
| `diff_small_change` | Typical case: one changed line |
| `diff_completely_different` | Worst-case: every line differs |
| `diff_empty_to_content` | Edge case: empty baseline vs content |

## CLI Benchmarks

### Test Discovery

Measures file-system scanning and pattern-matching performance for locating `.rgt` and `.tdb` files across the auto-discovery priority order.

## Composite Benchmark Crates

Each component workspace has a `bench/` crate that aggregates all benchmark groups into a single entry point:

```rust
criterion_group!(
    normalize,
    bench_normalize_text,
    bench_normalize_json,
    bench_normalize_lines_unordered,
);

criterion_group!(rgt_io, bench_rgt_parse, bench_rgt_write);

criterion_group!(sqlite_io, bench_store_and_read_results);

criterion_main!(normalize, rgt_io, sqlite_io);
```

This allows running all benchmarks for a component with a single `cargo bench -p reg-rs-core-bench` command.

## Benchmark Patterns

### Throughput Measurement

Use `Throughput::Bytes` when benchmarking operations that process data, so Criterion reports bytes/sec alongside time:

```rust
group.throughput(Throughput::Bytes(input.len() as u64));
```

### Setup/Teardown Isolation

Use `iter_with_setup` when each iteration needs fresh state (like a temporary database). The setup closure runs outside the timed region:

```rust
group.bench_function("operation", |b| {
    b.iter_with_setup(
        || create_temp_resources(),   // not timed
        |resources| do_work(resources), // timed
    )
});
```

### Sample Size Tuning

For benchmarks with expensive setup (database creation, file I/O), reduce sample size to keep overall benchmark time reasonable:

```rust
group.sample_size(50);  // default is 100
```

### Preventing Dead Code Elimination

Always wrap inputs and outputs with `black_box` to prevent the compiler from optimizing away the benchmarked operation:

```rust
b.iter(|| black_box(apply(black_box(&input), &DiffMode::Text).unwrap()))
```

## Reading Benchmark Results

Criterion generates HTML reports in `target/criterion/` with:

- **Statistical summary** -- mean, median, standard deviation
- **Throughput** -- bytes/sec when `Throughput` is configured
- **Comparison** -- automatic comparison against previous runs, flagging regressions and improvements
- **Violin plots** -- distribution visualization of iteration times

Open `target/criterion/report/index.html` in a browser after running `cargo bench` to browse all results.

## Benchmark Summary

| Component | Benchmark File | Groups |
|-----------|---------------|--------|
| **Core** | `types/benches/normalize.rs` | normalize_text, normalize_json, normalize_lines_unordered |
| **Core** | `store/benches/sqlite.rs` | store_results, read_results |
| **Core** | `store-rgt/benches/rgt.rs` | rgt_parse, rgt_write |
| **Engine** | `runner/benches/diff.rs` | diff_identical, diff_small_change, diff_completely_different, diff_empty_to_content |
| **CLI** | `discover/benches/discover.rs` | file discovery, pattern matching |

See [[Testing]] for unit and integration tests and [[Development]] for the full pre-commit checklist.
