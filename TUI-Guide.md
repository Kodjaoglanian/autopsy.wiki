# TUI Guide

Complete reference for the Autopsy terminal UI: workspaces, keybindings, filters, overlays, and layouts.

---

## Layout

```
┌─────────────────────────────────────────────────────┐
│  Autopsy · operations console    1 Overview │ 2 ... │  ← Tab bar
├─────────────────────────────────────────────────────┤
│  Service: all  Env: all  Time: all  Errors: off     │  ← Filter bar
├─────────────────────────────────────────────────────┤
│                                                     │
│  Active workspace content                           │  ← Main area
│  (list, table, waterfall, graph, etc.)              │
│                                                     │
├─────────────────────────────────────────────────────┤
│  collector online                                   │  ← Status bar
└─────────────────────────────────────────────────────┘
```

When a detail pane or overlay is open, it renders on top of the main area.

---

## Workspaces

### 1. Overview

Fleet-wide operational summary.

- **Global health counts** — Healthy / Warning / Critical / Unknown service counts
- **Total signals** — spans, traces, logs, metrics retained
- **Overall error rate** — across all services
- **Weighted p95 latency** — trace-count-weighted mean of per-service p95
- **Active issues** — services in Critical or Warning state, sorted by severity

This is the landing workspace when you launch Autopsy.

### 2. Services

Service catalog with per-service health and RED indicators.

Each row shows:

| Column | Description |
|--------|-------------|
| Service | Namespace-qualified service name |
| Health | Healthy / Warning / Critical / Unknown |
| Score | 0-100 health score |
| Spans | Retained span count |
| Traces | Distinct trace count |
| Errors | Error span + error/fatal log count |
| Error rate | Errors / (spans + logs) |
| p50 / p95 / p99 | Root-span latency percentiles (ms) |
| Throughput | Root spans per second |
| Instances | Distinct reporting instances |
| Env | Deployment environment |

Press `Enter` on a selected service to see full resource metadata, version, first/last seen, and all attributes.

The service detail includes a **root span latency histogram** showing the distribution of end-to-end request latencies.

### 3. Traces

Distributed trace explorer.

The list shows:

| Column | Description |
|--------|-------------|
| Trace ID | Hex-encoded trace identifier |
| Root span | Name of the root span (or earliest span) |
| Services | Services participating in the trace |
| Spans | Span count |
| Duration | Total trace duration (ms) |
| Start | Relative start time |
| Status | Error indicator |

Press `Enter` to open the **waterfall detail** — a visual ASCII timeline showing each span's position, duration, parent/child relationships, service, and status. Use `J`/`K` to scroll.

The trace detail also includes a **latency histogram** showing the distribution of span durations across the trace.

### 4. Logs

Log explorer with two modes:

**Grouped mode** (default, toggle with `m`):
- Similar logs are grouped by fingerprint (numbers and hex strings normalized to `#`)
- Each group shows: representative message, severity, service, occurrence count, first/last time
- Ideal for spotting repeated errors

**Raw mode**:
- Individual log records, newest-first
- Each row shows: timestamp, severity, service, message
- Ideal for chronological investigation

Press `Enter` to see full log body, all attributes, and resource metadata.

When a log body is a JSON object, Autopsy automatically parses it into flattened key=value pairs (using dot notation for nested objects, e.g. `user.id`). These structured fields are displayed in the log detail pane and are searchable using `key=value` syntax in the search box (e.g. `user.id=42`).

### 5. Metrics

Metric series explorer.

Each series shows:

| Column | Description |
|--------|-------------|
| Service | Source service |
| Metric | Metric name |
| Kind | counter / gauge / histogram / timer / summary |
| Labels | Attribute key-value pairs |
| Last | Most recent value |
| Min / Mean / Max | Descriptive statistics |
| Stddev | Population standard deviation |
| Count | Retained data points |
| Trend | Normalized sparkline |

Press `Enter` to see the full sparkline, all data points, and statistics.

The metric detail includes a **value distribution histogram** showing how values are spread across observed ranges.

### 6. Dependencies

Inferred service-to-service dependency graph.

Edges are derived from parent/child span relationships across different services. Each edge shows:

| Column | Description |
|--------|-------------|
| From | Parent-span service |
| To | Child-span service |
| Calls | Observed call count |
| Errors | Error calls |
| Error rate | Errors / calls |
| Avg latency | Mean child-span latency (ms) |
| p95 latency | 95th percentile child-span latency (ms) |

Press `Enter` to see the full edge detail.

Press `m` to toggle between the **table view** (default) and the **ASCII service map** — a layered graph showing service topology with health-colored nodes and error-colored edges. The map uses topological layering to position services left-to-right based on call hierarchy.

---

## Keybindings

### Global navigation

| Key | Action |
|-----|--------|
| `1` | Switch to Overview |
| `2` | Switch to Services |
| `3` | Switch to Traces |
| `4` | Switch to Logs |
| `5` | Switch to Metrics |
| `6` | Switch to Dependencies |
| `Tab` | Next workspace |
| `Shift+Tab` | Previous workspace |
| `q` | Quit |
| `Ctrl+C` | Force quit |
| `m` | Toggle service map / table view (Dependencies tab) |

### List navigation

| Key | Action |
|-----|--------|
| `j` / `↓` | Move selection down |
| `k` / `↑` | Move selection up |
| `g` | Jump to first item |
| `G` | Jump to last item |

### Global filters

| Key | Action |
|-----|--------|
| `s` | Open service picker |
| `n` | Cycle environment facet |
| `t` | Cycle time range (`all` → `5m` → `15m` → `1h`) |
| `e` | Toggle errors-only |
| `/` | Search current workspace |
| `c` | Clear all filters |
| `Esc` | Close detail or clear filters |

### Detail pane

| Key | Action |
|-----|--------|
| `Enter` | Open/close detail (not in Overview) |
| `J` | Scroll detail down |
| `K` | Scroll detail up |

### Logs-specific

| Key | Action |
|-----|--------|
| `v` | Cycle minimum severity (Trace → Debug → Info → Warn → Error → Fatal) |
| `m` | Toggle grouped / raw log mode |
| `key=value` | Search structured log fields (in search box) |

### Overlays

| Key | Action |
|-----|--------|
| `?` | Open keyboard help |
| `:` | Open command palette |

---

## Overlays

### Service picker (`s`)

A filterable list of all discovered services plus "All services".

- Type to filter the list
- `j`/`k` to navigate
- `Enter` to select and apply the service filter
- `Esc` to cancel

### Command palette (`:`)

A fuzzy-searchable list of commands:

| Command | Description |
|---------|-------------|
| `overview` | Open fleet overview |
| `services` | Open service catalog |
| `traces` | Open trace explorer |
| `logs` | Open log explorer |
| `metrics` | Open metric explorer |
| `dependencies` | Open dependency map |
| `errors` | Toggle errors-only facet |
| `group logs` | Toggle grouped/raw logs |
| `map` | Toggle service map / table view (Dependencies tab) |
| `clear filters` | Clear all global facets |
| `help` | Open keyboard reference |

- Type to filter
- `j`/`k` to navigate
- `Enter` to execute
- `Esc` to cancel

### Help (`?`)

Shows the full keybinding reference. Press `?`, `Esc`, or `q` to close.

---

## Filter bar

The filter bar (below the tab bar) shows the active global facets:

```
Service: checkout-service  Env: production  Time: 15m  Errors: on  Search: timeout
```

All filters are global — they apply across every workspace simultaneously. This lets you isolate a single service and see its traces, logs, metrics, and dependencies without re-applying filters per tab.

### Filter interactions

| Filter | Affects |
|--------|---------|
| Service | All workspaces except Overview |
| Environment | Services, Traces, Logs, Metrics, Dependencies |
| Time range | Traces, Logs, Metrics (not Services — catalog is lifetime) |
| Errors only | Traces, Logs, Dependencies |
| Search | Traces, Logs, Metrics, Services, Dependencies |

---

## Responsive layout

The TUI adapts its layout based on terminal width:

- **Wide terminals (120+ cols):** Detail panes render side-by-side with the list (horizontal split)
- **Narrow terminals (< 120 cols):** Detail panes render below the list (vertical split) or as a full overlay

The status bar shows `layout adapted to terminal size` when the terminal is resized.

---

## Tips

1. **Start with the Services tab** — identify unhealthy services, then use `s` to filter to one and switch to Traces/Logs to investigate
2. **Use `e` (errors-only)** to quickly find failing traces and error logs
3. **Use `t` (time range)** to focus on recent issues — `5m` is great for active incidents
4. **In Logs, use grouped mode** (`m` to toggle) to see error patterns, then switch to raw mode for chronology
5. **The Dependencies tab** is most useful when you have multi-service traces — it shows which service is calling which and where errors concentrate
6. **Press `?`** any time you forget a keybinding
7. **Use `m` on the Dependencies tab** to switch to the ASCII service map for a visual topology view of your microservices
8. **Search structured log fields** with `key=value` syntax — e.g. `user.id=42` finds all logs where the `user.id` field contains `42`
9. **Use `autopsy tail`** in a separate terminal to live-stream incoming telemetry without the TUI — great for piped debugging
10. **Use `autopsy export`** to save the current in-memory session to a JSON file for sharing or archiving

---

## See also

- [[Quick Start]] — get started in 5 minutes
- [[Health and Scoring]] — how health status is determined
- [[Configuration]] — CLI flags and bind addresses
- [[Configuration]] — `autopsy tail` and `autopsy export` subcommands
