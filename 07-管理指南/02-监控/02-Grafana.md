# Grafana

Compose 生产栈默认带 Grafana（主机端口由 `GRAFANA_PORT` 控制，默认 3000）。K8s 可导入仓库仪表盘 JSON。OntoDB 指标来自 HTTP `:7912/metrics`（不是 TCP CLI `:7913`）。

## Docker Compose

1. 打开 `http://localhost:3000`（或自定义端口）  
2. 登录：`admin` / `GRAFANA_ADMIN_PASSWORD`（务必改默认）  
3. OntoDB 数据源与仪表盘通常已自动 provision（见 `deploy/monitoring/`）

```bash
# 确认指标可抓
curl -s http://localhost:7912/metrics | head
```

上游说明：<https://github.com/jianzhuguo/ontodb/blob/main/deploy/PRODUCTION.md>

## Kubernetes

导入：

```text
deploy/k8s/grafana-dashboard.json
```

数据源指向集群内 Prometheus；OntoDB 指标 job 抓取 `:7912/metrics`。Helm 默认 `podAnnotations` 已含 `prometheus.io/scrape` 等。

## 建议面板

| 面板 | 指标线索 |
|------|----------|
| QPS / 按类型 | `ontodb_queries_total` |
| 延迟 P50/P99 | `ontodb_query_duration_seconds` |
| 连接数 | `ontodb_http_connections_active` / `tcp_*` |
| 存储压力 | `ontodb_sstable_count`、`ontodb_compactions_total` |
| 安全 | `ontodb_auth_attempts_total`、`ontodb_rate_limited_total` |

CDC 无专用 `ontodb_cdc_*` 指标时，用 Kafka lag + OntoDB 错误日志拼盘（见 CDC 监控）。

## 告警建议

1. P99 延迟持续升高 → 查 compact / 缓存 / 慢查询。  
2. `rate_limited_total` 飙升 → 调限流或查滥用密钥。  
3. 认证失败突增 → 密钥泄露或探测。  
4. 磁盘 / SSTable 数量异常 → 存储水位。

## 验收

1. Grafana 能连上 Prometheus 并看到 OntoDB job。  
2. QPS / 延迟面板有非空曲线。  
3. 默认密码已修改。  
4. 告警通知通道（邮件 / 企微等）已联调。

仪表盘 JSON 随版本可能变更，升级后重新导入 `deploy/k8s/grafana-dashboard.json`。


> 端口提醒：HTTP SDK/REST 用 **7912**；TCP CLI 用 **7913**（`--listen`）；`--pgwire` 可选且地址自定。

权威源码：<https://github.com/jianzhuguo/ontodb>。
部署与生产说明见 `deploy/PRODUCTION.md`。
不确定的能力继续标 **待核实**，勿写成已 GA。
本页示例以社区公开树为准，企业发行版以对应发布说明为准。

## 相关链接

- [Prometheus](01-Prometheus.md) · [监控概述](../07-监控概述.md)
- [CDC 监控](../../08-工具/02-数据同步/03-CDC%20监控.md)
