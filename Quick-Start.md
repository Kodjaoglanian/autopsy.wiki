# Quick Start

Get telemetry flowing into Autopsy in under 5 minutes.

---

## 1. Launch Autopsy

```sh
autopsy
```

That's it. The collector starts listening and the TUI opens immediately.

You'll see the **Overview** workspace with an empty fleet and the status bar showing `collector online`.

By default, Autopsy binds to:

| Protocol | Address | Port |
|----------|---------|------|
| OTLP gRPC | `127.0.0.1` | 4317 |
| OTLP HTTP | `127.0.0.1` | 4318 |
| StatsD UDP | `127.0.0.1` | 8125 |

> **Remote applications?** See [[Configuration#binding-to-all-interfaces]].

---

## 2. Send some telemetry

Open another terminal and send a trace via HTTP/JSON:

```sh
curl -X POST http://localhost:4318/v1/traces \
  -H "Content-Type: application/json" \
  -d '{
    "resourceSpans": [{
      "resource": {
        "attributes": [
          {"key": "service.name", "value": {"stringValue": "checkout-service"}},
          {"key": "deployment.environment.name", "value": {"stringValue": "production"}}
        ]
      },
      "scopeSpans": [{
        "spans": [{
          "traceId": "abcdef1234567890abcdef1234567890",
          "spanId": "0000000000000001",
          "name": "POST /checkout",
          "kind": 2,
          "startTimeUnixNano": "1700000000000000000",
          "endTimeUnixNano": "1700000000250000000",
          "attributes": [{"key": "http.status_code", "value": {"intValue": "200"}}]
        }]
      }]
    }]
  }'
```

Now send a log:

```sh
curl -X POST http://localhost:4318/v1/logs \
  -H "Content-Type: application/json" \
  -d '{
    "resourceLogs": [{
      "resource": {
        "attributes": [{"key": "service.name", "value": {"stringValue": "api-gateway"}}]
      },
      "scopeLogs": [{
        "logRecords": [{
          "timeUnixNano": "1700000000000000000",
          "severityNumber": 17,
          "severityText": "ERROR",
          "body": {"stringValue": "Connection timeout to database"},
          "attributes": [{"key": "error.code", "value": {"intValue": "503"}}]
        }]
      }]
    }]
  }'
```

And a StatsD metric:

```sh
echo "request.duration:42|ms|#service:api,env:production" | nc -u -w1 127.0.0.1 8125
```

---

## 3. Explore the TUI

Switch back to the Autopsy terminal. You should now see data appearing.

### Switch workspaces

| Key | Workspace | What you'll see |
|-----|-----------|-----------------|
| `1` | Overview | Fleet summary, health counts, active issues |
| `2` | Services | Service catalog with health, RED indicators, score |
| `3` | Traces | Trace list with waterfall and span details |
| `4` | Logs | Grouped logs by fingerprint or raw events |
| `5` | Metrics | Metric series with sparklines and statistics |
| `6` | Dependencies | Inferred service-to-service call graph (press `m` for ASCII service map view) |

### Try the global filters

| Key | Action |
|-----|--------|
| `s` | Open the service picker — filter everything by one service |
| `n` | Cycle through discovered environments |
| `t` | Cycle time range (`all` → `5m` → `15m` → `1h`) |
| `e` | Toggle errors-only |
| `/` | Search across the current workspace |
| `c` | Clear all filters |

### Try the new features

| Feature | How to try |
|---------|------------|
| ASCII service map | Go to Dependencies (`6`), press `m` to toggle map/table view |
| Structured log search | In Logs (`4`), search with `key=value` syntax (e.g. `user.id=42`) |
| Latency histograms | Open any service/trace/dependency detail with `Enter` |
| Live tail mode | Run `autopsy tail` in another terminal |
| Session export | Run `autopsy export` to save state to JSON |
| Desktop notifications | Trigger a Critical service transition (notifications fire automatically) |

### Drill into details

1. Use `j`/`k` to select an item in any workspace
2. Press `Enter` to open the detail pane
3. Use `J`/`K` to scroll the detail
4. Press `Esc` to close

### Get help

Press `?` at any time to see the full keybinding reference.

---

## 4. Connect a real application

Point your OpenTelemetry SDK exporter to `localhost`:

**Rust:**
```rust
let exporter = opentelemetry_otlp::SpanExporter::builder()
    .with_http()
    .with_endpoint("http://localhost:4318")
    .build()?;
```

**Python:**
```python
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
exporter = OTLPSpanExporter(endpoint="http://localhost:4318/v1/traces")
```

**Node.js:**
```js
const exporter = new OTLPTraceExporter({ url: 'http://localhost:4318/v1/traces' });
```

**Go:**
```go
exporter, _ := otlptracehttp.New(ctx,
    otlptracehttp.WithEndpoint("localhost:4318"),
    otlptracehttp.WithInsecure(),
)
```

**Java:**
```properties
otel.exporter.otlp.endpoint=http://localhost:4318
otel.service.name=checkout-service
```

See [[Integrations]] for complete setup guides per language.

---

## 5. Update

```sh
autopsy update
```

Checks GitHub Releases and replaces the binary in place.

---

## 6. Live tail mode

In a separate terminal, stream incoming telemetry without the TUI:

```sh
# Stream all telemetry
autopsy tail

# Filter by service and signal type
autopsy tail --service checkout-service --signal traces

# Stream only error logs
autopsy tail --signal logs --level error
```

Press `Ctrl+C` to stop. See [[Configuration]] for all options.

## 7. Export a session

Save the current in-memory state to a JSON file:

```sh
# Export to a timestamped file
autopsy export

# Export with pretty printing to a specific file
autopsy export --output my-session.json --pretty
```

The export includes services, traces, logs, metrics, dependencies, and a global summary. Useful for sharing snapshots or archiving.

---

## Next steps

- [[TUI Guide]] — master all keybindings and overlays
- [[Sending Telemetry]] — payload formats and resource attributes
- [[Health and Scoring]] — understand how service health is classified
- [[Configuration]] — `autopsy tail` and `autopsy export` subcommands
