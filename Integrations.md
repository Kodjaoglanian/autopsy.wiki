# Integrations

Configure OpenTelemetry exporters in your application to send telemetry to Autopsy.

All examples assume Autopsy is running locally. For remote setups, replace `localhost` with the Autopsy host's IP and see [[Configuration#binding-to-all-interfaces]].

---

## Rust (opentelemetry-rust)

### Cargo.toml

```toml
[dependencies]
opentelemetry = "0.32"
opentelemetry_sdk = "0.32"
opentelemetry-otlp = { version = "0.32", features = ["http-proto", "reqwest"] }
```

### HTTP exporter

```rust
use opentelemetry::{KeyValue, global};
use opentelemetry_sdk::{Resource, trace::TracerProvider};
use opentelemetry_sdk::trace::SdkTracerProvider;
use opentelemetry_otlp::SpanExporter;

fn init_tracing() -> TracerProvider {
    let exporter = SpanExporter::builder()
        .with_http()
        .with_endpoint("http://localhost:4318")
        .build()
        .expect("failed to create exporter");

    let provider = SdkTracerProvider::builder()
        .with_batch_exporter(exporter)
        .with_resource(Resource::new(vec![
            KeyValue::new("service.name", "checkout-service"),
            KeyValue::new("service.namespace", "ecommerce"),
            KeyValue::new("deployment.environment.name", "production"),
            KeyValue::new("service.version", "2.4.1"),
        ]))
        .build();

    global::set_tracer_provider(provider.clone());
    provider
}
```

### gRPC exporter

```rust
use opentelemetry_otlp::{SpanExporter, WithExportConfig};

let exporter = SpanExporter::builder()
    .with_tonic()
    .with_endpoint("http://localhost:4317")
    .build()?;
```

---

## Python (opentelemetry-sdk)

### Install

```sh
pip install opentelemetry-sdk opentelemetry-exporter-otlp-proto-http
```

### Configuration

```python
from opentelemetry import trace
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter

resource = Resource.create({
    "service.name": "checkout-service",
    "service.namespace": "ecommerce",
    "deployment.environment.name": "production",
    "service.version": "2.4.1",
})

provider = TracerProvider(resource=resource)
exporter = OTLPSpanExporter(endpoint="http://localhost:4318/v1/traces")
provider.add_span_processor(BatchSpanProcessor(exporter))
trace.set_tracer_provider(provider)
```

### Environment variables (auto-instrumentation)

```sh
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
export OTEL_SERVICE_NAME=checkout-service
export OTEL_RESOURCE_ATTRIBUTES=service.namespace=ecommerce,deployment.environment.name=production

# Auto-instrument Flask, requests, etc.
opentelemetry-instrument flask run
```

### Logs

```python
from opentelemetry._logs import set_logger_provider
from opentelemetry.exporter.otlp.proto.http.log_exporter import OTLPLogExporter
from opentelemetry.sdk._logs import LoggerProvider, LoggingHandler
from opentelemetry.sdk._logs.export import BatchLogRecordProcessor

logger_provider = LoggerProvider(resource=resource)
set_logger_provider(logger_provider)

exporter = OTLPLogExporter(endpoint="http://localhost:4318/v1/logs")
logger_provider.add_log_record_processor(BatchLogRecordProcessor(exporter))

handler = LoggingHandler(level=logging.INFO, logger_provider=logger_provider)
logging.getLogger().addHandler(handler)
```

---

## Node.js (@opentelemetry)

### Install

```sh
npm install @opentelemetry/sdk-node \
  @opentelemetry/exporter-trace-otlp-http \
  @opentelemetry/exporter-logs-otlp-http \
  @opentelemetry/resources \
  @opentelemetry/semantic-conventions
```

### Configuration

```js
const { NodeSDK } = require('@opentelemetry/sdk-node');
const { OTLPTraceExporter } = require('@opentelemetry/exporter-trace-otlp-http');
const { Resource } = require('@opentelemetry/resources');
const { SemanticResourceAttributes } = require('@opentelemetry/semantic-conventions');

const resource = new Resource({
  [SemanticResourceAttributes.SERVICE_NAME]: 'checkout-service',
  [SemanticResourceAttributes.SERVICE_NAMESPACE]: 'ecommerce',
  [SemanticResourceAttributes.DEPLOYMENT_ENVIRONMENT]: 'production',
  [SemanticResourceAttributes.SERVICE_VERSION]: '2.4.1',
});

const traceExporter = new OTLPTraceExporter({
  url: 'http://localhost:4318/v1/traces',
});

const sdk = new NodeSDK({
  resource,
  traceExporter,
});

sdk.start();
```

### Environment variables

```sh
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
export OTEL_EXPORTER_OTLP_PROTOCOL=http/json
export OTEL_SERVICE_NAME=checkout-service
node --require ./tracing.js app.js
```

---

## Go (otelhttp)

### Install

```sh
go get go.opentelemetry.io/otel \
  go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp \
  go.opentelemetry.io/otel/sdk \
  go.opentelemetry.io/otel/sdk/resource \
  go.opentelemetry.io/otel/semconv/v1.26.0
```

### Configuration

```go
package main

import (
    "context"
    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp"
    "go.opentelemetry.io/otel/propagation"
    "go.opentelemetry.io/otel/sdk/resource"
    sdktrace "go.opentelemetry.io/otel/sdk/trace"
    semconv "go.opentelemetry.io/otel/semconv/v1.26.0"
)

func initTracer(ctx context.Context) (*sdktrace.TracerProvider, error) {
    exporter, err := otlptracehttp.New(ctx,
        otlptracehttp.WithEndpoint("localhost:4318"),
        otlptracehttp.WithInsecure(),
    )
    if err != nil {
        return nil, err
    }

    res, _ := resource.New(ctx,
        resource.WithAttributes(
            semconv.ServiceName("checkout-service"),
            semconv.ServiceNamespace("ecommerce"),
            semconv.DeploymentEnvironment("production"),
            semconv.ServiceVersion("2.4.1"),
        ),
    )

    tp := sdktrace.NewTracerProvider(
        sdktrace.WithBatcher(exporter),
        sdktrace.WithResource(res),
    )
    otel.SetTracerProvider(tp)
    otel.SetTextMapPropagator(propagation.TraceContext{})
    return tp, nil
}
```

---

## Java (opentelemetry-java-agent)

### Environment variables (auto-instrumentation)

```sh
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
export OTEL_SERVICE_NAME=checkout-service
export OTEL_RESOURCE_ATTRIBUTES=service.namespace=ecommerce,deployment.environment.name=production,service.version=2.4.1

java -javaagent:opentelemetry-javaagent.jar -jar your-app.jar
```

### SDK configuration

```java
Resource resource = Resource.getDefault()
    .merge(Resource.create(Attributes.of(
        ResourceAttributes.SERVICE_NAME, "checkout-service",
        ResourceAttributes.SERVICE_NAMESPACE, "ecommerce",
        ResourceAttributes.DEPLOYMENT_ENVIRONMENT, "production"
    )));

OtlpHttpSpanExporter exporter = OtlpHttpSpanExporter.builder()
    .setEndpoint("http://localhost:4318/v1/traces")
    .build();

SdkTracerProvider provider = SdkTracerProvider.builder()
    .addSpanProcessor(BatchSpanProcessor.builder(exporter).build())
    .setResource(resource)
    .build();
```

---

## .NET (opentelemetry-dotnet)

### Install

```sh
dotnet add package OpenTelemetry.Exporter.OpenTelemetryProtocol
dotnet add package OpenTelemetry.Extensions.Hosting
```

### Configuration

```csharp
using OpenTelemetry;
using OpenTelemetry.Resources;
using OpenTelemetry.Trace;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddOpenTelemetry()
    .ConfigureResource(resource => resource
        .AddService("checkout-service", serviceVersion: "2.4.1")
        .AddAttributes(new Dictionary<string, object>
        {
            ["service.namespace"] = "ecommerce",
            ["deployment.environment.name"] = "production"
        }))
    .WithTracing(tracing => tracing
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddOtlpExporter(options =>
        {
            options.Endpoint = new Uri("http://localhost:4318");
            options.Protocol = OtlpExportProtocol.HttpProtobuf;
        }));
```

---

## StatsD (any language)

StatsD is language-agnostic. Any StatsD client works — just point it to `localhost:8125` over UDP.

### Python (datadog-statsd)

```python
from datadog import statsd
statsd.increment('page.views', tags=['service:web', 'env:production'])
statsd.gauge('cpu.usage', 78.5, tags=['service:worker', 'env:production'])
statsd.timing('request.duration', 42, tags=['service:api', 'env:production'])
```

### Node.js (hot-shots)

```js
const StatsD = require('hot-shots');
const client = new StatsD({ host: 'localhost', port: 8125 });

client.increment('page.views', 1, ['service:web', 'env:production']);
client.gauge('cpu.usage', 78.5, ['service:worker', 'env:production']);
client.timing('request.duration', 42, ['service:api', 'env:production']);
```

### Go (dogstatsd)

```go
import "github.com/DataDog/datadog-go/v5/statsd"

client, _ := statsd.New("127.0.0.1:8125",
    statsd.WithTags([]string{"service:api", "env:production"}),
)

client.Incr("requests", []string{"route:/checkout"}, 1)
client.Gauge("queue.depth", 42, nil, 1)
client.Timing("request.duration", 42, nil, 1)
```

### Raw UDP (any language)

```sh
echo "page.views:1|c|#service:web,env:production" | nc -u -w1 127.0.0.1 8125
```

---

## Resource attributes cheat sheet

Regardless of language, set these resource attributes for best results in Autopsy:

| Attribute | Value example | Priority |
|-----------|--------------|----------|
| `service.name` | `checkout-service` | Required |
| `service.namespace` | `ecommerce` | Recommended |
| `deployment.environment.name` | `production` | Recommended |
| `service.version` | `2.4.1` | Optional |
| `service.instance.id` | `pod-abc123` | Optional |
| `host.name` | `node-03` | Optional |

For StatsD, use tags: `#service:checkout-service,env:production,host:node-03`.

---

## See also

- [[Sending Telemetry]] — raw payload formats for manual testing
- [[Configuration]] — bind addresses and remote setup
- [[Quick Start]] — end-to-end walkthrough
