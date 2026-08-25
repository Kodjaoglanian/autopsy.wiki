# Sending Telemetry

Autopsy accepts telemetry via three protocols on standard ports. This page covers payload formats, resource attributes, and examples for each.

---

## Protocols and endpoints

| Protocol | Default port | Path | Content types |
|----------|-------------|------|---------------|
| OTLP gRPC | 4317 | — (gRPC services) | protobuf |
| OTLP HTTP | 4318 | `/v1/traces`, `/v1/metrics`, `/v1/logs` | protobuf, JSON |
| StatsD UDP | 8125 | — (datagrams) | line protocol |

> **Remote applications:** See [[Configuration#binding-to-all-interfaces]].

---

## Resource attributes

Resource attributes identify **who** produced the telemetry. Autopsy extracts these from every signal:

| Attribute | Required | Used for |
|-----------|----------|----------|
| `service.name` | Yes (falls back to `unknown`) | Service identity, catalog, filtering |
| `service.namespace` | No | Namespace-qualified display name (`namespace/service`) |
| `deployment.environment.name` | No | Environment facet and filtering |
| `deployment.environment` | No | Legacy environment key (also accepted) |
| `service.version` | No | Displayed in service detail |
| `service.instance.id` | No | Instance counting |
| `host.name` | No | Instance counting (fallback when no instance id) |

All other resource attributes are retained and displayed in detail panes.

### Example resource block (JSON)

```json
{
  "resource": {
    "attributes": [
      {"key": "service.name", "value": {"stringValue": "checkout-service"}},
      {"key": "service.namespace", "value": {"stringValue": "ecommerce"}},
      {"key": "deployment.environment.name", "value": {"stringValue": "production"}},
      {"key": "service.version", "value": {"stringValue": "2.4.1"}},
      {"key": "service.instance.id", "value": {"stringValue": "pod-abc123"}},
      {"key": "host.name", "value": {"stringValue": "node-03"}}
    ]
  }
}
```

---

## OTLP HTTP / JSON

The easiest way to test Autopsy is with `curl` and JSON-encoded OTLP.

### Send a trace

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
          "attributes": [
            {"key": "http.method", "value": {"stringValue": "POST"}},
            {"key": "http.status_code", "value": {"intValue": "200"}}
          ],
          "status": {"code": 1}
        }]
      }]
    }]
  }'
```

### Send a multi-span trace (parent + child)

```sh
curl -X POST http://localhost:4318/v1/traces \
  -H "Content-Type: application/json" \
  -d '{
    "resourceSpans": [{
      "resource": {
        "attributes": [{"key": "service.name", "value": {"stringValue": "api-gateway"}}]
      },
      "scopeSpans": [{
        "spans": [{
          "traceId": "ffeeddccbbaa99887766554433221100",
          "spanId": "aaaaaaaaaaaaaaaa",
          "name": "GET /api/users",
          "kind": 2,
          "startTimeUnixNano": "1700000000300000000",
          "endTimeUnixNano": "1700000000500000000",
          "status": {"code": 1}
        }]
      }]
    }, {
      "resource": {
        "attributes": [{"key": "service.name", "value": {"stringValue": "user-service"}}]
      },
      "scopeSpans": [{
        "spans": [{
          "traceId": "ffeeddccbbaa99887766554433221100",
          "spanId": "bbbbbbbbbbbbbbbb",
          "parentSpanId": "aaaaaaaaaaaaaaaa",
          "name": "SELECT * FROM users",
          "kind": 3,
          "startTimeUnixNano": "1700000000350000000",
          "endTimeUnixNano": "1700000000420000000",
          "attributes": [{"key": "db.system", "value": {"stringValue": "postgresql"}}],
          "status": {"code": 1}
        }]
      }]
    }]
  }'
```

This creates a dependency edge: `api-gateway` → `user-service`.

### Send a trace with an error

```sh
curl -X POST http://localhost:4318/v1/traces \
  -H "Content-Type: application/json" \
  -d '{
    "resourceSpans": [{
      "resource": {
        "attributes": [{"key": "service.name", "value": {"stringValue": "payment-service"}}]
      },
      "scopeSpans": [{
        "spans": [{
          "traceId": "11112222333344445555666677778888",
          "spanId": "cccccccccccccccc",
          "name": "POST /charge",
          "kind": 2,
          "startTimeUnixNano": "1700000000600000000",
          "endTimeUnixNano": "1700000000650000000",
          "status": {"code": 2, "message": "card declined"},
          "attributes": [{"key": "error.type", "value": {"stringValue": "card_declined"}}]
        }]
      }]
    }]
  }'
```

`status.code: 2` marks the span as an error, which counts toward the service's error rate.

### Send a log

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
          "attributes": [
            {"key": "error.code", "value": {"intValue": "503"}},
            {"key": "db.host", "value": {"stringValue": "db-prod-01"}}
          ]
        }]
      }]
    }]
  }'
```

### Send a structured JSON log

Autopsy v1.2.0 automatically parses JSON log bodies into searchable structured fields. Send a log with a JSON body:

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
          "body": {"stringValue": "{\"user\":{\"id\":42,\"name\":\"alice\"},\"endpoint\":\"/api/checkout\",\"status\":500}"},
          "attributes": []
        }]
      }]
    }]
  }'
```

Autopsy will parse the JSON body into these structured fields:

| Field | Value |
|-------|-------|
| `user.id` | `42` |
| `user.name` | `alice` |
| `endpoint` | `/api/checkout` |
| `status` | `500` |

You can then search for these in the Logs tab using `key=value` syntax:
- `user.id=42` — finds logs where `user.id` contains `42`
- `endpoint=checkout` — finds logs where `endpoint` contains `checkout`

Nested objects are flattened with dot notation. Arrays are rendered as `[N values]`. Non-JSON log bodies are not parsed (structured fields will be empty).

### Severity numbers

| Number range | Level | Autopsy label |
|-------------|-------|---------------|
| 1-4 | Trace | TRACE |
| 5-8 | Debug | DEBUG |
| 9-12 | Info | INFO |
| 13-16 | Warn | WARN |
| 17-20 | Error | ERROR |
| 21-24 | Fatal | FATAL |

Error and Fatal logs count toward the service's error rate.

### Send metrics

```sh
curl -X POST http://localhost:4318/v1/metrics \
  -H "Content-Type: application/json" \
  -d '{
    "resourceMetrics": [{
      "resource": {
        "attributes": [{"key": "service.name", "value": {"stringValue": "worker"}}]
      },
      "scopeMetrics": [{
        "metrics": [{
          "name": "queue.depth",
          "gauge": {
            "dataPoints": [{
              "timeUnixNano": "1700000000000000000",
              "asDouble": 42.0,
              "attributes": [{"key": "queue.name", "value": {"stringValue": "high-priority"}}]
            }]
          }
        }]
      }]
    }]
  }'
```

### Supported metric types

| OTLP type | Autopsy kind | Value extracted |
|-----------|-------------|----------------|
| Gauge | `gauge` | `asDouble` or `asInt` |
| Sum | `counter` | `asDouble` or `asInt` |
| Histogram | `histogram` | `sum / count` (average) |
| ExponentialHistogram | `exponential_histogram` | `sum / count` (average) |
| Summary | `summary` | `sum / count` (average) |

---

## OTLP gRPC

gRPC uses binary protobuf. Most SDKs handle encoding automatically — you just point the exporter to `http://localhost:4317`.

The gRPC server implements the standard OTLP collector services:

- `opentelemetry.proto.collector.trace.v1.TraceService/Export`
- `opentelemetry.proto.collector.metrics.v1.MetricsService/Export`
- `opentelemetry.proto.collector.logs.v1.LogsService/Export`

See [[Integrations]] for SDK configuration examples.

---

## StatsD UDP

StatsD uses a simple line protocol sent over UDP.

### Format

```
metric_name:value|type[|#tag1:val1,tag2:val2][|@sample_rate]
```

### Metric types

| Type char | Autopsy kind | Example |
|-----------|-------------|---------|
| `c` | counter | `page.views:1\|c` |
| `g` | gauge | `cpu.usage:78.5\|g` |
| `ms` | timer | `request.duration:42\|ms` |
| `h` | histogram | `latency:120\|h` |
| `d` | distribution | `response.time:55\|d` |

### Sample rates

```
requests:2|c|@0.5
```

Counters are divided by the sample rate: `2 / 0.5 = 4`. The sample rate is stored as the `statsd.sample_rate` attribute.

### Tags

```
cpu.usage:78.5|g|#service:web,env:production,host:server-01
```

### Service identity from tags

Autopsy extracts service identity from StatsD tags:

| Tag keys tried (in order) | Maps to |
|--------------------------|---------|
| `service.name`, `service`, `app` | `service.name` |
| `deployment.environment.name`, `env`, `environment` | `deployment.environment.name` |
| `host.name`, `host` | `host.name` |

Untagged metrics are grouped under the `statsd` service.

### Examples

```sh
# Counter with tags
echo "page.views:1|c|#service:web,env:production" | nc -u -w1 127.0.0.1 8125

# Gauge
echo "cpu.usage:78.5|g|#service:worker,env:production" | nc -u -w1 127.0.0.1 8125

# Timer
echo "request.duration:42|ms|#service:api,env:production" | nc -u -w1 127.0.0.1 8125

# Sampled counter
echo "requests:2|c|@0.5|#service:api" | nc -u -w1 127.0.0.1 8125

# Multiple metrics in one datagram
echo -e "metric.a:1|c\nmetric.b:2|g" | nc -u -w1 127.0.0.1 8125
```

---

## OTLP HTTP / protobuf

For binary protobuf, set `Content-Type: application/x-protobuf` and send a protobuf-encoded `ExportTraceServiceRequest`, `ExportMetricsServiceRequest`, or `ExportLogsServiceRequest`.

Most SDKs handle this automatically. For manual testing, JSON is easier (see above).

---

## See also

- [[Integrations]] — SDK configuration per language
- [[Collector Reference]] — internal parsing details
- [[Quick Start]] — end-to-end walkthrough
- [[TUI Guide]] — structured field search and histogram display
