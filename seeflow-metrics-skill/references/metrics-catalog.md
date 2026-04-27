# Seeflow Agent Metric Catalog

Complete reference of all metrics exported by Seeflow Agent (job=`seeflow-agent`).

## Table of Contents

- [Common Labels](#common-labels)
- [Node Metrics](#node-metrics)
- [Container Info](#container-info)
- [CPU Metrics](#cpu-metrics)
- [Memory Metrics](#memory-metrics)
- [Disk Metrics](#disk-metrics)
- [Network Metrics](#network-metrics)
- [L7 Protocol Metrics](#l7-protocol-metrics)
- [JVM Metrics](#jvm-metrics)
- [Python Metrics](#python-metrics)
- [Log Metrics](#log-metrics)
- [Application & Service](#application--service)

---

## Common Labels

All Seeflow metrics carry these identifying labels. K8s identity is encoded in `container_id` rather than separate `namespace`/`pod`/`container` labels.

| Label | Type | Description |
|---|---|---|
| `container_id` | string | Full container path: `/k8s/<namespace>/<pod>/<container>` or `/docker/<name>` |
| `image` | string | Container image SHA (on `container_info` only) |
| `instance` | string | Prometheus scrape target (node hostname) |
| `job` | string | Always `seeflow-agent` |
| `machine_id` | string | Unique host machine ID |
| `system_uuid` | string | System UUID from DMI |

> **Parsing K8s identity from `container_id`**: Use PromQL `label_replace()` to extract namespace/pod/container:
> ```promql
> label_replace(metric, "namespace", "$1", "container_id", "/k8s/([^/]+)/.*")
> label_replace(metric, "pod", "$1", "container_id", "/k8s/[^/]+/([^/]+)/.*")
> ```

---

## Node Metrics

| Metric Name | Type | Labels | Description |
|---|---|---|---|
| `node_info` | Gauge (1) | `hostname`, `kernel_version` | Node identity |
| `node_cloud_info` | Gauge (1) | `provider`, `account_id`, `instance_id`, `instance_type`, `instance_life_cycle`, `region`, `availability_zone`, `availability_zone_id`, `local_ipv4`, `public_ipv4` | Cloud provider metadata |
| `node_uptime_seconds` | Gauge | — | Node uptime |
| `node_resources_cpu_usage_seconds_total` | Counter | `mode` (user, system, iowait, idle, steal, etc.) | CPU time by mode |
| `node_resources_cpu_logical_cores` | Gauge | — | Logical CPU core count |
| `node_resources_memory_total_bytes` | Gauge | — | Total physical memory |
| `node_resources_memory_free_bytes` | Gauge | — | Unassigned memory |
| `node_resources_memory_available_bytes` | Gauge | — | Available memory (includes reclaimable) |
| `node_resources_memory_cached_bytes` | Gauge | — | Page cache usage |
| `node_resources_disk_reads_total` | Counter | `device` | Disk read operations |
| `node_resources_disk_writes_total` | Counter | `device` | Disk write operations |
| `node_resources_disk_read_bytes_total` | Counter | `device` | Bytes read from disk |
| `node_resources_disk_written_bytes_total` | Counter | `device` | Bytes written to disk |
| `node_resources_disk_read_time_seconds_total` | Counter | `device` | Time spent reading |
| `node_resources_disk_write_time_seconds_total` | Counter | `device` | Time spent writing |
| `node_resources_disk_io_time_seconds_total` | Counter | `device` | Total I/O time |
| `node_net_interface_ip` | Gauge | `device` | Interface IP address |
| `node_net_interface_up` | Gauge (0/1) | `device` | Interface up status |
| `node_net_received_bytes_total` | Counter | `device` | Bytes received |
| `node_net_transmitted_bytes_total` | Counter | `device` | Bytes transmitted |
| `node_net_received_packets_total` | Counter | `device` | Packets received |
| `node_net_transmitted_packets_total` | Counter | `device` | Packets transmitted |

### Typical Queries

```promql
# CPU utilization per mode
rate(node_resources_cpu_usage_seconds_total{mode="user"}[5m])

# Memory usage %
100 * (1 - node_resources_memory_available_bytes / node_resources_memory_total_bytes)

# Network throughput per interface
rate(node_net_received_bytes_total[5m])
```

---

## Container Info

| Metric Name | Type | Labels | Description |
|---|---|---|---|
| `container_info` | Gauge (1) | `image` | Container identity metadata (image SHA) |
| `container_restarts_total` | Counter | — | Times the container restarted |

### Typical Queries

```promql
# Restart rate (abnormal restarts indicate crashes)
rate(container_restarts_total[1h]) > 0

# Images running on the cluster
count by (image) (container_info)
```

---

## CPU Metrics

| Metric Name | Type | Labels | Description |
|---|---|---|---|
| `container_resources_cpu_limit_cores` | Gauge | — | CPU limit in cores; 0 = no limit |
| `container_resources_cpu_usage_seconds_total` | Counter | — | Total CPU time consumed |
| `container_resources_cpu_delay_seconds_total` | Counter | — | Time runnable processes waited for CPU |
| `container_resources_cpu_throttled_seconds_total` | Counter | — | Time CPU usage was throttled |

### Interpretation Guide

- **`cpu_delay`** measures scheduling latency — your processes want to run but can't get a core. High delay + high usage = CPU starved. High delay + low usage = noisy neighbor.
- **`cpu_throttled`** measures cgroup throttling — your CPU limit is too tight. Compare throttle rate against usage rate to assess severity.
- **`cpu_limit_cores`** = 0 means no cgroup CPU limit is set (the container can burst to node capacity).

### Typical Queries

```promql
# Container CPU usage as % of limit
100 * rate(container_resources_cpu_usage_seconds_total[5m])
  / on(container) container_resources_cpu_limit_cores

# Without limits — % of node cores
100 * rate(container_resources_cpu_usage_seconds_total[5m])
  / on(machine_id) node_resources_cpu_logical_cores

# CPU delay rate (seconds waiting per second running)
rate(container_resources_cpu_delay_seconds_total[5m])

# Throttle rate
rate(container_resources_cpu_throttled_seconds_total[5m])
```

---

## Memory Metrics

| Metric Name | Type | Labels | Description |
|---|---|---|---|
| `container_resources_memory_limit_bytes` | Gauge | — | Memory limit; 0 = no limit |
| `container_resources_memory_rss_bytes` | Gauge | — | Physical memory (anonymous + shmem, no page cache) |
| `container_resources_memory_cache_bytes` | Gauge | — | Page cache memory |
| `container_oom_kills_total` | Counter | — | OOM killer invocations for this container |

### Interpretation Guide

- **`memory_rss`** is the "real" memory usage. Compare it against `memory_limit` for OOM risk assessment.
- **`memory_cache`** is page cache — reclaimable under pressure. RSS + Cache = working set.
- **`oom_kills`** is a counter — use `rate()` to see recent kills. ANY non-zero rate is critical.

### Typical Queries

```promql
# Memory utilization %
100 * container_resources_memory_rss_bytes
  / container_resources_memory_limit_bytes

# OOM kill rate (critical if non-zero)
rate(container_oom_kills_total[5m])

# Cache-heavy containers (potential for memory pressure)
topk(5, container_resources_memory_cache_bytes)
```

---

## Disk Metrics

| Metric Name | Type | Labels | Description |
|---|---|---|---|
| `container_resources_disk_size_bytes` | Gauge | `mount_point`, `device`, `volume` | Volume total capacity |
| `container_resources_disk_used_bytes` | Gauge | `mount_point`, `device`, `volume` | Volume used capacity |
| `container_resources_disk_reserved_bytes` | Gauge | `mount_point`, `device`, `volume` | Volume reserved capacity |
| `container_resources_disk_reads_total` | Counter | `mount_point`, `device`, `volume` | Read operations completed |
| `container_resources_disk_read_bytes_total` | Counter | `mount_point`, `device`, `volume` | Bytes read |
| `container_resources_disk_writes_total` | Counter | `mount_point`, `device`, `volume` | Write operations completed |
| `container_resources_disk_written_bytes_total` | Counter | `mount_point`, `device`, `volume` | Bytes written |
| `container_resources_disk_delay_seconds_total` | Counter | — | Time processes waited for I/O |

### Interpretation Guide

- **`disk_delay`** is the single most useful metric for diagnosing storage bottlenecks. High delay = storage is the bottleneck, not CPU/network.
- Label `device` shows the physical device (e.g., `/dev/sda1`), `volume` shows the PVC name for K8s volumes.
- Compare `disk_used` vs `disk_size` for capacity planning.

### Typical Queries

```promql
# I/O throughput (read)
rate(container_resources_disk_read_bytes_total[5m])

# I/O delay rate
rate(container_resources_disk_delay_seconds_total[5m])

# Volume usage %
100 * container_resources_disk_used_bytes / container_resources_disk_size_bytes

# IOPS
rate(container_resources_disk_reads_total[5m])
```

---

## Network Metrics

| Metric Name | Type | Labels | Description |
|---|---|---|---|
| `container_net_tcp_listen_info` | Gauge (1) | `listen_addr`, `proxy` | Listening addresses of the container |
| `container_net_tcp_successful_connects_total` | Counter | `destination`, `actual_destination` | Successful TCP connections |
| `container_net_tcp_failed_connects_total` | Counter | `destination` | Failed TCP connections |
| `container_net_tcp_connection_time_seconds_total` | Counter | `destination`, `actual_destination` | Time spent establishing connections |
| `container_net_tcp_active_connections` | Gauge | `destination`, `actual_destination` | Currently active outbound connections |
| `container_net_tcp_retransmits_total` | Counter | `destination`, `actual_destination` | TCP segments retransmitted |
| `container_net_latency_seconds` | Gauge | `destination_ip` | Round-trip time to remote IP. **Conditional** — only present when Seeflow actively measures RTT |
| `container_net_tcp_bytes_sent_total` | Counter | `destination`, `actual_destination` | Bytes sent |
| `container_net_tcp_bytes_received_total` | Counter | `destination`, `actual_destination` | Bytes received |

### Key Labels

- **`destination`**: The original target address as seen by the container (before DNAT/redirection)
- **`actual_destination`**: The resolved destination post-redirection (actual service IP)
- **`destination_ip`**: Remote IP address (for `net_latency`)

### Interpretation Guide

- **TCP retransmits** signal packet loss. `rate(retransmits)/rate(successful_connects)` > 1% is problematic.
- **`actual_destination`** vs `destination` can reveal service mesh / iptables redirection.
- **`connection_time`** rate measures TCP handshake performance. Spike = network or remote service slow to accept.
- **`net_latency`** is a gauge — use it directly, not with `rate()`. Compare RTT across destinations.

### Typical Queries

```promql
# Connection success/failure rates
rate(container_net_tcp_successful_connects_total[5m])
rate(container_net_tcp_failed_connects_total[5m])

# TCP retransmit ratio
rate(container_net_tcp_retransmits_total[5m])
  / rate(container_net_tcp_successful_connects_total[5m])

# Active connections per destination
container_net_tcp_active_connections

# Network RTT
container_net_latency_seconds
```

---

## L7 Protocol Metrics

> **⚠️ Conditional**: These metrics are only present when Seeflow's eBPF probes successfully decode L7 protocol traffic. If containers use TLS, the probes cannot decode the protocol and metrics will be absent. Always check availability with `list_metrics` before querying.

Seeflow's eBPF probes decode application-layer protocols. Each protocol has a **request/query count** (Counter) and a **latency histogram** (Histogram) where applicable.

### HTTP

| Metric Name | Type | Description |
|---|---|---|
| `container_http_requests_total` | Counter | Outbound HTTP request count |
| `container_http_requests_duration_seconds_total` | Histogram | HTTP response time |

### PostgreSQL

| Metric Name | Type | Description |
|---|---|---|
| `container_postgres_queries_total` | Counter | Outbound Postgres query count |
| `container_postgres_queries_duration_seconds_total` | Histogram | Query execution time |

### Redis

| Metric Name | Type | Description |
|---|---|---|
| `container_redis_queries_total` | Counter | Outbound Redis command count |
| `container_redis_queries_duration_seconds_total` | Histogram | Command execution time |

### MySQL

| Metric Name | Type | Description |
|---|---|---|
| `container_mysql_queries_total` | Counter | Outbound MySQL query count |
| `container_mysql_queries_duration_seconds_total` | Histogram | Query execution time |

### MongoDB

| Metric Name | Type | Description |
|---|---|---|
| `container_mongo_queries_total` | Counter | Outbound MongoDB query count |
| `container_mongo_queries_duration_seconds_total` | Histogram | Query execution time |

### Memcached

| Metric Name | Type | Description |
|---|---|---|
| `container_memcached_queries_total` | Counter | Outbound Memcached command count |
| `container_memcached_queries_duration_seconds_total` | Histogram | Command execution time |

### Kafka

| Metric Name | Type | Description |
|---|---|---|
| `container_kafka_requests_total` | Counter | Outbound Kafka API request count |
| `container_kafka_requests_duration_seconds_total` | Histogram | Request duration |

### Cassandra

| Metric Name | Type | Description |
|---|---|---|
| `container_cassandra_queries_total` | Counter | Outbound Cassandra query count |
| `container_cassandra_queries_duration_seconds_total` | Histogram | Query execution time |

### RabbitMQ

| Metric Name | Type | Description |
|---|---|---|
| `container_rabbitmq_messages_total` | Counter | Messages produced or consumed |

> Note: RabbitMQ metrics are count-only (no latency histogram). The eBPF probe counts messages but cannot measure broker-side timing.

### NATS

| Metric Name | Type | Description |
|---|---|---|
| `container_nats_messages_total` | Counter | Messages produced or consumed |

### Dubbo

| Metric Name | Type | Description |
|---|---|---|
| `container_dubbo_requests_total` | Counter | Outbound Dubbo RPC call count |
| `container_dubbo_requests_duration_seconds_total` | Histogram | RPC response time |

### DNS

| Metric Name | Type | Description |
|---|---|---|
| `container_dns_requests_total` | Counter | Outbound DNS query count |
| `container_dns_requests_duration_seconds_total` | Histogram | DNS resolution time |

### L7 Typical Queries

```promql
# Postgres QPS per destination
rate(container_postgres_queries_total[5m])

# P99 Postgres latency
histogram_quantile(0.99,
  rate(container_postgres_queries_duration_seconds_total[5m]))

# HTTP error ratio (if labels include status codes)
sum by (container) (
  rate(container_http_requests_total[5m])
)

# DNS resolution time (slow DNS = cascading failures)
container_dns_requests_duration_seconds_total
  / container_dns_requests_total
```

---

## JVM Metrics

Seeflow's eBPF probes extract JVM metrics from Java processes via perf events — no JMX, no agent.

| Metric Name | Type | Labels | Description |
|---|---|---|---|
| `container_jvm_info` | Gauge (1) | `jvm`, `java_version` | JVM identification |
| `container_jvm_heap_size_bytes` | Gauge | `jvm` | Total heap capacity |
| `container_jvm_heap_used_bytes` | Gauge | `jvm` | Used heap |
| `container_jvm_gc_time_seconds` | Counter | `jvm`, `gc` | GC time per collector |
| `container_jvm_safepoint_time_seconds` | Counter | `jvm` | Time at safepoints |
| `container_jvm_safepoint_sync_time_seconds` | Counter | `jvm` | Time reaching safepoints |

### Interpretation Guide

- **GC time rate** > 50ms/s indicates significant GC pressure.
- **Safepoint sync time** spike = threads slow to park for GC. Often caused by long uninterruptible operations (e.g., large array copies, heavy native calls).
- **`jvm` label** = `<pid>@<hostname>` — distinguishes JVM instances within the same container.

### Typical Queries

```promql
# GC time rate per collector
rate(container_jvm_gc_time_seconds[5m])

# Heap usage %
100 * container_jvm_heap_used_bytes / container_jvm_heap_size_bytes

# Safepoint sync time (slow sync = GC pauses higher than expected)
rate(container_jvm_safepoint_sync_time_seconds[5m])
```

---

## Python Metrics

> **⚠️ Conditional**: Only present when Seeflow detects Python processes with detectable GIL activity.

| Metric Name | Type | Labels | Description |
|---|---|---|---|
| `container_python_thread_lock_wait_time_seconds` | Counter | — | Time waiting for GIL (Global Interpreter Lock) |

### Interpretation Guide

- GIL wait time measures thread contention. High values = threads are bottlenecked on the GIL. Consider multi-processing or async patterns.

### Typical Query

```promql
rate(container_python_thread_lock_wait_time_seconds[5m])
```

---

## Log Metrics

> **⚠️ Conditional**: Only present when Seeflow's log pattern extraction is enabled and containers produce recognizable log output.

| Metric Name | Type | Labels | Description |
|---|---|---|---|
| `container_log_messages_total` | Counter | `source` (stdout/stderr), `level` (ERROR/WARN/INFO/DEBUG), `pattern_hash`, `sample` | Log messages grouped by auto-detected pattern |

### Interpretation Guide

- Seeflow automatically clusters log messages by pattern — `pattern_hash` identifies the cluster, `sample` shows the representative message.
- Use `source` to separate stdout vs stderr, `level` for severity filtering.
- Spikes in ERROR level with new `pattern_hash` values = new errors being introduced.

### Typical Query

```promql
# Error log rate
sum by (pattern_hash, sample) (
  rate(container_log_messages_total{level="ERROR"}[5m])
)
```

---

## Application & Service

| Metric Name | Type | Labels | Description |
|---|---|---|---|
| `container_application_type` | Gauge (1) | `application_type` (e.g., postgres, mysql, java, python, memcached, nginx) | Detected application type |
| `ip_to_fqdn` | Gauge (1) | `ip`, `fqdn` | DNS resolution mapping (IP → hostname). **Conditional** |

### Interpretation Guide

- `container_application_type` is detected from eBPF protocol observations — it identifies what the container IS (not just what image it runs).
- `ip_to_fqdn` builds a DNS cache from observed DNS responses. Useful for mapping destination IPs back to service names in network queries.

### Typical Queries

```promql
# What's running in each namespace?
container_application_type

# Service discovery — map IPs to hostnames
ip_to_fqdn
```
