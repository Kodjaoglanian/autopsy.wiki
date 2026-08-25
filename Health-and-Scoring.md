# Health and Scoring

Autopsy automatically classifies each discovered service's health from retained telemetry. This page explains exactly how the classification and score work.

---

## Health status

Each service is classified into one of four states:

| Status | Color | Meaning |
|--------|-------|---------|
| **Healthy** | Green | Error rate and p95 latency are below warning thresholds |
| **Warning** | Yellow | Error rate >= 2% or p95 latency >= 500ms |
| **Critical** | Red | Error rate >= 10% or p95 latency >= 2000ms |
| **Unknown** | Gray | No spans or logs available to assess health |

### Classification logic

```
if span_count == 0 AND log_count == 0:
    → Unknown
elif error_rate >= 0.10 OR p95_ms >= 2000:
    → Critical
elif error_rate >= 0.02 OR p95_ms >= 500:
    → Warning
else:
    → Healthy
```

The check is a **short-circuit OR** — either condition alone triggers the higher severity.

### What counts as an error

| Signal | Error condition |
|--------|----------------|
| Span | `status_code == 2` (OTel status ERROR) |
| Log | Severity level is `Error` or `Fatal` |

### Error rate calculation

```
error_rate = error_count / (span_count + log_count)
```

Where:
- `error_count` = error spans + error/fatal logs
- `span_count` = retained spans for this service
- `log_count` = retained logs for this service

### p95 latency calculation

Only **root spans** (spans without a parent span id) contribute to latency percentiles. This measures end-to-end request latency, not internal span duration.

1. Collect all root span durations (in ms) for the service
2. Sort by duration
3. Linearly interpolate the 95th percentile

The same method computes p50 (median) and p99.

---

## Health score (0-100)

The score is a single number that penalizes error rate and latency:

```
score = 100 - error_penalty - latency_penalty
```

| Component | Formula | Max penalty |
|-----------|---------|-------------|
| Error penalty | `error_rate × 600` | 60 points |
| Latency penalty | `p95_ms / 50` | 40 points |
| **Score** | `100 - error_penalty - latency_penalty` | Clamped to 0-100 |

### How the penalties scale

**Error penalty:**
- 0% errors → 0 points penalty
- 2% errors → 12 points penalty
- 5% errors → 30 points penalty
- 10% errors → 60 points penalty (capped)

**Latency penalty:**
- 0ms p95 → 0 points penalty
- 100ms p95 → 2 points penalty
- 500ms p95 → 10 points penalty
- 1000ms p95 → 20 points penalty
- 2000ms p95 → 40 points penalty (capped)

### Example scores

| Error rate | p95 latency | Error penalty | Latency penalty | Score | Status |
|-----------|-------------|---------------|-----------------|-------|--------|
| 0% | 100ms | 0 | 2 | **98** | Healthy |
| 1% | 200ms | 6 | 4 | **90** | Healthy |
| 3% | 600ms | 18 | 12 | **70** | Warning |
| 5% | 800ms | 30 | 16 | **54** | Warning |
| 12% | 300ms | 60 (capped) | 6 | **34** | Critical |
| 15% | 3000ms | 60 (capped) | 40 (capped) | **0** | Critical |

### Unknown services

Services with no retained spans or logs get a score of **0** and status **Unknown**. This happens when:
- A service was discovered (appeared in the catalog) but all its signals have been evicted from the ring buffer
- A service only sends metrics (no spans or logs)

---

## Throughput

Throughput is root spans per second over the observed interval:

```
throughput = root_span_count / (last_root_start - first_root_start) in seconds
```

Only root spans with non-zero start timestamps contribute. Fewer than 2 root spans yields 0 throughput.

---

## Global summary

The Overview workspace aggregates across all services:

| Metric | Calculation |
|--------|-------------|
| Service count | Total discovered services |
| Healthy / Warning / Critical / Unknown | Count by status |
| Total spans / traces / logs / metrics | Sum across services |
| Total errors | Sum of error spans + error/fatal logs |
| Overall error rate | Total errors / (total spans + total logs) |
| Weighted p95 | Trace-count-weighted mean of per-service p95 |

---

## Dependency edge health

Dependency edges (in the Dependencies tab) have their own metrics:

| Metric | Calculation |
|--------|-------------|
| Call count | Number of child spans from `from` to `to` |
| Error count | Child spans with `status_code == 2` |
| Error rate | Error count / call count |
| Avg latency | Mean child-span duration (ms) |
| p95 latency | 95th percentile child-span duration (ms) |

Edges are sorted by error count (descending), then call count (descending).

---

## Latency histograms

Autopsy v1.2.0 introduces real histograms that visualize latency and value distributions as ASCII bar charts:

| Location | Histogram |
|----------|-----------|
| Services detail | Root span latency distribution (12 log-scale buckets: <1ms to >5s) |
| Traces detail | Span duration distribution within the trace |
| Dependencies detail | Call latency distribution per edge |
| Metrics detail | Value distribution (12 equal-width buckets spanning observed min-max) |

### Latency bucket boundaries

| Bucket | Range |
|--------|-------|
| 0 | < 1ms |
| 1 | 1-5ms |
| 2 | 5-10ms |
| 3 | 10-25ms |
| 4 | 25-50ms |
| 5 | 50-100ms |
| 6 | 100-250ms |
| 7 | 250-500ms |
| 8 | 500ms-1s |
| 9 | 1-2s |
| 10 | 2-5s |
| 11 | > 5s |

Non-finite values (NaN, Infinity) and negative values are excluded from histograms. The tallest bucket is highlighted in warning color.

---

## Desktop notifications

When a service transitions to **Critical** health state, Autopsy sends an OS-native desktop notification:

| Platform | Mechanism |
|----------|-----------|
| Linux | `notify-send` (libnotify) |
| macOS | `osascript` (display notification with Basso sound) |
| Windows | PowerShell toast via `System.Windows.Forms` |

Notifications are triggered during the TUI's snapshot refresh (4Hz). The app tracks which services were already critical to avoid duplicate alerts — only **newly critical** services trigger a notification.

The notification includes the service name and a summary with error rate, p95 latency, and health score.

---

## How health evolves over time

Health is computed from **retained** telemetry, not lifetime totals. As the ring buffer evicts old data:

- Old errors leave the buffer → error rate decreases → status may improve
- Old slow spans leave the buffer → p95 decreases → status may improve
- New errors enter → error rate increases → status may worsen

This means health reflects **recent** behavior, not historical. Use the time range filter (`t`) to further narrow the window.

The service catalog retains **lifetime** counters (total spans, total errors, first seen, last seen) even after ring buffer eviction — but health classification uses only the retained signals.

---

## See also

- [[State Management]] — ring buffers and retention
- [[State Management]] — Histogram struct internals
- [[TUI Guide]] — how to view health in the Services tab
- [[Architecture]] — where analytics are computed
