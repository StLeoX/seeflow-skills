# 概述

本仓库维护了面向 Seeflow Agent 所采集指标的 Skill，称为 seeflow-metrics-skill，希望提供“开箱即用”的指标查询和分析能力。

Seeflow Agent 是一个利用 eBPF 采集和维护容器观测指标的 K8s DaemonSet，会将指标上报到 Prometheus 存储。

## 做法

数据层面。该 skill 暂不涉及 Grafana、ELK、Jaeger，大部分基于 Prometheus MCP Server，少量涉及 Kubernetes API。

少即是多。我希望 seeflow-metrics-skill 先做好指标查询和分析，而不深入运维能力。
