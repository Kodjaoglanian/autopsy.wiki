# Configuration

Autopsy is designed to work with zero configuration. All defaults are sensible for local development. Override only what you need.

---

## CLI flags

All flags are global — they can be used with or without subcommands.

```
autopsy [OPTIONS] [COMMAND]

Commands:
  update  Check for and install the latest release from GitHub

Options:
      --grpc-addr <GRPC_ADDR>     Override the gRPC OTLP bind address
                                  [default: 127.0.0.1:4317]
      --http-addr <HTTP_ADDR>     Override the HTTP OTLP bind address
                                  [default: 127.0.0.1:4318]
      --statsd-addr <STATSD_ADDR>  Override the StatsD UDP bind address
                                  [default: 127.0.0.1:8125]
  -h, --help                      Print help
  -V, --version                   Print version
```

---

## Default bind addresses

| Protocol | Default | Flag |
|----------|---------|------|
| OTLP gRPC | `127.0.0.1:4317` | `--grpc-addr` |
| OTLP HTTP | `127.0.0.1:4318` | `--http-addr` |
| StatsD UDP | `127.0.0.1:8125` | `--statsd-addr` |

> **Why localhost?** Security. See [[Security]] for the rationale.

---

## Binding to all interfaces

To accept telemetry from remote machines on your network:

```sh
autopsy \
  --grpc-addr 0.0.0.0:4317 \
  --http-addr 0.0.0.0:4318 \
  --statsd-addr 0.0.0.0:8125
```

Then point remote exporters to your machine's IP:

```
http://192.168.1.50:4317   (gRPC)
http://192.168.1.50:4318   (HTTP)
192.168.1.50:8125          (StatsD UDP)
```

**Firewall rules:**
```sh
sudo ufw allow 4317/tcp
sudo ufw allow 4318/tcp
sudo ufw allow 8125/udp
```

> **Warning:** Never expose these ports to the public internet. The OTLP endpoints have no authentication. Use a VPN or SSH tunnel for remote access. See [[Security]].

---

## Custom ports

To avoid port conflicts:

```sh
autopsy \
  --grpc-addr 127.0.0.1:14317 \
  --http-addr 127.0.0.1:14318 \
  --statsd-addr 127.0.0.1:18125
```

Update your exporters to use the custom ports.

---

## Self-update

```sh
autopsy update
```

This is a subcommand, not a flag. It:

1. Checks GitHub Releases for a newer version than the current binary
2. Downloads the correct asset for your platform (matched by target triple)
3. Extracts and replaces the running binary in place
4. Prints the result and exits

The update command does **not** launch the collector or TUI.

---

## Environment variables

Autopsy does not read environment variables for its own configuration. However, OpenTelemetry SDKs in your applications use standard `OTEL_*` environment variables to configure exporters:

```sh
# Point your app's OTLP exporter to Autopsy
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
export OTEL_SERVICE_NAME=checkout-service
export OTEL_RESOURCE_ATTRIBUTES=service.namespace=ecommerce,deployment.environment.name=production
```

See [[Integrations]] for per-language setup.

---

## Memory bounds

Memory usage is bounded by fixed-capacity ring buffers. These are compile-time constants and cannot be changed at runtime:

| Signal | Max retained | Constant |
|--------|-------------|----------|
| Spans | 50,000 | `MAX_SPANS` |
| Logs | 50,000 | `MAX_LOGS` |
| Metric points per series | 2,048 | `MAX_METRIC_POINTS` |

The service catalog grows with the number of discovered services but stores only counters and metadata — not raw signals.

To change these limits, modify the constants in `src/state/mod.rs` and rebuild from source. See [[Development]].

---

## Terminal requirements

- Minimum size: 80 columns × 24 rows
- Recommended: 120+ columns for detail panes
- Unicode support required (block characters, box-drawing)
- Tested terminals: Alacritty, Kitty, iTerm2, gnome-terminal, Windows Terminal, tmux

---

## See also

- [[Quick Start]] — get running in 5 minutes
- [[Security]] — why localhost by default
- [[Sending Telemetry]] — payload formats and endpoints
