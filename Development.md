# Development

Build, test, lint, and contribute to Autopsy.

---

## Prerequisites

- **Rust 1.88+** ([rustup](https://rustup.rs/) recommended)
- Git
- A terminal with Unicode support (for TUI testing)

No system libraries are required — all dependencies are pure Rust or vendored.

---

## Clone

```sh
git clone https://github.com/Kodjaoglanian/autopsy.git
cd autopsy
```

---

## Build

### Debug build (fast compilation)

```sh
cargo build
```

### Release build (optimized)

```sh
cargo build --release
# or
make build
```

The release profile is aggressively optimized:

```toml
[profile.release]
opt-level = 3
lto = true
codegen-units = 1
strip = true
panic = "abort"
```

---

## Run

```sh
cargo run
# or
make run
```

This launches the collector and TUI together. Send telemetry to `localhost:4317` (gRPC), `localhost:4318` (HTTP), or `localhost:8125` (StatsD) to see data appear.

---

## Test

### Standard tests

```sh
cargo test
```

### With cargo-nextest (faster, parallel)

```sh
cargo install cargo-nextest
cargo nextest run
# or
make test
```

The Makefile auto-detects `cargo-nextest` and falls back to `cargo test` if not installed.

### Test coverage

The test suite covers:

| Module | Tests |
|--------|-------|
| `state::ring_buffer` | Eviction, snapshot, clear |
| `state::traces` | Grouping, filtering, parent/child |
| `state::logs` | Fingerprinting, grouping, filtering |
| `state::metrics` | Series isolation, retention, naming |
| `state::catalog` | Observation, sorting, dedup |
| `state::analytics` | Percentiles, health classification, scoring, dependencies |
| `state::mod` | Send+Sync, ingestion counters |
| `collector::convert` | Hex IDs, resource metadata, attribute conversion |
| `collector::statsd` | Counters, gauges, timers, tags, sample rates, multiline |
| `update` | Asset matching per target, unsupported targets |
| `tui` | Empty fleet rendering, global shortcuts, facet cycling |
| `tui::tabs::metrics` | Sparkline normalization |
| `state::analytics` (histograms) | Latency bucket assignment, value distribution, non-finite filtering |
| `state::logs` (structured fields) | JSON parsing, flattening, key=value search |
| `tail` | Level parsing, truncation |
| `notify` | Critical transition detection |

---

## Lint

```sh
cargo clippy --all-targets -- -D warnings
# or
make lint
```

The crate enforces strict clippy settings:

```rust
#![deny(clippy::all)]
#![warn(clippy::pedantic)]
```

Selected pedantic lints are allowed for ergonomic reasons (see `src/main.rs` for the full allow list).

---

## Format

```sh
cargo fmt
# or
make fmt
```

Verify without modifying:

```sh
cargo fmt --all -- --check
```

Formatting is enforced in CI.

---

## Type check

```sh
cargo check
# or
make check
```

---

## Documentation

```sh
cargo doc --no-deps --open
# or
make doc
```

All public structs and functions have `rustdoc` comments.

---

## Disk hygiene

Rust `target/` directories can grow very large (several GB). Clean all build artifacts:

```sh
make clean
```

This runs:
- `cargo clean`
- `rm -rf target`
- Removes `*.tmp`, `*.log`, `*.rs.bk` files
- Removes `.tmp/` directories

Run this after heavy development to reclaim disk space.

---

## Project structure

```
autopsy/
├── src/
│   ├── main.rs              # Entry point, CLI dispatch, collector + TUI launch
│   ├── cli.rs               # clap CLI definition
│   ├── update.rs            # Self-update via self_update crate
│   ├── tail.rs              # Live tail mode (stdout streaming)
│   ├── export.rs            # Session export to JSON
│   ├── notify.rs            # Desktop notifications for critical services
│   ├── collector/
│   │   ├── mod.rs           # Collector orchestration
│   │   ├── otlp_grpc.rs     # gRPC OTLP server (tonic)
│   │   ├── otlp_http.rs     # HTTP OTLP server (axum)
│   │   ├── statsd.rs        # StatsD UDP listener
│   │   └── convert.rs       # OTLP → internal type conversion
│   ├── state/
│   │   ├── mod.rs           # SharedState, TelemetryState
│   │   ├── ring_buffer.rs   # Bounded ring buffer
│   │   ├── traces.rs        # SpanRecord, TraceGroup, TraceStore
│   │   ├── logs.rs          # LogRecord, LogGroup, LogStore, fingerprinting
│   │   ├── metrics.rs       # MetricPoint, MetricSeries, MetricStore
│   │   ├── catalog.rs       # ServiceCatalog, ResourceMetadata
│   │   └── analytics.rs     # Health, scoring, dependencies, stats, histograms
│   └── tui/
│       ├── mod.rs           # Event loop, key handling, layout
│       ├── app.rs           # App state, FleetSnapshot, tabs, filters
│       ├── components.rs    # Shared UI components (filter bar, footer, overlays)
│       └── tabs/
│           ├── mod.rs       # Tab module
│           ├── overview.rs  # Fleet overview
│           ├── services.rs  # Service catalog
│           ├── traces.rs    # Trace explorer with waterfall
│           ├── logs.rs      # Log explorer
│           ├── metrics.rs   # Metric explorer with sparklines
│           └── dependencies.rs # Dependency graph
├── .github/workflows/
│   ├── ci.yml               # Format, lint, test
│   └── release.yml          # Matrix build and release
├── Cargo.toml
├── Makefile
├── install.sh               # Linux/macOS installer
├── install.ps1              # Windows installer
├── clippy.toml
├── rustfmt.toml
├── AGENTS.md
└── README.md
```

---

## Coding conventions

1. **No unsafe code** — `#![forbid(unsafe_code)]` at the crate root
2. **No panics** — use `anyhow` for application errors, `thiserror` for library errors
3. **No mocked data** — the collector implements real protocols; tests use real data structures
4. **Document all public items** — `rustdoc` comments on every public struct, function, and enum
5. **Run `cargo fmt`** before committing
6. **Run `cargo clippy -- -D warnings`** before committing
7. **Write tests** for new functionality — in-module `#[cfg(test)] mod tests`
8. **Conventional commits** — `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`
9. **No AI attribution in commits** — plain commit messages only
10. **Test new features** — add tests in the same module's `#[cfg(test)] mod tests` block

---

## Release process

Releases are automated via GitHub Actions:

1. Tag a release: `git tag -a v1.2.0 -m "Autopsy v1.2.0"`
2. Push the tag: `git push origin v1.2.0`
3. The `release.yml` workflow builds for all targets and uploads assets
4. `autopsy update` picks up the new release automatically

See [[CI-CD]] for details.

---

## See also

- [[Architecture]] — understand the codebase structure
- [[CI-CD]] — CI and release pipelines
- [[State Management]] — internal data structures
