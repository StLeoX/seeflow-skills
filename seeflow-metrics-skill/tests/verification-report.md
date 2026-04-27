# Live Verification Report — seeflow-metrics-skill v1.0.0

**Date**: 2026-04-27
**Prometheus**: `http://seeflow-prometheus:9090` (healthy)
**Seeflow Agent**: job=`seeflow-agent`, 4 nodes, 239 containers

---

## Test Cases Executed

### TC01: Health Check & Target Discovery
**Query**: `health_check` + `get_targets`
**Result**: ✅ PASS — Prometheus connectivity healthy, Seeflow Agent running on 4 nodes (tcse-v100-01/02/03, tcse-flexusx-01)

### TC02: Metric Catalog Completeness (Resource Metrics)
**Query**: `list_metrics(filter_pattern="container_")` 
**Result**: ✅ 57 container metrics found — all resource metrics (CPU/memory/disk) present. Key finding: disk metric naming differs from initial catalog.

### TC03: CPU Top Consumers
**Query**: `topk(5, rate(container_resources_cpu_usage_seconds_total[5m]))`
**Result**: ✅ PASS — produces meaningful results. Top: dataset-controller (3.7 cores/s), ts-execute-service (0.99), ts-preserve-service (0.99)

### TC04: CPU Throttling Detection
**Query**: `rate(container_resources_cpu_throttled_seconds_total[5m]) > 0`
**Result**: ✅ PASS — Detects 29 containers with active throttling. Top: coroot-node-agent (0.22), seeflow-agent (0.12)

### TC05: Memory Top Consumers
**Query**: `topk(5, container_resources_memory_rss_bytes)`
**Result**: ✅ PASS — gitlab (7.7GB), dataset-controller (3.2GB), nacos instances (~1.7GB each)

### TC06: Memory OOM Risk
**Query**: `100 * container_resources_memory_rss_bytes / container_resources_memory_limit_bytes > 50`
**Result**: ✅ PASS — 8 containers >50% utilization. opensearch at 76% (highest risk), kafka at 56%

### TC07: OOM Kill Detection  
**Query**: `rate(container_oom_kills_total[5m])`
**Result**: ✅ PASS — opensearch-0 actively OOM-killed (rate=0.0035/s ≈ 1 per ~5 min). ⚠️ CRITICAL LIVE ISSUE.

### TC08: TCP Retransmit Detection
**Query**: `rate(container_net_tcp_retransmits_total[5m]) > 0`
**Result**: ✅ PASS — 16 flows with retransmits. Top: coroot→coroot (0.042), kube-apiserver→etcd (0.017)

### TC09: JVM GC Pressure
**Query**: `rate(container_jvm_gc_time_seconds[5m]) > 0`
**Result**: ✅ PASS — but REVEALED CRITICAL ISSUE. 5 Java services (ts-preserve-other-service, ts-execute-service, ts-preserve-service, ts-seat-service, ts-travel-plan-service) showing MSC (full GC) rate ~0.99/s — nearly 100% of CPU time spent in stop-the-world GC. ⚠️ CRITICAL LIVE ISSUE.

### TC10: Application Type Discovery
**Query**: `container_application_type`
**Result**: ✅ PASS — correct application types detected: java (dominant), mysql, nginx, postgres, redis, python, nodejs, kafka, envoy, etcd, mongodb, elasticsearch, clickhouse, rabbitmq, prometheus, php, kube-apiserver, kube-controller-manager, kube-scheduler

### TC11: Container Restart Rate
**Query**: `rate(container_restarts_total[1h]) > 0`
**Result**: ✅ PASS — opensearch-0 and yyl-test MySQL instances actively restarting

### TC12: Disk I/O Delay (zero-rate counter)
**Query**: `rate(container_resources_disk_delay_seconds_total[5m]) > 0`
**Result**: ⚠️ FALSE NEGATIVE — counter has value 0 for all containers (no I/O delay on this cluster). Query `> 0` returns empty. Skill recipe needs a note about checking raw counter value when rate() returns empty.

### TC13: L7 Protocol Metrics (HTTP)
**Query**: `container_http_requests_total`
**Result**: ❌ NOT PRESENT — L7 protocol metrics (HTTP, Postgres, Redis, MySQL, Kafka, MongoDB, Memcached, Cassandra, RabbitMQ, NATS, Dubbo, DNS) are absent from live data. Even though application_type correctly detects these protocols' containers, the eBPF L7 probes are not exporting metrics.

### TC14: Network Latency
**Query**: `container_net_latency_seconds`
**Result**: ❌ NOT PRESENT — metric does not exist in live data.

---

## Catalog Discrepancies Found

| Issue | Initial Catalog | Live Data |
|---|---|---|
| `container_info` labels | `image`, `systemd_triggered_by` | `image` only (no `systemd_triggered_by`) |
| Missing K8s labels | `namespace`, `pod`, `node` present | Not present as labels; `container_id` encodes namespace/pod/container |
| Disk write count metric name | `container_resources_disk_writes_total` | Present (correct) |
| Disk write bytes metric name | `container_resources_disk_written_bytes_total` | Present (correct) |
| `container_net_latency_seconds` | Listed | NOT PRESENT in live data |
| L7 protocol metrics | All 12 protocols listed | NONE present in live data |
| Node net drops/errors | Listed | NOT PRESENT; different node net metrics exist |
| `ip_to_fqdn` | Listed | NOT PRESENT in live data |
| `container_log_messages_total` | Listed | NOT PRESENT in live data |
| `container_python_thread_lock_wait_time_seconds` | Listed | NOT PRESENT in live data |

---

## Recipe Effectiveness

| Recipe | Works Solo | Notes |
|---|---|---|
| 1. CPU Usage % | ✅ | Needs `on(container_id)` join, not `on(container)` |
| 2. CPU Throttling | ✅ | |
| 3. Memory OOM Risk | ✅ | |
| 4. L7 Latency | ❌ | No L7 metrics in live data |
| 5. Network Troubleshoot | ✅ | Retransmit detection works; latency not available |
| 6. JVM GC Pressure | ✅ | Very effective on live cluster |
| 7. Disk I/O Bottleneck | ⚠️ | Counter is 0; needs fallback to raw value on empty rate |
| 8. Top Consumers | ✅ | Memory works; CPU `topk` works |
| 9. Application Discovery | ✅ | |
| 10. Log Patterns | ❌ | No log metrics in live data |

---

## Live Issues Discovered

1. **[CRITICAL] JVM Full GC Storm** — 5 services stuck in MSC (Mark-Sweep-Compact) full GC consuming ~99% of CPU time
2. **[CRITICAL] OOM Kill** — opensearch-0 being actively OOM-killed due to 76% memory utilization
3. **[WARNING] CPU Throttling** — coroot-node-agent and seeflow-agent being actively throttled
4. **[WARNING] Container Restarts** — opensearch-0 and yyl-test MySQL instances restarting
