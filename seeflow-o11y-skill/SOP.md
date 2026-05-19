# Seeflow O11y — 标准观测流程详细参考

**版本**: 1.0.0
**用途**: SKILL.md 的详细参考文档，包含查询模板、验证模式、场景 SOP

---

## 目录

1. [设计原则](#设计原则)
2. [交叉验证详解](#交叉验证详解)
3. [查询模板库](#查询模板库)
4. [场景 SOP](#场景-sop)
5. [工具清单](#工具清单)
6. [注意事项](#注意事项)

---

## 设计原则

1. **少即是多**：专注数据查询和基础分析（Observability），不深入 RCA 或 Ops
2. **数据关联**：Metrics 与 Logs 通过 **服务名称 + 时间区间** 关联
3. **模型自主**：异常判断交给模型自主决策，不预设硬编码阈值
4. **外部边界**：Trace 属于外部 UI 层，本 Skill 不涉及

---

## 交叉验证详解

### 服务名转换规则

```
Metrics container_id: /k8s/<namespace>/<pod>/<container>
    ↓ 转换
Loki service_name: /k8s/<namespace>/<pod>
```

### 时间窗口对齐策略

| 场景 | Metrics 窗口 | Logs 窗口 | 对齐方式 |
|---|---|---|---|
| 即时异常 | `rate([5m])` | 最近 5-10 分钟 | 以当前时间为基准 |
| 趋势异常 | `range_query` 步长 1m | 异常时段 ± 2 分钟 | 以异常发生时间为基准 |
| 周期性问题 | `rate([15m])` | 覆盖完整周期 | 以周期起止时间为基准 |

### 时间提取方法

```promql
# 方法 1: 从 range_query 结果提取异常时间点
# 先执行 range_query，从返回的时间序列中找到异常拐点时间

# 方法 2: 使用 instant_query 配合时间参数
# execute_query(query="...", time="<异常发生时间>")
```

### 交叉验证流程

```mermaid
flowchart TD
    M1["📊 Metrics: 发现异常指标"] --> M2["⏰ 提取异常时间点"]
    M2 --> M3["🔄 转换服务名"]
    M3 --> L1["📝 Logs: 设定时间窗口"]
    L1 --> L2["🔎 查询异常日志"]
    L2 --> V{"交叉验证"}
    V -->|"时间吻合"| CONFIRM["✅ 异常确认"]
    V -->|"时间不吻合"| INVESTIGATE["🔍 需进一步调查"]
```

### 三种验证模式

**模式 A: Metrics → Logs**
- 从指标异常出发，查日志验证
- 以 Metrics 异常时间 T 为中心，查询 [T-2m, T+5m]

**模式 B: Logs → Metrics**
- 从日志错误出发，查指标验证
- 以 Logs 错误时段 [T1, T2] 为窗口查询 Metrics

**模式 C: 双向同时**
- 同时查询 Metrics 和 Logs，对比时间线

### 交叉验证判定规则

| Metrics 表现 | Logs 表现 | 判定 | 含义 |
|---|---|---|---|
| 异常 ↑ | 错误 ↑ (时间吻合) | ✅ **确认异常** | 指标和日志互相印证 |
| 异常 ↑ | 正常 | ⚠️ **需调查** | 可能是指标采集问题或非错误性异常 |
| 正常 | 错误 ↑ | ⚠️ **需调查** | 可能是轻微错误未影响指标 |
| 异常 ↑ | 错误 ↑ (时间不吻合) | 🔍 **分别调查** | 可能是两个独立问题 |

---

## 查询模板库

### 模板 1: 延迟异常交叉验证

```promql
# Metrics: L7 延迟趋势
execute_range_query(
  query="rate(container_http_requests_duration_seconds_total{container_id=~'/k8s/<ns>/<svc>.*'}[5m]) / rate(container_http_requests_total{container_id=~'/k8s/<ns>/<svc>.*'}[5m])",
  start="<start>",
  end="<end>",
  step="1m"
)
```

```logql
# Logs: 超时日志 (时间窗口对齐)
loki_query(
  query='{service_name="/k8s/<ns>/<svc>"} |~ "(?i)(timeout|slow|latency)"',
  start="<异常时间-2m>",
  end="<异常时间+5m>"
)
```

### 模板 2: OOM 交叉验证

```promql
# Metrics: OOM Kill 事件
execute_range_query(
  query="rate(container_oom_kills_total{container_id=~'/k8s/<ns>/<svc>.*'}[1m])",
  start="<start>",
  end="<end>",
  step="30s"
)

# Metrics: 内存使用趋势
execute_range_query(
  query="100 * container_resources_memory_rss_bytes{container_id=~'/k8s/<ns>/<svc>.*'} / container_resources_memory_limit_bytes",
  start="<start>",
  end="<end>",
  step="30s"
)
```

```logql
# Logs: OOM 相关错误 (时间窗口对齐)
loki_query(
  query='{service_name="/k8s/<ns>/<svc>"} |~ "(?i)(OutOfMemoryError|heap space|GC overhead|killed)"',
  start="<OOM时间-2m>",
  end="<OOM时间+2m>"
)
```

### 模板 3: 错误率交叉验证

```promql
# Metrics: HTTP 5xx 率
execute_range_query(
  query="rate(container_http_requests_total{container_id=~'/k8s/<ns>/<svc>.*', status=~'5..'}[5m]) / rate(container_http_requests_total{container_id=~'/k8s/<ns>/<svc>.*'}[5m])",
  start="<start>",
  end="<end>",
  step="1m"
)
```

```logql
# Logs: 5xx 错误详情 (时间窗口对齐)
loki_query(
  query='{service_name="/k8s/<ns>/<svc>"} |~ "status.*5\\d{2}"',
  start="<错误率上升时间-2m>",
  end="<错误率上升时间+5m>"
)
```

### 模板 4: JVM GC 压力交叉验证

```promql
# Metrics: GC 时间趋势
execute_range_query(
  query="rate(container_jvm_gc_time_seconds{container_id=~'/k8s/<ns>/<svc>.*'}[5m])",
  start="<start>",
  end="<end>",
  step="1m"
)

# Metrics: Heap 使用率
execute_range_query(
  query="100 * container_jvm_heap_used_bytes{container_id=~'/k8s/<ns>/<svc>.*'} / container_jvm_heap_size_bytes",
  start="<start>",
  end="<end>",
  step="1m"
)
```

```logql
# Logs: Full GC 日志
loki_query(
  query='{service_name="/k8s/<ns>/<svc>"} |~ "(?i)(Full GC|GC overhead|Concurrent Mark Sweep)"',
  start="<GC压力时间-2m>",
  end="<GC压力时间+5m>"
)
```

### 模板 5: 网络问题交叉验证

```promql
# Metrics: TCP 重传
execute_range_query(
  query="rate(container_net_tcp_retransmits_total{container_id=~'/k8s/<ns>/<svc>.*'}[5m])",
  start="<start>",
  end="<end>",
  step="1m"
)

# Metrics: 连接失败
execute_range_query(
  query="rate(container_net_tcp_failed_connects_total{container_id=~'/k8s/<ns>/<svc>.*'}[5m])",
  start="<start>",
  end="<end>",
  step="1m"
)
```

```logql
# Logs: 连接异常
loki_query(
  query='{service_name="/k8s/<ns>/<svc>"} |~ "(?i)(connection reset|connection refused|connection timeout)"',
  start="<网络异常时间-2m>",
  end="<网络异常时间+5m>"
)
```

---

## 场景 SOP

### 场景 A: "XX 服务响应慢"

```
Step 1: 查 L7 延迟指标
  → rate(container_http_requests_duration_seconds_total{...}[5m])
  → 对比不同 destination 的延迟

Step 2: 查 CPU/Memory 指标
  → 确认是否资源瓶颈

Step 3: 查 JVM GC（如果是 Java）
  → rate(container_jvm_gc_time_seconds[5m])

Step 4: 提取延迟飙升时间点 T

Step 5: 查日志中的超时/慢查询 (时间窗口对齐)
  → loki_query(start=T-2m, end=T+5m)
  → {service_name="..."} |~ "(?i)(timeout|slow)"

Step 6: 交叉验证输出
  → 延迟来源（网络/应用/数据库）
  → 时间线对比表
  → 是否需要查看 Trace（外部）
```

### 场景 B: "XX namespace 有异常"

```
Step 1: 全局指标扫描
  → topk(5, rate(container_resources_cpu_usage_seconds_total{container_id=~"/k8s/<ns>/.*"}[5m]))
  → topk(5, container_resources_memory_rss_bytes{container_id=~"/k8s/<ns>/.*"})
  → rate(container_oom_kills_total{container_id=~"/k8s/<ns>/.*"}[5m])

Step 2: 识别异常服务列表 + 各自异常时间点

Step 3: 逐个服务查日志 (时间窗口对齐)
  → loki_query(start=异常时间-2m, end=异常时间+5m)
  → {service_name=~"/k8s/<ns>/<pod>"} |~ "(?i)error"

Step 4: 交叉验证汇总
  → 每个服务的 Metrics ↔ Logs 关联判定
  → 异常服务 + 异常类型 + 错误日志摘要
```

### 场景 C: "XX 服务 OOM 了"

```
Step 1: 确认 OOM 事件 + 提取时间
  → execute_range_query(rate(container_oom_kills_total[1m]))
  → 找到 OOM 发生时间点 T

Step 2: 查内存使用趋势 (以 T 为中心)
  → execute_range_query(start=T-10m, end=T+5m)

Step 3: 查 JVM Heap（Java 服务）
  → container_jvm_heap_used_bytes / container_jvm_heap_size_bytes

Step 4: 查 OOM 相关日志 (时间窗口对齐)
  → loki_query(start=T-2m, end=T+2m)
  → {service_name="..."} |~ "(?i)(OutOfMemoryError|heap space|GC overhead)"

Step 5: 交叉验证输出
  → OOM 时间线对比
  → OOM 原因（heap 不足 / 内存泄漏 / limit 过低）
  → 建议操作（调 limit / 查内存泄漏）
```

### 场景 D: "XX 服务错误率上升"

```
Step 1: 查 HTTP 5xx 率趋势
  → execute_range_query(rate(container_http_requests_total{status=~'5..'}[5m]))

Step 2: 提取错误率上升时间点 T

Step 3: 查错误日志详情 (时间窗口对齐)
  → loki_query(start=T-2m, end=T+5m)
  → {service_name="..."} |~ "status.*5\\d{2}"

Step 4: 查关联指标
  → CPU/Memory 是否异常
  → JVM GC 是否压力大
  → 网络是否重传

Step 5: 交叉验证输出
  → 错误类型分布
  → 时间线关联判定
  → 可能原因推断
```

---

## 工具清单

### Prometheus MCP Tools

| 工具 | 用途 | 使用阶段 |
|---|---|---|
| `execute_query` | 即时 PromQL 查询 | Step 1, 2 |
| `execute_range_query` | 时间范围查询（趋势） | Step 1, 2 |
| `list_metrics` | 发现可用指标 | 初始化 |
| `get_metric_metadata` | 获取指标元数据 | 初始化 |
| `get_targets` | 查看采集目标健康 | 初始化 |

### Loki MCP Tools

| 工具 | 用途 | 使用阶段 |
|---|---|---|
| `loki_query` | 即时 LogQL 查询 | Step 3 |
| `loki_labels` | 发现可用服务 | 初始化 |
| `loki_series` | 获取日志流 | Step 3 |
| `loki_stats` | 获取统计信息 | Step 3 |

---

## 注意事项

### 服务名转换
- Metrics 用 `container_id`（含 container 后缀）
- Logs 用 `service_name`（不含 container 后缀）
- 关联时需做路径映射

### 时间窗口对齐（关键）
- Metrics 异常时间点 ± 2 分钟 = Logs 查询窗口
- 使用 `execute_range_query` 提取异常发生时间
- Logs 查询务必携带 `start` 和 `end` 参数
- 时间格式统一使用 RFC3339 (如 `2026-05-19T10:00:00Z`)

### 交叉验证原则
- 必须双向验证：Metrics → Logs 和 Logs → Metrics
- 时间吻合度是关联强度的核心指标
- 时间不吻合时，需分别调查（可能是独立问题）

### 异常判断
- 交给模型自主决策，不硬编码阈值
- 参考阈值：CPU >80%, Memory >85%, GC >100ms/s
- 结合上下文（服务特性、历史基线）

### 边界意识
- 不做根因分析（RCA）
- 不做运维操作（Ops）
- Trace 查看属于外部 UI，仅提供建议

---

## 时间参数规范

### Prometheus 时间格式
- RFC3339: `2026-05-19T10:00:00Z`
- 相对时间: `now-1h`（部分 MCP 支持）

### Loki 时间格式
- RFC3339: `2026-05-19T10:00:00Z`
- 纳秒时间戳: `1716112800000000000`

### 推荐时间参数设置

| 查询类型 | start | end | step |
|---|---|---|---|
| 最近 15 分钟问题 | `now-15m` | `now` | `30s` |
| 最近 1 小时趋势 | `now-1h` | `now` | `1m` |
| 特定事件回溯 | `事件时间-5m` | `事件时间+10m` | `30s` |
| 日常巡检 | `now-24h` | `now` | `5m` |

---

## 交叉验证输出格式模板

```markdown
## 交叉验证结果

### 时间线对比
| 时间点 | Metrics 表现 | Logs 表现 | 关联性 |
|---|---|---|---|
| 10:23 | CPU 从 30% → 95% | 开始出现 `ConnectionTimeout` | ✅ 强关联 |
| 10:25 | CPU 持续 95% | `NullPointerException` 频发 | ✅ 强关联 |
| 10:30 | CPU 回落 40% | 错误日志停止 | ✅ 异常结束 |

### 关联结论
- **异常时段**: 10:23 - 10:30 (共 7 分钟)
- **Metrics 证据**: CPU 使用率飙升 3x
- **Logs 证据**: 连接超时 → 空指针异常
- **关联强度**: 强 (时间高度吻合)

### 推断
CPU 飙升导致请求处理超时，进而引发空指针异常（可能因超时导致资源未正确初始化）
```

---

## 高级: 滑动窗口交叉验证

用于识别周期性或渐进性问题：

```promql
# Metrics: 过去 6 小时，每 30 分钟的平均 CPU
for t in range(now-6h, now, 30m):
  execute_query(
    query="avg(rate(container_resources_cpu_usage_seconds_total{...}[30m]))",
    time=t
  )
```

```logql
# Logs: 每 30 分钟窗口的错误计数
for t in range(now-6h, now, 30m):
  loki_query(
    query="count_over_time({service_name=\"...\"} |~ \"(?i)error\" [30m])",
    start=t,
    end=t+30m
  )
```

**输出**: 时间对齐的指标-日志对比表，识别周期性异常模式
