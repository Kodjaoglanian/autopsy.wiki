# Collector Reference

Internal reference for Autopsy's three ingestion servers: gRPC OTLP, HTTP OTLP, and StatsD UDP.

---

## Collector orchestration

**File:** `src/collector/mod.rs`

The `Collector` struct spawns three background Tokio tasks:

```rust
Collector::new(config, state).spawn().await?
```

Returns a `CollectorHandle` with `JoinHandle`s for each server:

```rust
struct CollectorHandle {
    grpc: tokio::task::JoinHandle<()>,
    http: tokio::task::JoinHandle<()>,
    statsd: tokio::task::JoinHandle<()>,
}
```

All three servers share the same `SharedState` and route parsed telemetry into it.

### CollectorConfig

```rust
struct CollectorConfig {
    grpc_addr: String,    // default: 127.0.0.1:4317
    http_addr: String,    // default: 127.0.0.1:4318
    statsd_addr: String,  // default: 127.0.0.1:8125
}
```

---

## gRPC OTLP (port 4317)

**File:** `src/collector/otlp_grpc.rs`

Uses `tonic` to serve the standard OpenTelemetry Protocol gRPC services:

| gRPC service | Method | Signal |
|-------------|--------|--------|
| `TraceService` | `Export` | Traces |
| `MetricsService` | `Export` | Metrics |
| `LogsService` | `Export` | Logs |

### Flow

1. Tonic decodes the gRPC request body as protobuf
2. `convert.rs` transforms OTLP types to internal types
3. `SharedState::ingest_spans/metrics/logs` stores the data and updates the catalog
4. An `ExportTraceServiceResponse` (empty) is returned

### Error handling

- Malformed protobuf → request fails with gRPC status `InvalidArgument`
- State lock poisoned → request fails with gRPC status `Internal`
- All other errors → request fails with gRPC status `Unknown`

No panics — errors are converted to gRPC status codes.

---

## HTTP OTLP (port 4318)

**File:** `src/collector/otlp_http.rs`

Uses `axum` to serve three HTTP POST endpoints:

| Path | Signal |
|------|--------|
| `/v1/traces` | Traces |
| `/v1/metrics` | Metrics |
| `/v1/logs` | Logs |

### Content type negotiation

| `Content-Type` | Parsing |
|----------------|---------|
| `application/x-protobuf` | Binary protobuf via `prost` |
| `application/json` | JSON via `serde_json` |
| Other | Falls back to JSON, then protobuf |

### Flow

1. Read request body bytes
2. Detect content type from `Content-Type` header
3. Decode as protobuf or JSON
4. `convert.rs` transforms to internal types
5. `SharedState::ingest_*` stores and catalogs
6. Return `200 OK` with empty response body

### Error handling

- Malformed payload → `400 Bad Request`
- State lock poisoned → `500 Internal Server Error`
- All errors are caught — no panics

---

## StatsD UDP (port 8125)

**File:** `src/collector/statsd.rs`

Uses `tokio::net::UdpSocket` to listen for datagrams.

### Flow

1. Receive UDP datagram (up to 65,535 bytes)
2. Split into newline-delimited lines
3. Parse each line as a StatsD metric
4. Convert to `MetricPoint` with `ResourceMetadata` from tags
5. `SharedState::ingest_metrics` stores and catalogs

### Line format

```
metric_name:value|type[|#tag1:val1,tag2:val2][|@sample_rate]
```

### Parsed fields

| Field | Example | Maps to |
|-------|---------|---------|
| Name | `page.views` | `MetricPoint.name` |
| Value | `1` | `MetricPoint.value` (divided by sample rate for counters) |
| Type | `c` | `MetricPoint.kind` (`counter`, `gauge`, `timer`, `histogram`, `distribution`) |
| Tags | `#service:api,env:prod` | `MetricPoint.attributes` + resource extraction |
| Sample rate | `@0.5` | `statsd.sample_rate` attribute; counter value divided |

### Service identity extraction

```
service     ← first of: service.name, service, app     (default: "statsd")
environment ← first of: deployment.environment.name, env, environment
host        ← first of: host.name, host
```

### Error handling

- Unparseable lines are silently skipped (return `None`)
- Invalid values are skipped
- UDP recv errors are logged to stderr and the loop continues

---

## Conversion layer

**File:** `src/collector/convert.rs`

### Resource metadata extraction

```rust
fn resource_metadata(resource: Option<&Resource>) -> ResourceMetadata
```

Extracts from OTLP `Resource.attributes`:

| OTLP key | Field | Fallback |
|----------|-------|----------|
| `service.name` | `service` | `"unknown"` |
| `service.namespace` | `namespace` | `None` |
| `deployment.environment.name` | `environment` | tries `deployment.environment`, then `environment` |
| `service.version` | `version` | `None` |
| `service.instance.id` | `instance_id` | `None` |
| `host.name` | `host_name` | `None` |
| All others | `attributes` | — |

### AnyValue conversion

OTLP `AnyValue` is converted to a display string:

| AnyValue kind | Display |
|---------------|---------|
| StringValue | the string |
| BoolValue | `"true"` / `"false"` |
| IntValue | the integer as string |
| DoubleValue | the float as string |
| BytesValue | `"{bytes:?}"` |
| ArrayValue | `"[N values]"` |
| KvlistValue | `"{N fields}"` |

### Span conversion

```rust
fn span_record(span: &Span, resource: &ResourceMetadata) -> SpanRecord
```

Extracts: trace id (hex), span id (hex), parent span id (hex, optional), name, start/end time, attributes, status code, status message.

### Log conversion

```rust
fn log_record(log: &LogRecord, resource: &ResourceMetadata) -> LogRecord
```

Extracts: timestamp, severity number → `LogLevel`, body (string), attributes.

The log body string is later parsed for JSON structured fields by `LogStore::add()` (see [[State Management]]). The conversion layer itself does not parse JSON — it preserves the raw body string.

### Metric conversion

Handles all OTLP metric data point types:

| OTLP type | Points generated |
|-----------|-----------------|
| Gauge | One per data point |
| Sum | One per data point |
| Histogram | One per data point (value = sum/count) |
| ExponentialHistogram | One per data point (value = sum/count) |
| Summary | One per data point (value = sum/count) |

---

## Port reference

| Protocol | Default port | Transport | Standard |
|----------|-------------|-----------|----------|
| OTLP gRPC | 4317 | TCP, HTTP/2 | OpenTelemetry |
| OTLP HTTP | 4318 | TCP, HTTP/1.1 | OpenTelemetry |
| StatsD | 8125 | UDP | StatsD/DogStatsD |

All three are the standard ports used by OpenTelemetry SDKs and StatsD clients. Most exporters default to these ports, so zero configuration is needed when running locally.

---

## See also

- [[Sending Telemetry]] — payload examples for testing
- [[Architecture]] — how the collector fits into the system
- [[State Management]] — where ingested data goes
- [[State Management]] — structured field parsing and histograms
