# Configuration

Autopsy is designed to work with zero configuration. All defaults are sensible for local development. Override only what you need.

---

## CLI flags

All flags are global — they can be used with or without subcommands.

```
autopsy [OPTIONS] [COMMAND]

Commands:
  update  Check for and install the latest release from GitHub
  tail    Live-stream incoming telemetry to stdout (no TUI)
  export  Export the current in-memory session to a JSON file
  help    Print this message or the help of the given subcommand(s)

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

## Live tail mode

```sh
autopsy tail [OPTIONS]
```

Streams incoming telemetry to stdout in real-time without launching the TUI. Useful for piping to other tools or monitoring in a separate terminal.

### Options

| Flag | Default | Description |
|------|---------|-------------|
| `--service <NAME>` | All services | Filter to a specific service name (substring match) |
| `--signal <TYPE>` | `all` | Signal type: `all`, `logs`, `traces`, `metrics` |
| `--level <LEVEL>` | `trace` | Minimum log level: `trace`, `debug`, `info`, `warn`, `error`, `fatal` |

### Example

```sh
# Stream all telemetry from the checkout service
autopsy tail --service checkout-service

# Stream only error logs
autopsy tail --signal logs --level error

# Pipe to grep for further filtering
autopsy tail --signal traces | grep "POST /checkout"
```

Press `Ctrl+C` to stop the stream.

## Session export

```sh
autopsy export [OPTIONS]
```

Runs the collector briefly, snapshots the full in-memory state, and writes it to a JSON file. The export includes:
- Global summary (service counts, health, totals)
- All service summaries with health scores
- All retained traces with spans
- All retained logs (newest-first)
- All metric series with data points
- All dependency edges with call/error metrics

### Options

| Flag | Default | Description |
|------|---------|-------------|
| `--output <PATH>` | `autopsy-session-<timestamp>.json` | Output file path |
| `--pretty` | Off | Pretty-print the JSON with indentation |

### Example

```sh
# Export to a timestamped file
autopsy export

# Export to a specific file with pretty printing
autopsy export --output session.json --pretty

# Export and pipe to jq for analysis
autopsy export --pretty | jq '.global'
```

The export command starts the collector, waits for data to accumulate, and exports on `Ctrl+C` or after a brief collection window.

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
- [[TUI Guide]] — `m` keybinding for service map view
