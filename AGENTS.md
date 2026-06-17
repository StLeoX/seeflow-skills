# 概述

本仓库维护了面向 Seeflow-Agent 的可观测 Skill，希望提供“开箱即用”的观测数据查询和分析能力。

- Seeflow-Agent: 是一个外部的探针程序，是一个利用 eBPF 采集和维护容器观测指标的 K8s DaemonSet，会将 Metrics 上报到 Prometheus 存储，会将 Logs 上报到 Loki 存储。

- seeflow-metrics-skill: 是面向 Metrics 数据的 skill

- seeflow-logs-skill: 是面向 Logs 数据的 skill

- seeflow-o11y-skill: 综合性的可观测 skill

## 动机

为什么指标数据、日志数据，它要接入大模型呢？因为它日志的非结构化数据和指标的半结构化数据，它就天然适合大模型以及  Agent 去处理。而像Trace这样的结构化数据适合用UI去进行结构化的展示（包括里面一些标签属性的呈现），所以我们不会对 Trace 做 MCP 或 Skill。

## 做法

数据层面。
seeflow-o11y-skill 目前仅涉及：1.Prometheus 中的 Metrics 数据，2.Loki 中的 Logs 数据，且均通过 MCP 方式。

少即是多。
我希望 seeflow-o11y-skill 先做好数据查询和基础分析，也就是 Observability 能力，而不深入 RCA 或 Ops 能力。

seeflow-o11y 观测流程。

1. 从页面看 Trace（对于 Agent 属于外部的），再从异常指标到异常日志（对于 Agent 属于可接触的）。
2. 关于异常的判断都交给模型来自主决策。
3. metrics 与 logs 数据之间的关联，是基于服务名称和时间区间。

## TODO

- 深入结合 K8s Labels，进行不同粒度的观测（比如 component 粒度、node 粒度）
- 结合 [mcp-k8s-eye](https://github.com/wenhuwang/mcp-k8s-eye) 等，对 K8s 资源（Resources）进行观测。
