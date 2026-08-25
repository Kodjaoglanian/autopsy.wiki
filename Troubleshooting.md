# Troubleshooting

Common issues and their solutions.

---

## Installation

### `autopsy: command not found` after install script

The install script puts the binary in `~/.local/bin/`, which may not be in your `$PATH`.

**Fix:**
```sh
export PATH="$PATH:$HOME/.local/bin"
# Add to ~/.bashrc or ~/.zshrc for persistence
```

Or reinstall to a directory already in your PATH:
```sh
curl -fsSL https://raw.githubusercontent.com/Kodjaoglanian/autopsy/main/install.sh | INSTALL_DIR=/usr/local/bin sh
```

### `autopsy update` fails with "no release found with an asset for target"

This happens when the release assets don't match your target triple. Ensure you're running a supported platform:

| Supported | Not supported (no CI asset) |
|-----------|---------------------------|
| `x86_64-unknown-linux-gnu` | `aarch64-unknown-linux-gnu` |
| `x86_64-apple-darwin` | `x86_64-unknown-linux-musl` |
| `aarch64-apple-darwin` | `armv7-unknown-linux-gnueabihf` |
| `x86_64-pc-windows-msvc` | `x86_64-pc-windows-gnu` |

For unsupported platforms, build from source:
```sh
cargo install autopsy
```

### Windows: `autopsy.exe` not recognized

Ensure the install directory is in your `PATH`. The install script adds it automatically, but you may need to restart your terminal:
```powershell
$env:Path -split ';' | Select-String 'autopsy'
```

---

## Collector

### `Failed to bind: Address already in use`

Another process is using the port. Either:

**Find and stop the process:**
```sh
# Linux/macOS
lsof -i :4317
lsof -i :4318
lsof -i :8125

# Or use different ports
autopsy --grpc-addr 127.0.0.1:14317 --http-addr 127.0.0.1:14318 --statsd-addr 127.0.0.1:18125
```

### No telemetry appearing in the TUI

1. **Verify the collector is listening:**
```sh
ss -tlnp | grep -E '4317|4318'
ss -ulnp | grep 8125
```

2. **Verify your exporter endpoint:**
```sh
# Should be localhost, not 0.0.0.0
echo $OTEL_EXPORTER_OTLP_ENDPOINT
```

3. **Test manually:**
```sh
curl -X POST http://localhost:4318/v1/traces \
  -H "Content-Type: application/json" \
  -d '{"resourceSpans":[]}'
```
A `200 OK` response means the collector is running.

4. **Check `service.name`:** If your exporter doesn't set `service.name`, all telemetry appears under `unknown`. See [[Sending Telemetry#resource-attributes]].

### Remote application can't connect

By default, Autopsy binds to `127.0.0.1` (localhost only). To accept remote connections:

```sh
autopsy --grpc-addr 0.0.0.0:4317 --http-addr 0.0.0.0:4318 --statsd-addr 0.0.0.0:8125
```

Also check firewall rules:
```sh
sudo ufw allow 4317/tcp
sudo ufw allow 4318/tcp
sudo ufw allow 8125/udp
```

See [[Configuration#binding-to-all-interfaces]] and [[Security]].

### StatsD metrics show under "statsd" service

Your StatsD client isn't sending service tags. Add `#service:your-service` to your metrics:

```sh
echo "metric:1|c|#service:api,env:production" | nc -u -w1 127.0.0.1 8125
```

See [[Sending Telemetry#statsd-udp]] for tag formats.

### Dependencies tab shows no edges

The Dependencies tab infers cross-service call relationships from parent/child spans. If no edges appear, it means the inference conditions are not met. Check:

1. **Multi-service traces:** Dependencies are only inferred when a parent span and child span belong to **different services**. If all your spans come from a single service, no edges are generated.

2. **Parent span present:** The child span must have a non-empty `parent_span_id` that matches a span in the same trace. If parent spans are missing from the payload (e.g., only leaf spans are exported), no edges can be inferred.

3. **Service name set:** Both parent and child spans must have a valid `service.name` resource attribute. Spans with `service.name=unknown` or missing service names are filtered out.

4. **Same trace:** The parent and child span must share the same `trace_id`.

**To test dependencies**, send a multi-service trace where service A's span is the parent of service B's span:

```sh
curl -X POST http://localhost:4318/v1/traces \
  -H "Content-Type: application/json" \
  -d '{"resourceSpans":[
    {"resource":{"attributes":[{"key":"service.name","value":{"stringValue":"api-gateway"}}]},
     "scopeSpans":[{"spans":[{"traceId":"aabbccdd11223344","spanId":"aaaa111122223333","name":"GET /api","startTimeUnixNano":"1700000000000000000","endTimeUnixNano":"1700000000500000000"}]}]},
    {"resource":{"attributes":[{"key":"service.name","value":{"stringValue":"user-service"}}]},
     "scopeSpans":[{"spans":[{"traceId":"aabbccdd11223344","spanId":"bbbb444455556666","parentSpanId":"aaaa111122223333","name":"SELECT users","startTimeUnixNano":"1700000000100000000","endTimeUnixNano":"1700000000300000000"}]}]}
  ]}'
```

This creates an edge: `api-gateway` → `user-service`.

Press `m` on the Dependencies tab to toggle between the table view and the ASCII service map.

---

## TUI

### Terminal shows garbled characters

Autopsy uses Unicode block characters and box-drawing. Ensure your terminal supports Unicode:

- **Linux:** Most terminals work (gnome-terminal, konsole, Alacritty, Kitty)
- **macOS:** iTerm2, Terminal.app, Alacritty, Kitty
- **Windows:** Windows Terminal (recommended), not cmd.exe

Set `LANG` if needed:
```sh
export LANG=en_US.UTF-8
export LC_ALL=en_US.UTF-8
```

### TUI is too small / content is cut off

Minimum terminal size is 80x24. Resize your terminal or use a smaller font. For best results, use 120+ columns.

### TUI feels sluggish

- Ensure you're running a release build (`autopsy`, not `cargo run`)
- Close other heavy terminal applications
- Increase your terminal's scrollback buffer
- Try a GPU-accelerated terminal (Alacritty, Kitty, WezTerm)

### TUI crashed / terminal is broken

If the terminal is left in raw mode after a crash:

```sh
reset
# or
stty sane
```

Autopsy restores the terminal on normal exit, but a forced kill (`kill -9`) may leave it in raw mode.

---

## Health and scoring

### Service shows "Critical" but seems fine

Check the actual values in the Services tab:
1. Press `2` to open Services
2. Select the service with `j`/`k`
3. Press `Enter` to see details
4. Check `error_rate` and `p95_ms`

A service is Critical if:
- Error rate >= 10%, **OR**
- p95 latency >= 2000ms

Even a single slow request can push p95 above 2 seconds if there are few root spans. See [[Health and Scoring]].

### Service shows "Unknown"

The service has no retained spans or logs. This happens when:
- The service only sends metrics (no traces or logs)
- All spans/logs have been evicted from the ring buffer
- The service was discovered but hasn't sent data recently

### Health doesn't update after fixing an issue

Health is computed from **retained** telemetry. Old errors stay in the ring buffer until evicted. To see recent behavior:

1. Press `t` to cycle the time range to `5m` or `15m`
2. Wait for old data to age out of the ring buffer
3. New non-error data will dilute the error rate over time

See [[Health and Scoring#how-health-evolves-over-time]].

---

## Desktop notifications

### Notifications not appearing

Autopsy sends desktop notifications when services transition to Critical health. If notifications don't appear:

**Linux:**
- Ensure `notify-send` is installed: `sudo apt install libnotify-bin`
- Test manually: `notify-send test hello`
- Check your desktop environment's notification settings

**macOS:**
- Ensure notifications are allowed for Terminal/iTerm2 in System Settings → Notifications
- Test manually: `osascript -e 'display notification "test" with title "hello"'`

**Windows:**
- PowerShell toast notifications require Windows 8+ and may be disabled in Windows Settings
- Focus Assist (Do Not Disturb) may suppress notifications

Notifications only fire for **newly critical** services — if a service was already critical at the last snapshot refresh, no duplicate notification is sent.

---

## Self-update

### Update downloads but doesn't install

Check permissions on the binary:
```sh
ls -la $(which autopsy)
```

If you don't have write permission:
```sh
sudo chown $(whoami) $(which autopsy)
# or reinstall
curl -fsSL https://raw.githubusercontent.com/Kodjaoglanian/autopsy/main/install.sh | sh
```

### Update says "already up to date" but I know there's a new release

The version comparison uses semver. Ensure the tag follows `vMAJOR.MINOR.PATCH` format (e.g., `v1.2.0`). Pre-release tags (`v1.2.0-rc.1`) are not considered compatible updates.

---

## Build from source

### `error: Rust version mismatch`

Autopsy requires Rust 1.88+. Update your toolchain:
```sh
rustup update stable
```

### Build is very slow

Use the debug profile for development:
```sh
cargo build  # not --release
```

The release profile uses LTO and single codegen unit, which is slow to compile but produces a faster binary.

### Out of disk space

```sh
make clean
```

This removes `target/` and all temporary files. See [[Development#disk-hygiene]].

---

## See also

- [[Configuration]] — CLI flags and bind addresses
- [[Security]] — why localhost by default
- [[Sending Telemetry]] — payload formats
- [[TUI Guide]] — service map view and structured log search
