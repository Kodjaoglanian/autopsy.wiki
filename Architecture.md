# Architecture

Autopsy is a single binary that runs three concurrent subsystems: a CLI router, a telemetry collector, and a TUI client.

---

## High-level design

```
┌─────────────────────────────────────────────────────┐
│                    autopsy binary                    │
│                                                      │
│  ┌──────────┐    ┌─────────────┐    ┌────────────┐  │
│  │ CLIRouter │───▶│  Collector  │───▶│ SharedState│  │
│  │ (clap)    │    │  (Tokio)    │    │ (RwLock)   │  │
│  └──────────┘    └──────┬──────┘    └─────┬──────┘  │
│                         │                  │         │
│                         │   ┌──────────────┘         │
│                         │   │                        │
│                    ┌────▼───▼────┐                   │
│                    │    TUI      │                   │
│                    │  (ratatui)  │                   │
│                    │  60fps main │                   │
│                    │   thread    │                   │
│                    └─────────────┘                   │
└─────────────────────────────────────────────────────┘
```

---

## 1. CLI Router (`clap`)

**File:** `src/cli.rs`, `src/main.rs`

The entry point parses command-line arguments using `clap` derive:

- **No arguments** → launches the collector + TUI (default mode)
- `autopsy update` → triggers the self-updater and exits
- `autopsy tail` → live-streams incoming telemetry to stdout without launching the TUI (supports `--service`, `--signal`, `--level` filters)
- `autopsy export` → serializes the full in-memory state to a JSON file (supports `--output`, `--pretty`)
- `--grpc-addr`, `--http-addr`, `--statsd-addr` → override bind addresses (global flags)

The router is intentionally minimal — all complexity lives in the collector and TUI subsystems.

---

## 2. Collector (background Tokio tasks)

**Files:** `src/collector/mod.rs`, `src/collector/otlp_grpc.rs`, `src/collector/otlp_http.rs`, `src/collector/statsd.rs`, `src/collector/convert.rs`

The collector spawns three independent Tokio tasks that listen on standard ports:

### gRPC OTLP (port 4317)

Uses `tonic` to serve the OpenTelemetry Protocol over HTTP/2. Implements the three standard gRPC services:

- `opentelemetry.proto.collector.trace.v1.TraceService`
- `opentelemetry.proto.collector.metrics.v1.MetricsService`
- `opentelemetry.proto.collector.logs.v1.LogsService`

Accepts protobuf-encoded payloads. Each incoming request is decoded via `prost` and converted to internal types by `convert.rs`.

### HTTP OTLP (port 4318)

Uses `axum` to serve the three HTTP OTLP endpoints:

| Path | Signal |
|------|--------|
| `POST /v1/traces` | Traces |
| `POST /v1/metrics` | Metrics |
| `POST /v1/logs` | Logs |

Accepts both `application/x-protobuf` (binary protobuf) and `application/json` (JSON-encoded OTLP). The content type is sniffed from the `Content-Type` header.

### StatsD UDP (port 8125)

Uses `tokio::net::UdpSocket` to listen for StatsD line-protocol datagrams. Supports:

- Counters (`c`)
- Gauges (`g`)
- Timers (`ms`)
- Histograms (`h`)
- Distributions (`d`)
- Sample rates (`@0.5`)
- Tags (`#service:api,env:prod`)

Service identity is extracted from tags: `service`, `service.name`, or `app` for the service name; `env`, `environment`, or `deployment.environment.name` for the environment; `host` or `host.name` for the host. Untagged metrics are grouped under the `statsd` service.

### Conversion layer (`convert.rs`)

Translates OTLP protobuf types into internal state types:

- `Resource` → `ResourceMetadata` (extracts `service.name`, `service.namespace`, `deployment.environment.name`, `service.version`, `service.instance.id`, `host.name`, plus all remaining attributes)
- `Span` → `SpanRecord`
- `LogRecord` → `LogRecord`
- `Metric` / `DataPoint` → `MetricPoint`

All conversions are fallible-safe: malformed payloads are skipped, not panicked.

---

## 3. Shared State (in-memory)

**Files:** `src/state/mod.rs`, `src/state/catalog.rs`, `src/state/traces.rs`, `src/state/logs.rs`, `src/state/metrics.rs`, `src/state/ring_buffer.rs`, `src/state/analytics.rs`

The `SharedState` struct is the central hub:

```
SharedState
  └── Arc<RwLock<TelemetryState>>
        ├── TraceStore      (RingBuffer<SpanRecord>, max 50,000)
        ├── MetricStore     (HashMap<series_key, RingBuffer<MetricPoint>>, max 2,048/series)
        ├── LogStore        (RingBuffer<LogRecord>, max 50,000)
        ├── ServiceCatalog  (HashMap<display_name, ServiceRecord>)
        ├── spans_received: u64
        ├── metrics_received: u64
        ├── logs_received: u64
        └── latest_timestamp: u64
```

### Ring buffers

Each signal store uses a `RingBuffer<T>` — a fixed-capacity `VecDeque` that evicts the oldest entry when full. This bounds memory usage regardless of ingestion rate:

| Signal | Capacity | Eviction |
|--------|----------|----------|
| Spans | 50,000 | Oldest span dropped |
| Logs | 50,000 | Oldest log dropped |
| Metric points (per series) | 2,048 | Oldest point dropped per series |

### Service catalog

The `ServiceCatalog` maintains lightweight lifetime counters per discovered service — it does **not** retain raw signals. Even after ring buffers evict old data, the catalog keeps:

- First seen / last seen timestamps
- Total spans, metrics, logs received
- Total span errors, log errors
- Representative resource metadata (enriched over time)

Services are keyed by namespace-qualified display name (`namespace/service`) so identically named services remain isolated across namespaces.

### Analytics

The `analytics.rs` module computes derived views from snapshots:

- `service_summaries()` — per-service health, RED indicators, latency percentiles, throughput, health score
- `dependencies()` — cross-service edges inferred from parent/child span relationships
- `metric_stats()` — Welford's online algorithm for numerically stable min/mean/max/stddev
- `global_summary()` — fleet-wide totals and weighted p95
- `Histogram` — fixed-bucket latency histograms and equal-width value distributions for metrics, services, traces, and dependencies detail views
- `parse_json_fields()` — flattens JSON log bodies into dot-notated key=value pairs for structured field search

See [[Health and Scoring]] for the classification algorithm.

---

## 4. TUI Client (main thread, 60fps)

**Files:** `src/tui/mod.rs`, `src/tui/app.rs`, `src/tui/components.rs`, `src/tui/tabs/*.rs`

The TUI runs on the main thread with a locked 60fps frame rate (16ms interval).

### Event loop

```
loop {
    1. refresh_snapshot()   — at most 4x/second, clone state under read lock
    2. terminal.draw()      — render current frame
    3. event::poll(remaining) — non-blocking input poll for the rest of 16ms
    4. handle_key()         — dispatch input
}
```

### FleetSnapshot

The TUI never holds the state lock during rendering. Instead, `refresh_snapshot()` clones an immutable `FleetSnapshot` at most 4 times per second:

```rust
struct FleetSnapshot {
    services: Vec<ServiceSummary>,
    traces: Vec<TraceGroup>,
    log_groups: Vec<LogGroup>,
    logs: Vec<LogRecord>,
    metrics: Vec<MetricSeries>,
    dependencies: Vec<DependencyEdge>,
    service_names: Vec<String>,
    environments: Vec<String>,
    latest_timestamp: u64,
}
```

This decouples rendering from ingestion — the collector can write at full speed while the TUI renders from a consistent snapshot.

### Workspaces

Six tabs, each with a dedicated renderer:

| Tab | File | Purpose |
|-----|------|---------|
| Overview | `tabs/overview.rs` | Fleet health summary, active issues |
| Services | `tabs/services.rs` | Service catalog with RED indicators |
| Traces | `tabs/traces.rs` | Trace list with waterfall and span details |
| Logs | `tabs/logs.rs` | Fingerprinted log groups or raw events |
| Metrics | `tabs/metrics.rs` | Metric series with sparklines and stats |
| Dependencies | `tabs/dependencies.rs` | Inferred call graph with edge metrics |

### Layout

The TUI uses a vertical layout:

```
┌─────────────────────────────────────┐
│ Tab bar (3 rows)                    │
├─────────────────────────────────────┤
│ Filter bar (3 rows)                 │
├─────────────────────────────────────┤
│                                     │
│ Active workspace content (min 3)    │
│                                     │
├─────────────────────────────────────┤
│ Status bar (1 row)                  │
└─────────────────────────────────────┘
```

Detail panes and overlays (help, service picker, command palette) render on top of the content area.

### Input modes

The TUI has four input modes:

| Mode | Trigger | Behavior |
|------|---------|----------|
| Normal | Default | Navigation keys, tab switching, filters |
| Search | `/` | Text input for workspace search |
| ServicePicker | `s` | Filterable service list overlay |
| CommandPalette | `:` | Fuzzy command search overlay |

### Desktop notifications

**File:** `src/notify.rs`

When a service transitions to Critical health state, Autopsy sends a cross-platform desktop notification:
- **Linux:** `notify-send` (libnotify)
- **macOS:** `osascript` (display notification)
- **Windows:** PowerShell toast via `System.Windows.Forms`

Notifications are triggered during snapshot refresh and track which services were already critical to avoid duplicate alerts.

---

## 5. Self-update

**File:** `src/update.rs`

The `autopsy update` command uses the `self_update` crate to:

1. Query `https://api.github.com/repos/Kodjaoglanian/autopsy/releases`
2. Find the latest release compatible with the current version
3. Match the release asset by target triple (e.g., `autopsy-x86_64-unknown-linux-gnu.tar.gz`)
4. Download, extract, and replace the running binary in place

Asset names follow the `autopsy-<target-triple>.<archive>` convention so the `self_update` matcher finds them at step 1 (full target substring match).

---

## 6. Live tail mode

**File:** `src/tail.rs`

The `autopsy tail` subcommand runs the collector without the TUI and streams incoming telemetry to stdout in real-time. It supports filtering by service name (`--service`), signal type (`--signal all|logs|traces|metrics`), and minimum log level (`--level`). A cursor tracks the latest seen timestamp per signal type to avoid re-printing old data. Ctrl+C stops the stream.

## 7. Session export

**File:** `src/export.rs`

The `autopsy export` subcommand runs the collector briefly, snapshots the full in-memory state, and writes it to a JSON file. The export includes services, traces, logs, metrics, dependencies, and a global summary. Use `--output <path>` to specify a filename and `--pretty` for human-readable formatting.

---

## Design principles

1. **Zero config** — sensible defaults, everything works out of the box
2. **No mocked data** — the collector implements real protocols; the TUI consumes real state
3. **No panics** — `thiserror` and `anyhow` for error handling; malformed payloads are skipped
4. **Zero unsafe code** — `#![forbid(unsafe_code)]` at the crate root
5. **Bounded memory** — ring buffers cap retention; the catalog keeps only counters
6. **Decoupled rendering** — the TUI renders from immutable snapshots, never holding locks during draw
7. **Structured log fields** — JSON log bodies are parsed into searchable key=value pairs
8. **Real histograms** — latency and value distributions visualized as ASCII bar charts
9. **Desktop notifications** — critical service transitions trigger OS-native alerts

---

## See also

- [[State Management]] — ring buffers and catalog internals
- [[Collector Reference]] — protocol details and parsing
- [[TUI Guide]] — workspaces, keybindings, and overlays
- [[Development]] — build and contribute
