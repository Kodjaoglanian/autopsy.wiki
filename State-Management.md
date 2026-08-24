# State Management

Autopsy stores all telemetry in memory using bounded ring buffers and a lightweight service catalog. This page covers the internal data structures, retention policies, and memory characteristics.

---

## Overview

```
SharedState
  └── Arc<RwLock<TelemetryState>>
        ├── TraceStore       (RingBuffer<SpanRecord>)
        ├── MetricStore      (HashMap<series_key, RingBuffer<MetricPoint>>)
        ├── LogStore         (RingBuffer<LogRecord>)
        ├── ServiceCatalog   (HashMap<display_name, ServiceRecord>)
        ├── spans_received   (u64 lifetime counter)
        ├── metrics_received (u64 lifetime counter)
        ├── logs_received    (u64 lifetime counter)
        └── latest_timestamp (u64)
```

All access goes through a single `RwLock`. The collector acquires write locks; the TUI acquires read locks to snapshot data for rendering.

---

## Ring buffers

**File:** `src/state/ring_buffer.rs`

The `RingBuffer<T>` is a fixed-capacity `VecDeque<T>` that evicts the oldest entry when full:

```rust
pub fn push(&mut self, item: T) {
    if self.buf.len() >= self.capacity {
        self.buf.pop_front();  // evict oldest
    }
    self.buf.push_back(item);  // insert newest
}
```

### Capacity limits

| Signal | Capacity | Constant | Eviction |
|--------|----------|----------|----------|
| Spans | 50,000 | `MAX_SPANS` | Oldest span dropped |
| Logs | 50,000 | `MAX_LOGS` | Oldest log dropped |
| Metric points (per series) | 2,048 | `MAX_METRIC_POINTS` | Oldest point dropped per series |

### Memory characteristics

- **Bounded:** Memory usage is capped regardless of ingestion rate
- **O(1) push:** Insertion is constant time
- **O(n) snapshot:** Cloning the buffer is linear in the number of retained items
- **No allocation on push:** The `VecDeque` is pre-allocated to capacity

### Why not lock-free?

The ring buffer is protected by a `Mutex` (inside the `RwLock`). This is sufficient because:
- Critical sections are short (push is O(1))
- Contention is low (one writer, one reader that snapshots at 4Hz)
- Lock-free structures would add complexity without measurable benefit at these scales

---

## Trace store

**File:** `src/state/traces.rs`

### SpanRecord

```rust
struct SpanRecord {
    trace_id: String,          // hex-encoded
    span_id: String,           // hex-encoded
    parent_span_id: Option<String>,
    name: String,
    resource: ResourceMetadata,
    start_time_unix_nano: u64,
    end_time_unix_nano: u64,
    attributes: Vec<(String, String)>,
    status_code: i32,          // 0=unset, 1=ok, 2=error
    status_message: String,
}
```

### TraceGroup

Spans are grouped by `trace_id` for the Traces tab:

```rust
struct TraceGroup {
    trace_id: String,
    spans: Vec<SpanRecord>,    // sorted by start time
    start_time_unix_nano: u64, // min across spans
    end_time_unix_nano: u64,   // max across spans
    span_count: usize,
    has_error: bool,           // any span with status_code == 2
}
```

Trace groups are sorted newest-first by start time.

---

## Log store

**File:** `src/state/logs.rs`

### LogRecord

```rust
struct LogRecord {
    time_unix_nano: u64,
    level: LogLevel,           // Trace, Debug, Info, Warn, Error, Fatal, Unknown
    resource: ResourceMetadata,
    body: String,
    fingerprint: String,       // computed on insert
    attributes: Vec<(String, String)>,
}
```

### Fingerprinting

Similar log messages are grouped by a fingerprint that normalizes variable parts:

- **Numbers** → `#` (e.g., `error code 404` → `error code #`)
- **Hex strings** (`0x...`) → `0x#` (e.g., `address 0x7fff1234` → `address 0x#`)

This means `error code 404 at line 12` and `error code 500 at line 99` share the same fingerprint and are grouped together.

### LogGroup

```rust
struct LogGroup {
    fingerprint: String,
    representative: String,     // most recent message
    level: LogLevel,            // most recent level
    resource: ResourceMetadata,
    count: usize,               // occurrence count
    first_time_unix_nano: u64,
    last_time_unix_nano: u64,
    attributes: Vec<(String, String)>,
}
```

Groups are keyed by `(display_name, fingerprint)` so the same message from different services is not merged.

---

## Metric store

**File:** `src/state/metrics.rs`

### MetricPoint

```rust
struct MetricPoint {
    name: String,
    kind: String,              // counter, gauge, histogram, timer, summary
    value: f64,
    time_unix_nano: u64,
    resource: ResourceMetadata,
    attributes: Vec<(String, String)>,  // labels
}
```

### Series key

Each distinct metric series is identified by:

```
series_key = "{display_name}\x1f{name}\x1f{sorted_labels}"
```

Where `\x1f` is the ASCII unit separator (0x1F). Labels are sorted for deterministic keys.

### MetricSeries

```rust
struct MetricSeries {
    key: String,
    name: String,
    kind: String,
    resource: ResourceMetadata,
    attributes: Vec<(String, String)>,
    points: Vec<MetricPoint>,   // oldest-first
}
```

Each series has its own ring buffer with a capacity of 2,048 points.

---

## Service catalog

**File:** `src/state/catalog.rs`

The catalog is the **lifetime** registry of discovered services. Unlike the signal stores, it is never evicted.

### ServiceRecord

```rust
struct ServiceRecord {
    resource: ResourceMetadata,
    first_seen: u64,
    last_seen: u64,
    spans_received: u64,       // lifetime counter
    metrics_received: u64,
    logs_received: u64,
    span_errors: u64,
    log_errors: u64,
}
```

### Keying

Services are keyed by `ResourceMetadata::display_name()`:
- With namespace: `namespace/service`
- Without namespace: `service`

This ensures identically named services in different namespaces remain separate.

### Resource enrichment

When a service is observed again with new resource attributes, the catalog enriches the existing record:

- Missing namespace → filled from new observation
- Missing environment → filled
- Missing version → filled
- Missing instance id → filled
- Missing host name → filled
- New attributes → appended (existing keys not overwritten)

This handles cases where different signals from the same service carry different subsets of resource attributes.

---

## SharedState

**File:** `src/state/mod.rs`

```rust
struct SharedState {
    inner: Arc<RwLock<TelemetryState>>,
}
```

`SharedState` is `Clone` (cheap — just bumps the `Arc` refcount). The collector and TUI each hold a clone.

### Lock semantics

- `read()` → `Option<RwLockReadGuard>` — returns `None` if poisoned
- `write()` → `Option<RwLockWriteGuard>` — returns `None` if poisoned

Poisoned locks (from a panic in a lock holder) return `None` instead of propagating the poison. This is a deliberate choice: a panic in one subsystem should not crash the other.

### Ingestion methods

```rust
state.ingest_spans(spans)    // traces + catalog update
state.ingest_metrics(points) // metrics + catalog update
state.ingest_logs(records)   // logs + catalog update
```

Each method updates the service catalog atomically with the signal store, under the same write lock.

---

## Snapshot frequency

The TUI refreshes its immutable `FleetSnapshot` at most **4 times per second** (every 250ms), regardless of the 60fps render rate:

```rust
const SNAPSHOT_INTERVAL: Duration = Duration::from_millis(250);
```

This decouples rendering from state access:
- The write lock is held only during ingestion (short)
- The read lock is held only during snapshot (short)
- Rendering (60fps) never touches the lock — it reads from the snapshot

---

## Clearing state

```rust
state.clear()  // clears all stores, catalog, and counters
```

This is not currently exposed in the TUI, but is available programmatically.

---

## See also

- [[Architecture]] — how state fits into the overall design
- [[Health and Scoring]] — how retained data drives health classification
- [[Collector Reference]] — how signals enter the state
