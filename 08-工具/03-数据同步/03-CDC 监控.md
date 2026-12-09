# CDC 监控

> **未接线**：CDC 写路径未在服务端接通前，监控页仅作预案；勿期待生产级 `ontodb_cdc_*` 指标。

社区树**未见**专用 `ontodb_cdc_*` Prometheus 指标或 `/api/cdc/status` 端点。运维侧建议用下游与通用信号拼监控，并诚实对待写路径成熟度（见概述）。

## 建议信号

| 层级 | 看什么 |
|------|--------|
| OntoDB | `/metrics` 写入/查询量、错误率、WAL/压缩相关指标；进程日志中的 `CDC Kafka publish error` / `CDC webhook error` |
| Kafka | 主题消息速率、生产失败、ISR；**consumer lag**（Flink/Spark 消费组） |
| Webhook | 目标 HTTP 4xx/5xx、超时、重试风暴 |
| 下游 | Flink checkpoint 失败、Spark Structured Streaming 延迟、死信队列 |

```bash
# OntoDB 通用指标（无专用 cdc_* 时仍可看写入与错误）
curl -s http://localhost:7912/metrics | rg -i 'error|write|request' | head

# Kafka 消费组滞后（示意，工具因集群而异）
kafka-consumer-groups.sh --bootstrap-server kafka:9092 \
  --describe --group ontodb-cdc-flink
```

## 事件顺序与去重

- 使用事件内 `seq` 做乱序检测与幂等键（可与 `key`+`seq` 组合）。
- `key` 形态一般为 `class::pk`。
- UPDATE 可同时带 `before`/`after`（`CdcConfig` 默认倾向都包含）。
- 下游务必幂等：至少一次投递是流式系统常态。

## 告警思路

1. **Consumer lag 持续上升** → 下游跟不上或生产中断。
2. **OntoDB 写入成功但 lag 不涨** → 优先怀疑写路径未调用 `CdcManager`（社区树业务发射点 **待核实** / 多见仅测试）；其次查 feature / broker。
3. **大量 publish error 日志** → 网络、鉴权、序列化、主题 ACL。
4. **仅开启 `CDC_ENABLED` 但无 feature** → 二进制可能根本不能外发。

将告警接入已有 Prometheus/Grafana（`deploy/monitoring`）或 Kafka 自带监控即可。Alertmanager 在备份脚本里已有失败通知范例，可借鉴到 CDC 探活 Job。

## 探活清单（建议每日）

| 步骤 | 期望 |
|------|------|
| 插入一条测试行 | 下游 1 分钟内可见 |
| 检查 `seq` 单调 | 无大面积回退 |
| 对比写入 QPS 与主题速率 | 同量级 |
| 查看错误日志 | 无持续 publish error |

## 值班备忘

| 症状 | 优先动作 |
|------|----------|
| lag 飙升 | 查下游消费组与 OntoDB publish 日志 |
| 有写入无消息 | 核实 feature、开关、写路径发射点 |
| 间歇 publish error | 查 broker 网络 / ACL / 序列化 |
| 仅 webhook 失败 | 查 URL、TLS、对方限流 |

## 相关指标缺口

社区树无 `ontodb_cdc_*` 时，不要空等官方面板；先用 Kafka + 日志拼装，并在限制页保留 **待核实**。

## 相关链接

- [设置 CDC](02-设置%20CDC.md) · [管理 CDC 任务](04-管理%20CDC%20任务.md)
- [Prometheus](../../07-管理指南/03-监控/01-Prometheus.md) · [Kafka](../../09-集成/10-Kafka.md)
