# Seeflow Metrics Skill — Visual Reference

> All diagrams use Mermaid.js. Renders natively in GitHub, VS Code, OpenCode, and any Markdown viewer.

---

## 1. System Architecture

```mermaid
graph TB
    subgraph K8S["Kubernetes Cluster (4 nodes)"]
        subgraph Node1["tcse-v100-01"]
            C1["opensearch-0"]
            C2["kafka"]
            C3["fraud-detection"]
        end
        subgraph Node2["tcse-v100-02"]
            C4["postgres-0"]
            C5["platform-backend"]
            C6["heartbeat"]
        end
        subgraph Node3["tcse-v100-03"]
            C7["nacos-2"]
            C8["ts-execute-service"]
            C9["seeflow-prometheus"]
        end
        subgraph Node4["tcse-flexusx-01"]
            C10["LibreChat"]
            C11["rag_api"]
            C12["mongo-0"]
        end
    end

    subgraph eBPF_Layer["eBPF Probe Layer"]
        P1["CPU Scheduler Hooks"]
        P2["Memory Cgroup Hooks"]
        P3["Network TC Hooks"]
        P4["L7 Protocol Parsers"]
        P5["JVM Perf Events"]
    end

    subgraph Agent["Seeflow Agent (DaemonSet)"]
        A1["Container Registry"]
        A2["Metrics Collector"]
        A3["Prometheus Remote Write"]
    end

    subgraph TSDB["Prometheus TSDB"]
        M1["container_resources_cpu_*"]
        M2["container_resources_memory_*"]
        M3["container_net_tcp_*"]
        M4["container_jvm_*"]
        M5["container_application_type"]
    end

    subgraph MCP["Prometheus MCP Server"]
        T1["execute_query"]
        T2["execute_range_query"]
        T3["list_metrics"]
        T4["get_metric_metadata"]
        T5["get_targets"]
    end

    subgraph Skill["seeflow-metrics-skill"]
        S1["Metric Catalog"]
        S2["10 Analysis Recipes"]
        S3["Query Design Principles"]
        S4["Troubleshooting Guide"]
    end

    User["👤 User / AI Agent"] -->|"why is my pod slow?"| Skill

    C1 & C2 & C3 & C4 & C5 & C6 & C7 & C8 & C9 & C10 & C11 & C12 --> P1 & P2 & P3 & P4 & P5
    P1 & P2 & P3 & P4 & P5 --> A1
    A1 --> A2
    A2 --> A3
    A3 -->|"remote write"| TSDB
    TSDB -->|"HTTP API"| MCP
    T1 & T2 & T3 & T4 & T5 --> S1 & S2 & S3
    S2 & S3 & S4 -->|"analysis results"| User

    style K8S fill:#e8f5e9,stroke:#4caf50
    style eBPF_Layer fill:#fff3e0,stroke:#ff9800
    style Agent fill:#e3f2fd,stroke:#2196f3
    style TSDB fill:#fce4ec,stroke:#e91e63
    style MCP fill:#f3e5f5,stroke:#9c27b0
    style Skill fill:#e0f7fa,stroke:#00bcd4
```

---

## 2. Metric Taxonomy

```mermaid
graph TB
    ROOT["seeflow-agent metrics<br/>57 container + 36 node metrics"]

    ROOT --> NODE["🌐 Node (13 metrics)"]
    ROOT --> CONTAINER["📦 Container (44 metrics)"]

    NODE --> N1["node_info<br/>node_cloud_info<br/>node_uptime_seconds"]
    NODE --> N2["node_resources_cpu_*<br/>(usage, logical_cores)"]
    NODE --> N3["node_resources_memory_*<br/>(total, free, avail, cached)"]
    NODE --> N4["node_resources_disk_*<br/>(reads, writes, io_time) + bytes"]
    NODE --> N5["node_net_*<br/>(bytes, packets, interface_ip, up)"]

    CONTAINER --> ID["🆔 Identity"]
    CONTAINER --> RES["📊 Resources"]
    CONTAINER --> NET["🌍 Network"]
    CONTAINER --> L7["🔌 L7 Protocols ⚠️"]
    CONTAINER --> RT["☕ Runtime"]
    CONTAINER --> OBS["🔍 Observability"]

    ID --> ID1["container_info (image)"]
    ID --> ID2["container_restarts_total"]
    ID --> ID3["container_application_type"]

    RES --> CPU["CPU"]
    RES --> MEM["Memory"]
    RES --> DISK["Disk"]

    CPU --> CPU1["cpu_usage_seconds_total"]
    CPU --> CPU2["cpu_limit_cores"]
    CPU --> CPU3["cpu_throttled_seconds_total"]
    CPU --> CPU4["cpu_delay_seconds_total"]

    MEM --> MEM1["memory_rss_bytes"]
    MEM --> MEM2["memory_cache_bytes"]
    MEM --> MEM3["memory_limit_bytes"]
    MEM --> MEM4["oom_kills_total"]

    DISK --> DISK1["disk_delay_seconds_total"]
    DISK --> DISK2["disk_size / used / reserved"]
    DISK --> DISK3["disk_reads / writes"]
    DISK --> DISK4["disk_read/written_bytes"]

    NET --> TCP["TCP Layer"]
    NET --> LAT["RTT ⚠️"]

    TCP --> TCP1["successful_connects"]
    TCP --> TCP2["failed_connects"]
    TCP --> TCP3["connection_time"]
    TCP --> TCP4["retransmits"]
    TCP --> TCP5["active_connections"]
    TCP --> TCP6["bytes_sent / received"]
    TCP --> TCP7["listen_info"]

    LAT --> LAT1["net_latency_seconds"]

    L7 --> L7_HTTP["HTTP"]
    L7 --> L7_PG["Postgres"]
    L7 --> L7_REDIS["Redis"]
    L7 --> L7_MYSQL["MySQL"]
    L7 --> L7_MONGO["MongoDB"]
    L7 --> L7_KAFKA["Kafka"]
    L7 --> L7_CASS["Cassandra"]
    L7 --> L7_RMQ["RabbitMQ"]
    L7 --> L7_NATS["NATS"]
    L7 --> L7_DUBBO["Dubbo"]
    L7 --> L7_DNS["DNS"]
    L7 --> L7_MEMC["Memcached"]

    RT --> JVM["JVM"]
    RT --> PY["Python ⚠️"]

    JVM --> JVM1["jvm_info"]
    JVM --> JVM2["heap_size / used"]
    JVM --> JVM3["gc_time (per collector)"]
    JVM --> JVM4["safepoint_time"]
    JVM --> JVM5["safepoint_sync_time"]

    PY --> PY1["thread_lock_wait_time"]

    OBS --> OBS1["log_messages_total ⚠️"]
    OBS --> OBS2["ip_to_fqdn ⚠️"]

    style ROOT fill:#263238,stroke:#546e7a,color:#fff
    style NODE fill:#e8f5e9,stroke:#4caf50
    style CONTAINER fill:#e3f2fd,stroke:#2196f3
    style L7 fill:#fff3e0,stroke:#ff9800
    style RT fill:#fce4ec,stroke:#e91e63
    style OBS fill:#f3e5f5,stroke:#9c27b0
```

---

## 3. Query Workflow (4 Steps)

```mermaid
flowchart TD
    START(["👤 User asks:<br/>'why is my pod slow?'"]) --> S1

    S1["🔍 Step 1: Understand<br/>Map question to metric category"]
    S1 --> S2

    S2["📋 Step 2: Discover<br/>list_metrics(filter_pattern='container_...')"]
    S2 --> CHECK{"Metrics<br/>available?"}
    
    CHECK -->|"yes"| S3
    CHECK -->|"no"| ALT["Explain why absent<br/>(TLS, probe limitation)"]
    ALT --> END1(["User understands limitation"])

    S3["ℹ️ Step 3: Get Labels<br/>get_metric_metadata(metric='...')"]
    S3 --> S4

    S4["📊 Step 4: Query & Analyze<br/>execute_query() or execute_range_query()"]
    S4 --> S5

    S5{"Result<br/>meaningful?"}
    S5 -->|"yes"| RENDER["Present with context:<br/>• Top offenders<br/>• Threshold comparison<br/>• Prometheus UI link"]
    S5 -->|"empty"| TROUBLE["Troubleshoot:<br/>1. Check raw value<br/>2. Widen rate window<br/>3. Verify labels"]

    RENDER --> END2(["✅ Analysis delivered"])
    TROUBLE --> S2

    style START fill:#e0f7fa,stroke:#00bcd4
    style END1 fill:#fce4ec,stroke:#e91e63
    style END2 fill:#e8f5e9,stroke:#4caf50
    style S1 fill:#e3f2fd,stroke:#2196f3
    style S2 fill:#fff3e0,stroke:#ff9800
    style S3 fill:#f3e5f5,stroke:#9c27b0
    style S4 fill:#e8f5e9,stroke:#4caf50
```

---

## 4. Recipe Decision Tree

```mermaid
flowchart TD
    Q["❓ What's the problem?"] --> Q1{"Resource related?"}
    
    Q1 -->|"CPU slow"| R1["Recipe 1: CPU Usage %<br/>rate(cpu_usage[5m]) / limit"]
    Q1 -->|"CPU throttled"| R2["Recipe 2: CPU Throttling<br/>rate(cpu_throttled[5m]) > 0"]
    Q1 -->|"Memory high"| R3["Recipe 3: OOM Risk<br/>rss / limit > 85%"]
    Q1 -->|"Disk slow"| R7["Recipe 7: Disk I/O<br/>rate(disk_delay[5m])"]
    
    Q1 -->|"Network"| Q2{"What kind?"}
    Q2 -->|"Connection errors"| R5["Recipe 5: TCP Troubleshoot<br/>failed_connects / successful"]
    Q2 -->|"Packet loss"| R5A["Recipe 5: Retransmits<br/>rate(retransmits[5m]) > 0"]
    Q2 -->|"Latency"| R5B["Recipe 5: Network RTT<br/>container_net_latency_seconds"]

    Q1 -->|"App problem"| Q3{"What language?"}
    Q3 -->|"Java"| R6["Recipe 6: JVM GC<br/>rate(gc_time[5m])"]
    Q3 -->|"Python"| R6A["Recipe 6: Python GIL<br/>rate(gil_wait[5m])"]

    Q --> Q4{"Operational?"}
    Q4 -->|"What's running?"| R9["Recipe 9: App Discovery<br/>container_application_type"]
    Q4 -->|"Restarting?"| R9A["Recipe: Restart Rate<br/>rate(restarts[1h]) > 0"]
    Q4 -->|"Top consumers?"| R8["Recipe 8: Top N<br/>topk(5, rate(metric[5m]))"]

    Q --> Q5{"L7 Protocol?"}
    Q5 -->|"DB slow"| R4["Recipe 4: L7 Latency<br/>histogram_quantile(0.99, ...)"]
    Q5 -->|"HTTP errors"| R4A["Recipe 4: HTTP Analysis<br/>rate(http_requests[5m])"]

    style Q fill:#263238,stroke:#546e7a,color:#fff
    style R1 fill:#e8f5e9,stroke:#4caf50
    style R2 fill:#fff3e0,stroke:#ff9800
    style R3 fill:#fce4ec,stroke:#e91e63
    style R4 fill:#e3f2fd,stroke:#2196f3
    style R5 fill:#f3e5f5,stroke:#9c27b0
    style R6 fill:#e0f7fa,stroke:#00bcd4
    style R7 fill:#fff9c4,stroke:#fbc02d
    style R8 fill:#c8e6c9,stroke:#388e3c
    style R9 fill:#d1c4e9,stroke:#512da8
```

---

## 5. Label Relationship Map

How Seeflow labels connect metrics across layers:

```mermaid
graph LR
    CID["container_id<br/>/k8s/ns/pod/container"]

    CID --> CPUS["cpu_usage<br/>cpu_limit<br/>cpu_throttled"]
    CID --> MEMS["memory_rss<br/>memory_cache<br/>memory_limit"]
    CID --> DISKS["disk_*<br/>(device, mount_point)"]
    CID --> APPS["application_type"]
    CID --> REST["restarts_total"]
    CID --> OOM["oom_kills_total"]

    subgraph Network Slicing
        CID --> DEST["destination<br/>(remote IP:port)"]
        CID --> ADEST["actual_destination<br/>(resolved IP:port)"]
        DEST --> TCP_M["TCP connections<br/>retransmits<br/>bytes sent/received"]
        ADEST --> TCP_M
    end

    subgraph JVM Slicing
        CID --> JVMID["jvm<br/>(command line / jar)"]
        JVMID --> GC["gc<br/>(collector name)"]
        JVMID --> HEAP["heap_size<br/>heap_used"]
        GC --> GCT["gc_time_seconds"]
    end

    CID --> ML["machine_id"]
    ML --> NODES["node_resources_*<br/>node_uptime_seconds"]

    style CID fill:#263238,stroke:#546e7a,color:#fff
    style DEST fill:#fff3e0,stroke:#ff9800
    style ADEST fill:#ffe0b2,stroke:#ff9800
    style JVMID fill:#fce4ec,stroke:#e91e63
```

---

## 6. Conditional Metrics Map

Which metrics are always present vs. conditionally available:

```mermaid
graph TD
    ALL["57 container metrics registered"]

    ALL --> ALWAYS["✅ Always Present<br/>(Resource + TCP + JVM)"]
    ALL --> COND["⚠️ Conditional<br/>(eBPF probe dependent)"]

    ALWAYS --> A1["container_info"]
    ALWAYS --> A2["container_restarts_total"]
    ALWAYS --> A3["container_resources_cpu_*"]
    ALWAYS --> A4["container_resources_memory_*"]
    ALWAYS --> A5["container_resources_disk_*"]
    ALWAYS --> A6["container_net_tcp_*"]
    ALWAYS --> A7["container_jvm_*"]
    ALWAYS --> A8["container_application_type"]
    ALWAYS --> A9["container_oom_kills_total"]

    COND --> C1["L7 Protocols<br/>(HTTP, Postgres, Redis,<br/>MySQL, Kafka, MongoDB,<br/>Cassandra, DNS, etc.)"]
    COND --> C2["container_net_latency_seconds"]
    COND --> C3["container_log_messages_total"]
    COND --> C4["ip_to_fqdn"]
    COND --> C5["container_python_thread_lock_wait"]

    C1 -.-> TLS["Blocked by TLS<br/>encryption"]
    C2 -.-> PROBE["Requires active<br/>RTT probing"]
    C3 -.-> LOG["Requires log pattern<br/>extraction enabled"]
    C4 -.-> DNS["Requires DNS traffic<br/>observation"]

    style ALWAYS fill:#e8f5e9,stroke:#4caf50
    style COND fill:#fff3e0,stroke:#ff9800
    style TLS fill:#fce4ec,stroke:#e91e63
    style PROBE fill:#fce4ec,stroke:#e91e63
    style LOG fill:#fce4ec,stroke:#e91e63
    style DNS fill:#fce4ec,stroke:#e91e63
```

---

## 7. Recipe Effectiveness (Live-Cluster Verified)

```mermaid
graph LR
    subgraph Verified["✅ Verified on live cluster"]
        V1["CPU Usage"]
        V2["CPU Throttling"]
        V3["Memory OOM"]
        V4["TCP Retransmits"]
        V5["JVM GC Pressure"]
        V6["App Discovery"]
        V7["Top Consumers"]
        V8["Container Restarts"]
        V9["OOM Kill Detection"]
    end

    subgraph Partial["⚠️ Works but needs tuning"]
        P1["Disk I/O<br/>(counter=0)"]
    end

    subgraph Absent["❌ No live data"]
        A1["L7 Protocols<br/>(TLS blocked)"]
        A2["Network RTT"]
        A3["Log Patterns"]
        A4["Python GIL"]
        A5["DNS Mapping"]
    end

    style Verified fill:#e8f5e9,stroke:#4caf50
    style Partial fill:#fff3e0,stroke:#ff9800
    style Absent fill:#fce4ec,stroke:#e91e63
```

---

## 8. PromQL Patterns Cheat Sheet

```mermaid
graph TB
    subgraph Patterns["Essential PromQL Patterns for Seeflow"]
        P1["rate(metric[5m])<br/>↳ Per-second rate of counters"]
        P2["topk(N, metric)<br/>↳ Top N consumers"]
        P3["metric / on(label) other_metric<br/>↳ Join across metric families"]
        P4["histogram_quantile(0.99, ...)<br/>↳ Percentiles from histograms"]
        P5["label_replace(metric, 'ns', '$1', 'container_id', '/k8s/([^/]+)/.*')<br/>↳ Extract K8s namespace"]
        P6["sum by (label) (rate(metric[5m]))<br/>↳ Aggregate across containers"]
    end

    style Patterns fill:#e3f2fd,stroke:#2196f3
```
