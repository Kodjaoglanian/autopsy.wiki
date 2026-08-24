# Security

Autopsy's security model, why it binds to localhost by default, and how to harden it for network use.

---

## Security model

Autopsy is designed as a **local development tool** with zero configuration. The security model assumes:

1. **Single user** — one developer running Autopsy on their own machine
2. **Local network** — telemetry comes from localhost or a trusted local network
3. **No authentication** — OTLP endpoints have no auth, tokens, or TLS
4. **No persistence** — all data is in-memory and lost on exit

This is the same model as local databases (Postgres, Redis), local dev servers, and other developer tools.

---

## Why localhost by default

Autopsy binds to `127.0.0.1` (loopback only) on all three ports:

| Protocol | Default bind | Port |
|----------|-------------|------|
| OTLP gRPC | `127.0.0.1` | 4317 |
| OTLP HTTP | `127.0.0.1` | 4318 |
| StatsD UDP | `127.0.0.1` | 8125 |

### Rationale

**1. Telemetry is sensitive data**

Traces, logs, and metrics expose application internals:
- SQL queries and parameters
- HTTP headers and request bodies
- Internal IP addresses and hostnames
- Stack traces with file paths
- Service names, versions, and configurations
- User IDs and session tokens (if instrumented)

This information is valuable to an attacker.

**2. No authentication**

The OTLP endpoints accept any request without authentication:
- No API keys
- No bearer tokens
- No TLS
- No rate limiting

If bound to `0.0.0.0`, anyone on the network can:
- **Read** your telemetry (HTTP GET is not supported, but POST responses could leak data)
- **Inject** fake telemetry to pollute your dashboard
- **Flood** the collector with garbage data

**3. Opt-in exposure**

The `--grpc-addr`, `--http-addr`, and `--statsd-addr` flags let you explicitly bind to `0.0.0.0` when you need network access. The fact that you must type `0.0.0.0` is a feature — it ensures you know you're opening the listener.

**4. Industry standard**

Local-first tools default to localhost:
- PostgreSQL: `listen_addresses = 'localhost'`
- Redis: `bind 127.0.0.1`
- MongoDB: `bindIp: 127.0.0.1`
- Docker: only exposes ports with explicit `-p`

---

## Binding to the network

When you need to accept telemetry from remote machines:

```sh
autopsy \
  --grpc-addr 0.0.0.0:4317 \
  --http-addr 0.0.0.0:4318 \
  --statsd-addr 0.0.0.0:8125
```

### Hardening recommendations

**1. Firewall rules**

Restrict access to trusted IPs only:

```sh
# Linux (ufw)
sudo ufw deny 4317/tcp
sudo ufw deny 4318/tcp
sudo ufw deny 8125/udp
sudo ufw allow from 192.168.1.50 to any port 4317 proto tcp
sudo ufw allow from 192.168.1.50 to any port 4318 proto tcp
sudo ufw allow from 192.168.1.50 to any port 8125 proto udp
```

**2. VPN or overlay network**

Use a VPN or overlay network instead of exposing ports directly:

- **Tailscale** — zero-config mesh VPN, assign static IPs
- **WireGuard** — lightweight VPN
- **Tailscale/ZeroTier** — private network overlays

With a VPN, bind to the VPN interface IP:
```sh
autopsy --grpc-addr 10.0.0.5:4317 --http-addr 10.0.0.5:4318 --statsd-addr 10.0.0.5:8125
```

**3. SSH tunnel**

For single remote machines, use SSH port forwarding:

```sh
# On the remote machine, forward local 4318 to your Autopsy
ssh -R 4318:localhost:4318 user@your-autopsy-host
```

Then configure the remote app's exporter to `http://localhost:4318`.

**4. Never expose to the public internet**

Do not bind to `0.0.0.0` on a machine with a public IP without a firewall. The OTLP endpoints have no authentication and will accept any data from anyone.

---

## What telemetry exposes

Be aware that the following data flows through Autopsy unencrypted:

| Data | Source | Risk |
|------|--------|------|
| Service names | Resource attributes | Reveals architecture |
| SQL queries | Span attributes | Reveals schema and data |
| HTTP paths | Span attributes | Reveals API structure |
| Stack traces | Log bodies | Reveals code structure and file paths |
| Hostnames | Resource attributes | Reveals infrastructure |
| User IDs | Span/log attributes | PII exposure |
| Environment names | Resource attributes | Reveals deployment topology |

If your telemetry contains PII or secrets, do not send it over an unencrypted network to Autopsy.

---

## Memory safety

Autopsy enforces **zero unsafe code**:

```rust
#![forbid(unsafe_code)]
```

This means:
- No `unsafe` blocks anywhere in the codebase
- No FFI calls
- No raw pointer manipulation
- All memory access is bounds-checked by the Rust compiler

This eliminates entire classes of vulnerabilities:
- Buffer overflows
- Use-after-free
- Null pointer dereferences
- Memory corruption

---

## Error handling

Autopsy never panics on malformed input:

- Malformed OTLP payloads → request fails with error status, process continues
- Malformed StatsD lines → silently skipped
- State lock poisoning → returns `None`, process continues
- All errors use `anyhow` (application) or `thiserror` (library)

The `panic = "abort"` release profile ensures that if a panic somehow occurs, the process terminates immediately rather than leaving inconsistent state.

---

## Self-update security

The `autopsy update` command:

1. Downloads from `https://github.com/Kodjaoglanian/autopsy/releases` (TLS)
2. Uses the `self_update` crate with `rustls` (no OpenSSL dependency)
3. Matches assets by target triple (no arbitrary asset selection)
4. Replaces the binary in place

The update mechanism does **not**:
- Execute arbitrary code from the release
- Modify system files outside the binary path
- Require root/sudo (unless the binary is in a system directory)

---

## See also

- [[Configuration]] — bind addresses and flags
- [[Troubleshooting]] — common issues
- [[Architecture]] — error handling and no-unsafe design
