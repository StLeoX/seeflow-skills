---
name: seeflow-o11y-skill
description: Comprehensive observability skill combining Prometheus metrics and Loki logs for container diagnosis. Use when the user asks about service health, performance issues, anomalies, or needs cross-validation between metrics and logs. Trigger on queries like "why is XX slow", "XX service has problems", "what's wrong with XX namespace", "diagnose XX namespace", "check XX health", or any question requiring both metrics and logs analysis. Use this skill instead of separate metrics/logs skills when the question implies comprehensive investigation.
license: MIT
compatibility: opencode
metadata:
  version: "1.0.0"
  requires: "prometheus-mcp-server, mcp-loki"
---

# Seeflow O11y Skill

Comprehensive observability skill that integrates Prometheus metrics and Loki logs for container diagnosis — providing cross-validated insights through time-aligned analysis.

## Architecture

```mermaid
graph LR
    subgraph K8S["K8s Cluster"]
        C["Containers"] --> SA["Seeflow Agent<br/>(eBPF)"]
    end
    SA -->|"metrics"| P["Prometheus"]
    SA -->|"logs"| L["Loki"]
    P -->|"MCP"| MCP1["Prometheus<br/>MCP Server"]
    L -->|"MCP"| MCP2["Loki<br/>MCP Server"]
    MCP1 --> Skill["seeflow<br/>o11y-skill"]
    MCP2 --> Skill
    
    style Skill fill:#fff3e0,stroke:#ff9800
```

**Core Value**: Cross-validate metrics anomalies with log errors using time-aligned analysis — reducing false positives and providing evidence-based conclusions.

## Prerequisites

This skill requires **both** MCP servers configured:

| MCP Server | Tools |
|---|---|
| Prometheus MCP Server | `execute_query`, `execute_range_query`, `list_metrics`, `get_metric_metadata`, `get_targets` |
| Loki MCP Server | `loki_query`, `loki_labels`, `loki_series`, `loki_stats`, `loki_ready` |

## When to Use This Skill

| Use seeflow-o11y | Use separate skill |
|---|---|
| "为什么 XX 慢/异常" | 只需查指标 → `seeflow-metrics-skill` |
| "XX 服务有问题" | 只需查日志 → `seeflow-logs-skill` |
| "最近 XX 有什么异常" | |
| "XX namespace 状态如何" | |

## Core Workflow

```mermaid
flowchart TD
    START(["👤 User Question"]) --> STEP1["① Discover Anomaly<br/>Metrics"]
    STEP1 --> STEP2["② Locate Service<br/>& Extract Time"]
    STEP2 --> STEP3["③ Cross-Validate<br/>Metrics ↔ Logs"]
    STEP3 --> STEP4["④ Output<br/>Conclusion"]
    
    style START fill:#e0f7fa,stroke:#00bcd4
    style STEP3 fill:#fff3e0,stroke:#ff9800
    style STEP4 fill:#e8f5e9,stroke:#4caf50
```

### Step 1: Discover Anomaly Metrics

Query Prometheus to identify abnormal signals:

```promql
# CPU Top Consumers
topk(5, rate(container_resources_cpu_usage_seconds_total{container_id=~"/k8s/<namespace>/.*"}[5m]))

# Memory Top Consumers  
topk(5, container_resources_memory_rss_bytes{container_id=~"/k8s/<namespace>/.*"})

# OOM Risk
100 * container_resources_memory_rss_bytes{container_id=~"/k8s/<namespace>/.*"} 
  / container_resources_memory_limit_bytes > 80

# JVM GC Pressure (Java services)
rate(container_jvm_gc_time_seconds{container_id=~"/k8s/<namespace>/.*"}[5m])
```

**Key signals**:
- CPU > 80% sustained
- Memory > 85% of limit
- `rate(oom_kills) > 0`
- `rate(gc_time) > 100ms/s`
- `rate(retransmits) > 0`

### Step 2: Locate Service & Extract Time

**Service name mapping**:
```
Metrics container_id: /k8s/<namespace>/<pod>/<container>
    ↓ Convert
Loki service_name: /k8s/<namespace>/<pod>
```

**Extract anomaly time point T** from `execute_range_query` results — this is critical for Step 3.

### Step 3: Cross-Validate (Metrics ↔ Logs)

**This is the core of o11y skill.** Time-aligned cross-validation between metrics and logs.

#### Validation Flow

```mermaid
flowchart LR
    M["📊 Metrics<br/>Anomaly at T"] -->|"±2min"| L["📝 Logs<br/>Query Window"]
    L --> V{"Time<br/>Match?"}
    V -->|"Yes"| C["✅ Confirmed"]
    V -->|"No"| I["🔍 Investigate"]
    
    style M fill:#e3f2fd,stroke:#2196f3
    style L fill:#fff3e0,stroke:#ff9800
    style C fill:#e8f5e9,stroke:#4caf50
```

#### Query Pattern A: Metrics → Logs

```
1. Metrics: execute_range_query finds anomaly at time T
2. Logs: loki_query(start=T-2m, end=T+5m) 
3. Verify: Log timestamps align with T
```

**Example**:
```promql
# Step 1: Find CPU spike time
execute_range_query(
  query="rate(container_resources_cpu_usage_seconds_total{container_id=~'/k8s/<ns>/<svc>.*'}[5m])",
  start="<start>", end="<end>", step="1m"
)
# Result shows spike at 10:23
```

```logql
# Step 2: Query logs around spike time
loki_query(
  query='{service_name="/k8s/<ns>/<svc>"} |~ "(?i)(error|exception)"',
  start="10:21:00Z", end="10:28:00Z"
)
```

#### Query Pattern B: Logs → Metrics

```
1. Logs: Find error concentration period [T1, T2]
2. Metrics: execute_range_query(start=T1, end=T2)
3. Verify: Metrics show anomaly in [T1, T2]
```

#### Validation Rules

| Metrics | Logs | Verdict |
|---|---|---|
| Anomaly ↑ | Error ↑ (time aligned) | ✅ **Confirmed** |
| Anomaly ↑ | Normal | ⚠️ **Investigate** |
| Normal | Error ↑ | ⚠️ **Investigate** |
| Anomaly ↑ | Error ↑ (time misaligned) | 🔍 **Separate issues** |

### Step 4: Output Conclusion

```markdown
## Observability Conclusion

### Timeline Comparison
| Time | Metrics | Logs | Correlation |
|---|---|---|---|
| 10:23 | CPU 30% → 95% | `ConnectionTimeout` starts | ✅ Strong |
| 10:30 | CPU back 40% | Errors stop | ✅ Resolved |

### Findings
- **Anomaly Period**: 10:23 - 10:30 (7 min)
- **Metrics Evidence**: CPU spiked 3x
- **Logs Evidence**: Timeout → NullPointerException
- **Correlation**: Strong (time-aligned)

### Recommendations
1. Check recent deployments
2. Analyze JVM heap dump
3. View Trace in UI (external)
```

## Common Scenarios

### Scenario A: "XX Service Slow"

```
1. Metrics: L7 latency + CPU/Memory + JVM GC
2. Extract: Slow period timestamp
3. Logs: timeout/slow query errors in that period
4. Output: Latency source (network/app/DB)
```

### Scenario B: "XX Namespace Anomaly"

```
1. Metrics: Global scan (topk CPU/Memory/OOM)
2. Identify: Anomaly service list with timestamps
3. Logs: Error logs for each service (time-aligned)
4. Output: Anomaly summary with evidence
```

### Scenario C: "XX Service OOM"

```
1. Metrics: OOM kill rate + Memory trend + JVM heap
2. Extract: OOM event timestamp
3. Logs: OutOfMemoryError/heap space at that time
4. Output: OOM cause + recommendations
```

## Time Alignment Rules

| Scenario | Metrics Window | Logs Window | Alignment |
|---|---|---|---|
| Instant anomaly | `rate([5m])` | Last 5-10 min | Current time |
| Trend anomaly | `range_query` step 1m | Anomaly ± 2 min | Anomaly time |
| Periodic issue | `rate([15m])` | Full period | Period boundaries |

**Time format**: RFC3339 (e.g., `2026-05-19T10:00:00Z`)

## Quick Reference

```
Problem: "XX service anomaly"
  ↓
① Metrics (Prometheus)
   - CPU/Memory/JVM/Network
   - execute_range_query → find anomaly time T
  ↓
② Time Window
   - Logs window = [T-2m, T+5m]
  ↓
③ Logs (Loki)
   - loki_query(start=T-2m, end=T+5m)
   - Error search + stack traces
  ↓
④ Cross-Validate
   - Metrics time ↔ Logs time
   - Match=Confirmed / Mismatch=Investigate
  ↓
⑤ Conclusion
   - Timeline comparison
   - Correlation strength
   - Next steps (incl. Trace UI)
```

## Detailed SOP

For complete reference including query templates, validation patterns, and scenario-specific workflows, see `SOP.md`.
