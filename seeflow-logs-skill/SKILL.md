---
name: seeflow-logs-skill
description: Query and analyze container logs via Loki using LogQL. Use when the user asks about container logs, error messages, log patterns, application output, debugging information, or any log-related queries. Trigger on queries like "show me logs", "find errors in pods", "what's in the log", "search for X in logs", "container output", "debug messages", "log analysis", or any LogQL query against container logs. Use this skill whenever the user mentions Loki, container logs, log search, log queries, or needs to investigate application behavior from logs.
license: MIT
metadata:
  version: "1.0.0"
  requires: "mcp-loki"
---

# Seeflow Logs Skill

Query and analyze container logs collected by Seeflow's Loki stack — providing centralized log aggregation for all containers in a K8s cluster and Docker hosts.

## What Loki Collects

Loki aggregates logs from all containers, indexed by labels (not full-text). Seeflow configures Loki to collect stdout/stderr from all containers.

```mermaid
graph LR
    subgraph K8S["K8s Cluster"]
        C["Containers<br/>stdout/stderr"] --> Promtail["Seeflow<br/>Agent"]
        Promtail --> L["Loki"]
    end
    L -->|"HTTP API"| MCP["Loki<br/>MCP Server"]
    MCP -->|"6 MCP Tools"| Skill["seeflow<br/>logs-skill"]
```

**Key difference from ELK**: Loki indexes labels only (like Prometheus), not full text. Log content is stored compressed and queried with LogQL filters. This makes it lightweight but requires label-based filtering first.

## Prerequisites

This skill assumes the **Loki MCP Server** is configured and connected. The MCP server provides these tools:

| Tool | Purpose |
|---|---|
| `loki_query` | Instant LogQL query (stream or metric) |
| `loki_query_range` | Time-range log query |
| `loki_labels` | List label names or values |
| `loki_series` | Get log streams matching label selectors |
| `loki_stats` | Get index statistics for a selector |
| `loki_ready` | Check Loki health |
| `loki_config` | Get Loki server configuration |

## Core Workflow

When the user asks about container logs, follow this pattern:

### Step 1: Understand the Question

Map the user's natural language question to query types:

| User asks about... | Query approach |
|---|---|
| Show recent logs | `loki_query` with `{service_name="<target>"}` |
| Find errors | Add `\|~ "(?i)error"` filter |
| Search for specific text | Add `\|= "search term"` or `\|~ "regex"` |
| Log volume/rate | Use `count_over_time()` metric query |
| Logs from specific namespace | `{service_name=~"/k8s/<namespace>/.*"}` |
| Compare logs across services | Multiple label matchers |

### Step 2: Discover Available Services (if needed)

If unsure about available services, use `loki_labels(name="service_name")` to list all log sources.

Common service patterns:
- `/k8s/<namespace>/<pod>` — K8s pods
- `/docker/<container>` — Docker containers

### Step 3: Understand Log Labels

Loki uses labels for indexing. Seeflow uses:

| Label | Meaning | Example |
|---|---|---|
| `service_name` | Container/service identifier | `/k8s/production/api-server-7d8f9` |

> **Parsing K8s identity from `service_name`**: The format is `/k8s/<namespace>/<pod>`. Use regex in LogQL to filter:
> ```logql
> {service_name=~"/k8s/production/.*"}
> ```

### Step 4: Query and Analyze

Execute LogQL queries. Present results with **context**:

1. **What you queried** (the LogQL)
2. **What the patterns mean** (interpretation)
3. **Whether it's normal or problematic** (frequency analysis)
4. **Link to Loki UI** (if available)

```mermaid
flowchart TD
    START(["👤 Question"]) --> S1["🔍 Map to query type"]
    S1 --> S2["📋 loki_labels()"]
    S2 -->|"present"| S3["🔎 loki_query()"]
    S2 -->|"absent"| WHY["Explain limitation"]
    S3 --> S4["📊 Analyze patterns"]
    S4 --> DONE["✅ Findings + context"]

    style START fill:#e0f7fa,stroke:#00bcd4
    style DONE fill:#e8f5e9,stroke:#4caf50
```

## LogQL Reference

Full LogQL patterns: read `references/logql-patterns.md` for the complete guide.

### Quick Query Index

**Basic log retrieval:**
```logql
# All logs from a service
{service_name="/k8s/production/api-server"}

# Logs from a namespace
{service_name=~"/k8s/production/.*"}

# All Docker container logs
{service_name=~"/docker/.*"}
```

**Text filtering:**
```logql
# Exact string match (case-sensitive)
{service_name="/k8s/production/api-server"} |= "error"

# Negative match
{service_name="/k8s/production/api-server"} != "healthcheck"

# Regex match (case-insensitive errors)
{service_name="/k8s/production/api-server"} |~ "(?i)(error|exception|fatal)"

# Multiple filters
{service_name="/k8s/production/api-server"} |= "POST" |= "/api/v1" != "/health"
```

**Log parsing:**
```logql
# JSON logs - extract field
{service_name="/k8s/production/api-server"} | json | status >= 500

# Pattern parsing
{service_name="/k8s/production/api-server"} | pattern `<ip> - - [<ts>] "<method> <path> <_>" <status> <size>` | status >= 500

# Logfmt (key=value)
{service_name="/k8s/production/api-server"} | logfmt | level="error"
```

**Metric queries (log volume):**
```logql
# Log rate per service (last 5m)
count_over_time({service_name=~"/k8s/.*"} [5m])

# Error rate by namespace
sum by (service_name) (
  count_over_time({service_name=~"/k8s/.*"} |~ "(?i)error" [5m])
)

# Top 5 services by log volume
topk(5, count_over_time({service_name=~"/k8s/.*"} [5m]))
```

## Common Analysis Recipes

Quick navigation — which recipe to use:

```mermaid
flowchart LR
    Q["❓ Problem?"] --> ERR["Errors?"]
    Q --> VOL["High volume?"]
    Q --> SEARCH["Find specific?"]
    Q --> PATTERN["Log patterns?"]

    ERR --> R1["① Error search"]
    ERR --> R2["② Error rate"]
    VOL --> R3["③ Log volume"]
    SEARCH --> R4["④ Text search"]
    PATTERN --> R5["⑤ JSON parsing"]

    style Q fill:#263238,stroke:#546e7a,color:#fff
```

### 1. Error Log Search

```logql
# Find all error-level logs in a namespace
{service_name=~"/k8s/production/.*"} |~ "(?i)(error|exception|fatal|panic)"

# With context - errors in last hour
{service_name=~"/k8s/production/.*"} 
  |~ "(?i)(error|exception|fatal)" 
  | json 
  | line_format "{{.timestamp}} {{.level}} {{.message}}"
```

**Interpretation**: Look for patterns — repeated identical errors = systemic issue. New errors after deployment = regression.

### 2. Error Rate Analysis

```logql
# Error count per service (last 15m)
sum by (service_name) (
  count_over_time(
    {service_name=~"/k8s/.*"} |~ "(?i)error" [15m]
  )
) > 0

# Error rate trend (range query)
sum by (service_name) (
  count_over_time(
    {service_name=~"/k8s/.*"} |~ "(?i)error" [5m]
  )
)
```

**Interpretation**: Sudden spike = investigate recent changes. Gradual increase = resource issue or degradation.

### 3. Log Volume Analysis

```logql
# Top 10 services by log volume (last 1h)
topk(10,
  sum by (service_name) (
    count_over_time({service_name=~"/k8s/.*"} [1h])
  )
)

# Log rate per minute for a service
count_over_time({service_name="/k8s/production/api-server"} [1m])
```

**Interpretation**: Abnormally high volume = debug logging enabled, retry storms, or log spam. Low volume = service may be down.

### 4. Specific Text Search

```logql
# Search for request ID across all services
{service_name=~"/k8s/.*"} |= "req-abc-123"

# Search for IP address
{service_name=~"/k8s/.*"} |~ "10\\.96\\.1\\.\\d+"

# Search for specific user action
{service_name=~"/k8s/.*"} |= "user@example.com" |= "login"
```

**Interpretation**: Cross-service tracing via request IDs. IP-based investigation for network issues.

### 5. JSON Log Parsing

```logql
# Extract and filter by JSON field
{service_name="/k8s/production/api-server"} 
  | json 
  | status >= 500 
  | line_format "{{.method}} {{.path}} → {{.status}} ({{.duration}}ms)"

# Aggregate by JSON field
sum by (path) (
  count_over_time(
    {service_name="/k8s/production/api-server"} | json | status >= 500 [5m]
  )
)
```

**Interpretation**: Structured parsing enables field-level analysis. Use for APIs with JSON logging.

### 6. Multi-Line Error Stacks

```logql
# Java stack traces (multi-line)
{service_name=~"/k8s/.*"} |~ "(?s)Exception.*?at .*\\(.*\\.java:\\d+\\)"

# Python tracebacks
{service_name=~"/k8s/.*"} |~ "(?s)Traceback \\(most recent call last\\).*?\\w+Error:"
```

**Interpretation**: Stack traces reveal root cause location. Group by exception type to find systemic issues.

## Conditional Availability

Some query features depend on log format and collection configuration:

| Feature | Condition |
|---|---|
| JSON parsing (`\| json`) | Container must output JSON-formatted logs |
| Pattern parsing (`\| pattern`) | Works on any structured log format |
| Logfmt parsing (`\| logfmt`) | Container must use logfmt format |
| Full-text search | Always available but slower on high volume |

**How to check**: Test with a small time range first. If parsing fails, fall back to line filters.

## Troubleshooting Empty Results

When a query returns empty, common causes:

1. **Service doesn't exist**: Verify with `loki_labels(name="service_name")` first.

2. **Time range too narrow**: Logs may have rotated. Increase time window.

3. **Case sensitivity**: `|= "Error"` won't match `"error"`. Use `|~ "(?i)error"` for case-insensitive.

4. **Label mismatch**: K8s logs use full pod name, not just deployment name. Use regex: `{service_name=~"/k8s/namespace/deployment-.*"}`.

5. **Log level filtering**: Some containers only log errors to stderr. Check both streams.

## Query Design Principles

1. **Filter early, filter narrow.** Always start with label matchers (`{service_name=...}`) before line filters. This reduces the data Loki needs to scan.

2. **Use regex wisely.** `|~ "error"` is slower than `|= "error"`. Use exact match (`|=`) when possible, regex (`|~`) for patterns.

3. **Metric queries for trends.** Use `count_over_time()`, `rate()`, `sum by()` when you need counts or rates, not raw log lines.

4. **Time range matters.** Short ranges (`[5m]`) for recent issues. Longer ranges (`[1h]`, `[1d]`) for trends. Very long ranges may hit limits.

5. **Present findings, not raw dumps.** After running a query:
   - Summarize patterns found
   - Highlight anomalies
   - Suggest next investigation steps
   - Group similar log lines
