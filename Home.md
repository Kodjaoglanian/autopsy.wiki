# Autopsy

**A hyper-optimized, zero-config local observability TUI and telemetry collector.**

Autopsy ingests **OpenTelemetry** (Traces, Metrics, Logs) via gRPC and HTTP, plus **StatsD** UDP, and renders a highly responsive terminal UI for debugging microservices — all in a single lightweight binary with zero external dependencies.

---

## Why Autopsy?

| Problem | Autopsy's answer |
|---------|-----------------|
| Observability tools are heavy, expensive, or cloud-only | Single binary, zero config, runs locally |
| Setting up Jaeger + Prometheus + Loki takes hours | `autopsy` — one command, done |
| No visibility into multi-service interactions locally | Service catalog, dependency graph, fleet health |
| TUI tools feel sluggish | Locked 60fps rendering with bounded snapshots |

---

## What it does

- **Ingests real telemetry** — OTLP gRPC (4317), OTLP HTTP protobuf + JSON (4318), StatsD UDP (8125)
- **Discovers services automatically** — from `service.name`, `service.namespace`, environment, version, instance, and host resource attributes
- **Calculates fleet health** — RED indicators (Rate, Errors, Duration), health score 0-100, throughput, p50/p95/p99 latency
- **Infers dependencies** — cross-service call graph from parent/child span relationships, with ASCII service map view
- **Real histograms** — ASCII bar charts showing latency and value distributions in detail views
- **Structured log fields** — JSON log bodies parsed into searchable key=value pairs
- **Live tail mode** — `autopsy tail` streams telemetry to stdout without the TUI
- **Session export** — `autopsy export` saves the full in-memory state to JSON
- **Desktop notifications** — alerts when services transition to Critical health
- **Groups logs by fingerprint** — similar error stacks collapse into occurrence-counted groups
- **Filters globally** — by service, environment, time range, errors-only, and case-insensitive search
- **Self-updates** — `autopsy update` pulls the latest binary from GitHub Releases
- **Bounded memory** — ring buffers retain the most recent signals; the service catalog keeps lightweight lifetime counters
- **Zero unsafe code** — `#![forbid(unsafe_code)]` enforced at the crate root

---

## Quick install

**Linux / macOS:**
```sh
curl -fsSL https://raw.githubusercontent.com/Kodjaoglanian/autopsy/main/install.sh | sh
```

**Windows (PowerShell):**
```powershell
irm https://raw.githubusercontent.com/Kodjaoglanian/autopsy/main/install.ps1 | iex
```

**Cargo:**
```sh
cargo install autopsy
```

See [[Installation]] for details and prerequisites.

---

## Quick start

```sh
# Launch the TUI and collector (no arguments needed)
autopsy

# Point your OpenTelemetry exporters to localhost
# gRPC:  http://localhost:4317
# HTTP:  http://localhost:4318
# StatsD: localhost:8125

# Live-stream telemetry without the TUI
autopsy tail --service checkout-service

# Export the current session to JSON
autopsy export --pretty
```

See [[Quick Start]] for a guided walkthrough.

---

## Wiki pages

| Page | Description |
|------|-------------|
| [[Installation]] | Install methods, prerequisites, and platform notes |
| [[Quick Start]] | Get telemetry flowing in 5 minutes |
| [[Architecture]] | Single-binary design, collector, state, and TUI internals |
| [[Configuration]] | CLI flags, bind addresses, and defaults |
| [[TUI Guide]] | All workspaces, keybindings, filters, and overlays |
| [[Sending Telemetry]] | OTLP and StatsD payload formats with examples |
| [[Health and Scoring]] | How health status and score are calculated |
| [[State Management]] | Ring buffers, service catalog, and memory bounds |
| [[Collector Reference]] | gRPC, HTTP, and StatsD ingestion internals |
| [[Integrations]] | Configure exporters in Rust, Python, Node.js, Go, Java |
| [[Development]] | Build, test, lint, and contribute |
| [[CI-CD]] | GitHub Actions pipelines and release process |
| [[Troubleshooting]] | Common issues and solutions |
| [[Security]] | Security model, localhost binding, and hardening |

---

## Tech stack

| Component | Technology |
|-----------|-----------|
| Language | Rust (Edition 2021, MSRV 1.88) |
| TUI | [ratatui](https://github.com/ratatui/ratatui) + crossterm |
| CLI | [clap](https://github.com/clap-rs/clap) |
| Async | [tokio](https://github.com/tokio-rs/tokio) |
| gRPC | [tonic](https://github.com/hyperium/tonic) + [prost](https://github.com/tokio-rs/prost) |
| OTLP types | [opentelemetry-proto](https://github.com/open-telemetry/opentelemetry-rust) |
| HTTP | [axum](https://github.com/tokio-rs/axum) |
| Self-update | [self_update](https://github.com/jaemk/self_update) |
| Error handling | [thiserror](https://github.com/dtolnay/thiserror) + [anyhow](https://github.com/dtolnay/anyhow) |

---

## License

MIT
