---
name: seeflow-metrics-skill
description: Query and analyze Seeflow eBPF container observability metrics via Prometheus. Use when the user asks about container resource usage (CPU/memory/disk/network), L7 protocol latency (HTTP, Postgres, Redis, MySQL, Kafka, etc.), JVM/GC performance, OOM events, TCP connection analysis, application type detection, or any Seeflow-specific metrics. Trigger on queries like "show me container metrics", "why is my pod slow", "check resource usage", "analyze latency", "which pod is OOM", "JVM heap usage", "network retransmits", "L7 protocol latency", "disk I/O delay", or any PromQL query against container_* or node_* metrics. Use this skill whenever the user mentions Seeflow, container observability, eBPF metrics, Prometheus queries about containers, or needs to understand container behavior from metrics.
license: MIT
compatibility: opencode
metadata:
  version: "1.0.0"
  requires: "prometheus-mcp-server"
---

# Seeflow Metrics Skill

Query and analyze container observability metrics collected by Seeflow Agent — an eBPF-based K8s DaemonSet that captures deep container metrics and exports them to Prometheus.

## What Seeflow Agent Collects

Seeflow Agent uses eBPF to observe every container in a K8s cluster without code instrumentation.

```mermaid
graph LR
    subgraph K8S["K8s Cluster"]
        C["Containers<br/>"] --> eBPF["eBPF Probes<br/>CPU/Mem/L4/L7/JVM"]
        eBPF --> SA["Seeflow Agent<br/>(DaemonSet)"]
    end
    SA -->|"remote write"| P["Prometheus"]
    P -->|"HTTP API"| MCP["Prometheus<br/>MCP Server"]
    MCP -->|"6 MCP Tools"| Skill["seeflow<br/>metrics-skill"]
```

**Key differentiator from cAdvisor/KSM**: Seeflow captures L7 protocol-level metrics (HTTP, Postgres, Redis, MySQL, Kafka, MongoDB, etc.) and runtime internals (JVM GC, Python GIL) via kernel probes — no sidecar, no code change.

## Prerequisites

This skill assumes the **Prometheus MCP Server** (`pab1it0/prometheus-mcp-server`) is configured and connected. The MCP server provides these tools:

| Tool | Purpose |
|---|---|
| `execute_query` | Instant PromQL query at current or given timestamp |
| `execute_range_query` | Time-range query with start, end, step |
| `list_metrics` | List available metrics, with filter and pagination |
| `get_metric_metadata` | Get type/help/unit for metrics |
| `get_targets` | View scrape target health |

## Core Workflow

When the user asks a question about container behavior, follow this pattern:

### Step 1: Understand the Question

Map the user's natural language question to metric categories:

| User asks about... | Relevant metrics category |
|---|---|
| CPU usage / throttling | `container_resources_cpu_*` |
| Memory usage / OOM | `container_resources_memory_*`, `container_oom_kills_total` |
| Disk I/O / volume usage | `container_resources_disk_*` |
| Network latency / retransmits | `container_net_*` |
| L7 protocol performance (DB queries, HTTP requests) | `container_<protocol>_*` (queries/requests + duration) |
| JVM performance / GC pauses | `container_jvm_*` |
| Python GIL contention | `container_python_thread_lock_wait_time_seconds` |
| Application identity | `container_application_type`, `container_info` |
| Log patterns | `container_log_messages_total` |
| Service mapping (IP → hostname) | `ip_to_fqdn` |
| Node health | `node_*` metrics |

### Step 2: Discover Available Metrics (if needed)

If unsure about available metrics or labels, always use `list_metrics` with `filter_pattern="container_"` first. This is cheaper than guessing queries.

Common filter patterns:
- `filter_pattern="container_resources_cpu"` — CPU metrics
- `filter_pattern="container_resources_memory"` — Memory metrics
- `filter_pattern="container_net_tcp"` — TCP connection metrics
- `filter_pattern="container_http"` — HTTP L7 metrics
- `filter_pattern="container_jvm"` — JVM metrics
- `filter_pattern="container_oom"` — OOM kill tracking

### Step 3: Understand Metric Labels

Use `get_metric_metadata(metric="<name>")` to discover label dimensions. Common Seeflow labels:

| Label | Meaning | Example |
|---|---|---|---|
| `container_id` | Full container path: `/k8s/<ns>/<pod>/<container>` or `/docker/<name>` | `/k8s/production/nginx-x2k3j/nginx` |
| `image` | Container image SHA (on `container_info`) | `sha256:48c5e81c...` |
| `instance` | Prometheus scrape target (hostname) | `tcse-v100-01` |
| `job` | Always `seeflow-agent` | `seeflow-agent` |
| `machine_id` | Host machine ID | `d3d1c822...` |
| `system_uuid` | System UUID from DMI | `16e03ef0-dac3-...` |
| `destination` | Remote IP:port (pre-redirect) | `10.96.1.222:9090` |
| `actual_destination` | Resolved IP:port (post-redirect) | `10.0.0.7:9090` |
| `application_type` | Detected runtime | `java`, `mysql`, `python` |
| `mount_point` | Volume mount path | `/data` |
| `device` | Disk device | `/dev/sda1` |
| `jvm` | JVM command line / jar path | `/app/service-1.0.jar` |
| `gc` | GC collector name | `G1 Young Generation`, `MSC`, `PSScavenge` |

> **Parsing K8s identity**: Use `label_replace()` to extract namespace/pod from `container_id`:
> ```promql
> label_replace(metric, "namespace", "$1", "container_id", "/k8s/([^/]+)/.*")
> ```

### Step 4: Query and Analyze

Execute PromQL queries. Present results with **context** — raw numbers mean nothing. Always include:

1. **What you queried** (the PromQL)
2. **What the numbers mean** (interpretation)
3. **Whether it's normal or problematic** (thresholds)
4. **Link to Prometheus UI** (the MCP server returns `links` in results — share them)

```mermaid
flowchart TD
    START(["👤 Question"]) --> S1["🔍 Map to category"]
    S1 --> S2["📋 list_metrics(filter)"]
    S2 -->|"present"| S3["ℹ️ get_metadata()"]
    S2 -->|"absent"| WHY["Explain limitation"]
    S3 --> S4["📊 execute_query()"]
    S4 -->|"meaningful"| DONE["✅ Analysis + link"]
    S4 -->|"empty"| FIX["Troubleshoot raw/labels/window"]
    FIX --> S2

    style START fill:#e0f7fa,stroke:#00bcd4
    style DONE fill:#e8f5e9,stroke:#4caf50
```

## Metric Reference

Full metric catalog: read `references/metrics-catalog.md` for the complete listing.

### Quick Metric Index

**CPU:**
- `container_resources_cpu_usage_seconds_total` — total CPU consumed (rate for %)
- `container_resources_cpu_limit_cores` — CPU limit
- `container_resources_cpu_throttled_seconds_total` — throttle time
- `container_resources_cpu_delay_seconds_total` — CPU wait time (runnable but not scheduled)

**Memory:**
- `container_resources_memory_rss_bytes` — physical memory (no page cache)
- `container_resources_memory_cache_bytes` — page cache
- `container_resources_memory_limit_bytes` — memory limit
- `container_oom_kills_total` — OOM kill count

**Disk:**
- `container_resources_disk_read_bytes_total` / `disk_written_bytes_total` — I/O throughput
- `container_resources_disk_reads_total` / `disk_writes_total` — IOPS
- `container_resources_disk_delay_seconds_total` — I/O wait (highly useful for storage troubleshooting)
- `container_resources_disk_used_bytes` / `disk_size_bytes` — volume usage

**Network:**
- `container_net_tcp_successful_connects_total` / `failed_connects_total` — connection rates
- `container_net_tcp_connection_time_seconds_total` — connection setup time
- `container_net_latency_seconds` — RTT to remote IPs
- `container_net_tcp_retransmits_total` — TCP retransmissions (packet loss indicator)
- `container_net_tcp_active_connections` — active outbound connections

**L7 Protocols** (all have `_total` for count and `_duration_seconds_total` for latency):
- `container_http_requests_*` — HTTP
- `container_postgres_queries_*` — PostgreSQL
- `container_redis_queries_*` — Redis
- `container_mysql_queries_*` — MySQL
- `container_mongo_queries_*` — MongoDB
- `container_kafka_requests_*` — Kafka
- `container_cassandra_queries_*` — Cassandra
- `container_rabbitmq_messages_total` — RabbitMQ (count only)
- `container_nats_messages_total` — NATS (count only)
- `container_dubbo_requests_*` — Dubbo
- `container_dns_requests_*` — DNS

**JVM:**
- `container_jvm_heap_used_bytes` / `heap_size_bytes` — heap usage
- `container_jvm_gc_time_seconds` — GC time per collector (rate to see GC pressure)
- `container_jvm_safepoint_time_seconds` / `safepoint_sync_time_seconds` — STW pauses

**Other:**
- `container_application_type` — detected runtime (1 if present)
- `container_restarts_total` — restart count
- `container_log_messages_total` — log volume by pattern
- `ip_to_fqdn` — DNS resolution mapping
- `container_python_thread_lock_wait_time_seconds` — GIL contention

**Node:**
- `node_resources_cpu_usage_seconds_total` — CPU by mode (user/system/iowait)
- `node_resources_memory_*` — memory stats
- `node_resources_disk_reads_total` / `writes_total` — disk IO
- `node_net_*` — network interface stats

## Common Analysis Recipes

Quick navigation — which recipe to use:

```mermaid
flowchart LR
    Q["❓ Problem?"] --> CPU["CPU slow?"]
    Q --> MEM["Memory high?"]
    Q --> NET["Network errors?"]
    Q --> DB["DB slow?"]
    Q --> GC["Java GC?"]
    Q --> OPS["What's running?"]

    CPU --> R1["① CPU %"]
    CPU --> R2["② Throttling"]
    MEM --> R3["③ OOM Risk"]
    MEM --> R8["⑧ Top Mem"]
    NET --> R5["⑤ TCP/Retrans"]
    DB --> R4["④ DB Latency"]
    GC --> R6["⑥ JVM GC"]
    OPS --> R9["⑨ App Discovery"]

    style Q fill:#263238,stroke:#546e7a,color:#fff
```

### 1. CPU Usage Percentage

```promql
# Per-container CPU usage as % of limit
100 * rate(container_resources_cpu_usage_seconds_total[5m])
  / on(container_id) container_resources_cpu_limit_cores

# Without limits, use node cores
100 * rate(container_resources_cpu_usage_seconds_total[5m])
  / on(machine_id) node_resources_cpu_logical_cores
```

**Interpretation**: >80% sustained = bottleneck. >90% with throttling = severe.

### 2. CPU Throttling Detection

```promql
# Throttle rate — high values mean limit is too tight
rate(container_resources_cpu_throttled_seconds_total[5m])
```

**Interpretation**: Any non-zero rate means the container is being throttled. Compare with CPU delay.

### 3. Memory OOM Risk

```promql
# Memory utilization %
100 * container_resources_memory_rss_bytes
  / container_resources_memory_limit_bytes

# OOM kill rate
rate(container_oom_kills_total[5m])
```

**Interpretation**: RSS >85% of limit = risk zone. Non-zero OOM kill rate = immediate action needed.

### 4. L7 Latency Analysis

```promql
# Average latency (use histogram_quantile for percentiles)
rate(container_http_requests_duration_seconds_total[5m])
  / rate(container_http_requests_total[5m])

# P99 latency (histogram)
histogram_quantile(0.99,
  rate(container_postgres_queries_duration_seconds_total[5m]))
```

**Interpretation**: Compare latency across destinations. Sudden spikes in one destination = that service is the bottleneck.

### 5. Network Troubleshooting

```promql
# TCP retransmit ratio — high = packet loss
rate(container_net_tcp_retransmits_total[5m])
  / rate(container_net_tcp_successful_connects_total[5m])

# Connection failure rate
rate(container_net_tcp_failed_connects_total[5m])

# Network RTT by destination
container_net_latency_seconds
```

**Interpretation**: Retransmit ratio >1% = network issue. High RTT to specific destination = remote service or network path problem.

### 6. JVM GC Pressure

```promql
# GC time per second — if growing, GC is struggling
rate(container_jvm_gc_time_seconds[5m])

# Heap usage %
100 * container_jvm_heap_used_bytes / container_jvm_heap_size_bytes
```

**Interpretation**: GC time >100ms/s is high. Heap >85% with increasing GC = memory leak likely.

### 7. Disk I/O Bottleneck

```promql
# I/O delay rate — how much time processes spend waiting for I/O
rate(container_resources_disk_delay_seconds_total[5m])

# Disk latency per operation
rate(container_resources_disk_delay_seconds_total[5m])
  / rate(container_resources_disk_reads_total[5m])
```

**Interpretation**: High disk delay = storage is the bottleneck. Compare across mount points.

### 8. Top Resource Consumers

```promql
# Top 5 CPU consumers
topk(5, rate(container_resources_cpu_usage_seconds_total[5m]))

# Top 5 memory consumers
topk(5, container_resources_memory_rss_bytes)

# Top 5 by network bytes sent
topk(5, rate(container_net_tcp_bytes_sent_total[5m]))
```

### 9. Application Discovery

```promql
# What applications are running on this cluster?
container_application_type

# What images are deployed?
count by (image) (container_info)
```

### 10. Log Pattern Analysis

```promql
# Log volume by severity and pattern
topk(10,
  rate(container_log_messages_total[5m]))
```

**Interpretation**: Use `sample` label to see the log message pattern. Spikes in ERROR level = indicate investigation needed.

## Conditional Metrics

Some metrics depend on eBPF probe capabilities and may be absent from live data. Always check availability before querying:

| Category | Conditional metrics | Required condition |
|---|---|---|
| L7 Protocols | `container_http_*`, `container_postgres_*`, `container_redis_*`, `container_mysql_*`, `container_mongo_*`, `container_kafka_*`, `container_cassandra_*`, `container_rabbitmq_*`, `container_nats_*`, `container_dubbo_*`, `container_dns_*` | eBPF must decode the protocol (TLS-encrypted traffic cannot be decoded) |
| Network RTT | `container_net_latency_seconds` | Seeflow must actively probe RTT |
| DNS mapping | `ip_to_fqdn` | DNS requests must be observed |
| Log patterns | `container_log_messages_total` | Log pattern extraction enabled |
| Python GIL | `container_python_thread_lock_wait_time_seconds` | Python perf events available |

**How to check**: Use `list_metrics(filter_pattern="<prefix>")` before querying. If the metric is absent, explain to the user why it might be unavailable.

## Troubleshooting Empty Results

When a query returns empty, don't assume the metric is missing. Common causes:

1. **Zero-value counter with `> 0` filter**: Counters like `container_resources_disk_delay_seconds_total` may have value 0. `rate(metric[5m]) > 0` returns empty. Solution: query raw value first:
   ```promql
   # Check if counter exists (value may be 0)
   container_resources_disk_delay_seconds_total
   ```

2. **Label mismatch**: K8s identity uses `container_id` not separate `namespace`/`pod` labels. Use `label_replace()` to extract.

3. **Large result sets**: Queries returning 100+ time series may hit output limits. Add label filters to narrow scope:
   ```promql
   container_info{container_id=~".*namespace-name.*"}
   ```

4. **Rate window too short**: Low-activity containers may show empty `rate()` over short windows. Increase window to `[15m]` or `[1h]`.

## Query Design Principles

1. **Always use `rate()` for counters.** Seeflow metrics ending in `_total` are Prometheus counters — they only increase. Use `rate(metric[5m])` to get per-second rate.

2. **Rich labels make queries powerful.** Seeflow tracks `destination`, `actual_destination`, `application_type`, `jvm`, `gc`, `mount_point`, `device`, `volume` — use them to slice data. Example: `rate(container_postgres_queries_total{actual_destination=~".*postgres.*"}[5m])` isolates database traffic.

3. **Correlate layers.** Seeflow captures L3/L4 (TCP) AND L7 (protocol). When debugging slow responses, check both: L7 latency vs TCP RTT. If L7 latency is high but TCP RTT is low → the remote application is slow. If TCP RTT is also high → network or infrastructure.

4. **Range queries for trends.** Use `execute_range_query` when the user asks "over the last hour", "during the deployment", or wants a trend. Use `step` proportional to the time range (15s for 15min, 1m for 1h, 5m for 6h).

5. **Present, don't just dump.** After running a query, always:
   - Name the top offenders
   - Compare to reasonable thresholds
   - Suggest next diagnostic step if the result is abnormal
   - Share the Prometheus UI link from the result's `links` field
