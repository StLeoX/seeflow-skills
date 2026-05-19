# LogQL Query Patterns Reference

Complete guide to LogQL query syntax and patterns for Seeflow container logs.

## Table of Contents

- [Log Stream Selectors](#log-stream-selectors)
- [Line Filters](#line-filters)
- [Label Filters](#label-filters)
- [Parsing Expressions](#parsing-expressions)
- [Metric Queries](#metric-queries)
- [Built-in Functions](#built-in-functions)
- [Common Patterns](#common-patterns)

---

## Log Stream Selectors

Stream selectors use labels to choose which log streams to query. Always start with a stream selector.

### Label Matchers

```logql
# Exact match
{service_name="/k8s/production/api-server"}

# Regex match
{service_name=~"/k8s/production/.*"}

# Negative exact match
{service_name!="/k8s/test/debug-pod"}

# Negative regex match
{service_name!~"/k8s/test/.*"}
```

### Multiple Label Matchers

```logql
# AND logic (implicit)
{service_name="/k8s/production/api-server", namespace="production"}

# Note: Seeflow encodes namespace in service_name, so separate namespace label may not exist
```

### Common Selector Patterns

```logql
# All K8s pods
{service_name=~"/k8s/.*"}

# All Docker containers
{service_name=~"/docker/.*"}

# Specific namespace
{service_name=~"/k8s/production/.*"}

# Specific deployment (pods with prefix)
{service_name=~"/k8s/production/api-server-.*"}

# Specific pod
{service_name="/k8s/production/api-server-7d8f9b4c-x2k3j"}
```

---

## Line Filters

Line filters match against the actual log content. They chain after stream selectors.

### Exact String Match

```logql
# Contains "error" (case-sensitive)
{service_name="/k8s/production/api-server"} |= "error"

# Does NOT contain "healthcheck"
{service_name="/k8s/production/api-server"} != "healthcheck"
```

### Regex Match

```logql
# Case-insensitive error matching
{service_name="/k8s/production/api-server"} |~ "(?i)error"

# Match IP addresses
{service_name="/k8s/production/api-server"} |~ "\\d+\\.\\d+\\.\\d+\\.\\d+"

# Match HTTP status codes 5xx
{service_name="/k8s/production/api-server"} |~ "\" [5]\\d{2} "
```

### Chaining Filters

```logql
# Multiple conditions (AND)
{service_name="/k8s/production/api-server"} 
  |= "POST" 
  |= "/api/v1" 
  != "/health"

# Include errors, exclude debug
{service_name="/k8s/production/api-server"} 
  |~ "(?i)error" 
  != "DEBUG"
```

---

## Label Filters

Label filters work on parsed labels (from JSON, pattern, or logfmt parsing).

### Comparison Operators

```logql
# Equal
{service_name="/k8s/production/api-server"} | json | status = 500

# Not equal
{service_name="/k8s/production/api-server"} | json | level != "debug"

# Greater than
{service_name="/k8s/production/api-server"} | json | duration > 1000

# Less than or equal
{service_name="/k8s/production/api-server"} | json | size <= 1024

# Regex match on parsed label
{service_name="/k8s/production/api-server"} | json | method =~ "GET|POST"
```

### Combining with Line Filters

```logql
# Line filter + label filter
{service_name="/k8s/production/api-server"} 
  |= "request" 
  | json 
  | status >= 500 
  | duration > 500
```

---

## Parsing Expressions

Parsing expressions extract structured data from log lines.

### JSON Parser

```logql
# Parse JSON logs
{service_name="/k8s/production/api-server"} | json

# Extract specific fields
{service_name="/k8s/production/api-server"} | json | status, method, path

# Filter after parsing
{service_name="/k8s/production/api-server"} | json | status >= 500

# Format output
{service_name="/k8s/production/api-server"} 
  | json 
  | line_format "{{.timestamp}} [{{.level}}] {{.message}}"
```

### Pattern Parser

```logql
# Common log format
{service_name="/k8s/production/api-server"} 
  | pattern `<ip> - - [<ts>] "<method> <path> <_>" <status> <size>`

# Custom pattern
{service_name="/k8s/production/api-server"} 
  | pattern `<date> <time> [<level>] <message>`

# Named captures for filtering
{service_name="/k8s/production/api-server"} 
  | pattern `<ip> - - [<_>] "<method> <path> <_>" <status> <_>` 
  | status >= 500
```

### Logfmt Parser

```logql
# Parse logfmt (key=value) logs
{service_name="/k8s/production/api-server"} | logfmt

# Filter after parsing
{service_name="/k8s/production/api-server"} | logfmt | level="error"

# Extract fields
{service_name="/k8s/production/api-server"} | logfmt | user, action
```

### Regexp Parser

```logql
# Custom regex extraction
{service_name="/k8s/production/api-server"} 
  | regexp `(?P<ip>\d+\.\d+\.\d+\.\d+) - (?P<user>\S+) \[(?P<ts>[^\]]+)\] "(?P<method>\w+) (?P<path>\S+)"`

# Filter on extracted labels
{service_name="/k8s/production/api-server"} 
  | regexp `"(?P<method>\w+) (?P<path>\S+)" (?P<status>\d+)` 
  | status =~ "5.."
```

### Unpack Parser

```logql
# Unpack nested JSON (for JSON within JSON)
{service_name="/k8s/production/api-server"} | json | unpack
```

---

## Metric Queries

Convert logs into metrics for aggregation and trend analysis.

### Count Over Time

```logql
# Total log lines per stream (last 5m)
count_over_time({service_name="/k8s/production/api-server"} [5m])

# Count with filter
count_over_time(
  {service_name="/k8s/production/api-server"} |~ "(?i)error" [5m]
)

# Count by parsed label
sum by (level) (
  count_over_time(
    {service_name="/k8s/production/api-server"} | json [5m]
  )
)
```

### Rate

```logql
# Log lines per second (last 5m)
rate({service_name="/k8s/production/api-server"} [5m])

# Error rate
rate(
  {service_name="/k8s/production/api-server"} |~ "(?i)error" [5m]
)
```

### Bytes Over Time

```logql
# Bytes per stream (last 5m)
bytes_over_time({service_name="/k8s/production/api-server"} [5m])

# Bytes rate
bytes_rate({service_name="/k8s/production/api-server"} [5m])
```

### Aggregation Operators

```logql
# Sum across streams
sum(count_over_time({service_name=~"/k8s/production/.*"} [5m]))

# Sum by label
sum by (service_name) (
  count_over_time({service_name=~"/k8s/production/.*"} [5m])
)

# Top 5 by volume
topk(5,
  sum by (service_name) (
    count_over_time({service_name=~"/k8s/.*"} [5m])
  )
)

# Min/Max/Avg
min(count_over_time({service_name=~"/k8s/.*"} [5m]))
max(count_over_time({service_name=~"/k8s/.*"} [5m]))
avg(count_over_time({service_name=~"/k8s/.*"} [5m]))
```

---

## Built-in Functions

### Rate Functions

```logql
# Per-second rate
rate({service_name="/k8s/production/api-server"} [5m])

# Bits per second
bits_rate({service_name="/k8s/production/api-server"} [5m])

# Bytes per second
bytes_rate({service_name="/k8s/production/api-server"} [5m])
```

### Math Functions

```logql
# Absolute value
abs(count_over_time({service_name=~"/k8s/.*"} |~ "error" [5m]))

# Round
round(count_over_time({service_name=~"/k8s/.*"} [5m]), 0.1)

# Natural logarithm
ln(count_over_time({service_name=~"/k8s/.*"} [5m]))

# Base-10 logarithm
log10(count_over_time({service_name=~"/k8s/.*"} [5m]))

# Square root
sqrt(count_over_time({service_name=~"/k8s/.*"} [5m]))
```

### Histogram Functions

```logql
# Create histogram bucket
histogram_quantile(0.95,
  sum by (le) (
    rate(
      {service_name="/k8s/production/api-server"} 
      | json 
      | __error__="" 
      | unwrap duration [5m]
    )
  )
)
```

---

## Common Patterns

### Error Investigation

```logql
# 1. Find all errors in namespace
{service_name=~"/k8s/production/.*"} 
  |~ "(?i)(error|exception|fatal|panic)"

# 2. Count errors by service
sum by (service_name) (
  count_over_time(
    {service_name=~"/k8s/production/.*"} 
    |~ "(?i)error" [15m]
  )
) > 0

# 3. Error trend over time (range query)
sum by (service_name) (
  count_over_time(
    {service_name=~"/k8s/production/.*"} 
    |~ "(?i)error" [5m]
  )
)
```

### Request Tracing

```logql
# Find request by ID
{service_name=~"/k8s/.*"} |= "req-abc-123-def"

# Find request across services
{service_name=~"/k8s/production/.*"} 
  | json 
  | request_id = "req-abc-123-def"

# Trace user session
{service_name=~"/k8s/production/.*"} 
  | json 
  | session_id = "sess-xyz-789"
```

### Performance Analysis

```logql
# Slow requests (>1s)
{service_name="/k8s/production/api-server"} 
  | json 
  | duration > 1000 
  | line_format "{{.method}} {{.path}} → {{.duration}}ms"

# P95 latency by endpoint
quantile_over_time(0.95,
  {service_name="/k8s/production/api-server"} 
  | json 
  | unwrap duration [5m]
)

# Request rate by method
sum by (method) (
  count_over_time(
    {service_name="/k8s/production/api-server"} 
    | json 
    | method =~ "GET|POST|PUT|DELETE" [5m]
  )
)
```

### Log Volume Monitoring

```logql
# Top 10 chatty services
topk(10,
  sum by (service_name) (
    count_over_time({service_name=~"/k8s/.*"} [1h])
  )
)

# Sudden volume spike detection
sum by (service_name) (
  count_over_time({service_name=~"/k8s/.*"} [5m])
) > 10000

# Log rate per namespace
sum by (namespace) (
  count_over_time({service_name=~"/k8s/(?P<namespace>[^/]+)/.*"} [5m])
)
```

### Security Investigation

```logql
# Failed authentication attempts
{service_name=~"/k8s/.*"} 
  |~ "(?i)(auth|login|unauthorized|forbidden)" 
  |~ "(?i)(fail|error|denied)"

# Suspicious IPs
{service_name=~"/k8s/.*"} 
  |~ "\\d+\\.\\d+\\.\\d+\\.\\d+" 
  |~ "(?i)(brute|scan|attack)"

# Access to sensitive paths
{service_name=~"/k8s/.*"} 
  | json 
  | path =~ "/admin|/internal|/debug"
```

### Container Debugging

```logql
# Container startup logs
{service_name="/k8s/production/api-server-7d8f9b4c-x2k3j"} 
  |~ "(?i)(start|init|ready|listen)"

# OOM or resource issues
{service_name=~"/k8s/.*"} 
  |~ "(?i)(oom|out of memory|killed|resource limit)"

# Connection issues
{service_name=~"/k8s/.*"} 
  |~ "(?i)(connection refused|timeout|ECONNREFUSED|ETIMEDOUT)"
```

### JSON Log Analysis

```logql
# Extract and analyze HTTP status codes
sum by (status) (
  count_over_time(
    {service_name="/k8s/production/api-server"} 
    | json [5m]
  )
)

# Group errors by endpoint
sum by (path) (
  count_over_time(
    {service_name="/k8s/production/api-server"} 
    | json 
    | status >= 500 [5m]
  )
)

# Average response time
avg(
  rate(
    {service_name="/k8s/production/api-server"} 
    | json 
    | unwrap duration [5m]
  )
)
```

### Multi-Line Stack Traces

```logql
# Java exceptions
{service_name=~"/k8s/.*"} 
  |~ "(?s)Exception.*?at .*\\(.*\\.java:\\d+\\)"

# Python tracebacks
{service_name=~"/k8s/.*"} 
  |~ "(?s)Traceback \\(most recent call last\\).*?\\w+Error:.*"

# Go panics
{service_name=~"/k8s/.*"} 
  |~ "(?s)panic:.*goroutine.*"
```

---

## Performance Tips

1. **Always use stream selectors first** — `{service_name=...}` before any line filters.

2. **Prefer `|=` over `|~`** — exact match is faster than regex.

3. **Limit time ranges** — shorter ranges are faster and cheaper.

4. **Use `line_format` to reduce output** — show only relevant fields.

5. **Aggregate with metrics** — use `count_over_time()` instead of fetching all lines when you only need counts.

6. **Index-aware queries** — Loki indexes labels, not content. Label filters are fast; line filters scan content.

7. **Avoid `|~ ".*"`** — this matches everything and provides no filtering benefit.
