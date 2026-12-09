# Kafka

OntoDB 将 Kafka 用作 **CDC 出站总线**（非内嵌 Kafka）。实现：`KafkaCdcPublisher`（`feature = cdc-kafka`，见 `crates/onto-server/src/cdc.rs`）。

## 配置

| 项 | 来源 |
|----|------|
| 启用 | `--cdc-enabled` / `CDC_ENABLED` |
| Brokers | `--cdc-kafka-brokers` / `CDC_KAFKA_BROKERS`（默认 `localhost:9092`） |
| Topic | `--cdc-topic` / `CDC_TOPIC`（默认 `ontodb-cdc`） |
| client.id | 代码默认 `ontodb-cdc-producer` |
| linger / buffer | `CdcConfig.flush_interval_ms` / `batch_size` |

```bash
ontodb-server \
  --data-dir /data/ontodb \
  --http 0.0.0.0:7912 \
  --listen 0.0.0.0:7913 \
  --cdc-enabled \
  --cdc-kafka-brokers kafka1:9092,kafka2:9092 \
  --cdc-topic ontodb-cdc
```

消息：`key` = 实体 `class::pk`，`value` = `CdcEvent` JSON（含 `op` / `seq` / `before` / `after` 等）。

## 消费者

- Flink / Spark：见 [Flink 与 Spark](09-Flink%20与%20Spark.md)  
- 微服务：任意 Kafka client，按 `seq` 幂等  
- 日志系统：可再经 Kafka Connect 转发（自建）

下游过滤 Class 优先在消费侧完成；服务端白名单 **待核实**。

## 注意

1. 镜像须带 `cdc-kafka` 与 librdkafka。  
2. 写路径是否已调用 `CdcManager`：社区树业务发射点 **待核实**（多见测试）——启用前必须做「写入→Kafka」实测。  
3. 无 Debezium 式「连 OntoDB 当源」的官方 Connector——OntoDB **自己生产**到 Kafka。  
4. Webhook 替代见 `cdc-webhook` feature。  
5. Kafka 与 HTTP `:7912` / CLI `:7913` 无关；勿把 broker 端口和 OntoDB 端口混用。

## 验收

1. 二进制含 `cdc-kafka`。  
2. 测试 `INSERT` 后主题出现 JSON，`key`/`seq`/`op` 齐全。  
3. 关闭 `CDC_ENABLED` 并重启后不再有新消息。  
4. Consumer 按 `seq` 幂等；lag 看板已配置。

若写入成功但无消息，先查写路径是否调用 `CdcManager`（**待核实**），再查 broker/ACL。

## 主题命名建议

| 环境 | 主题示例 |
|------|----------|
| 开发 | `ontodb-cdc-dev` |
| 预发 | `ontodb-cdc-staging` |
| 生产 | `ontodb-cdc` + 多租户后缀 |

与 `CDC_TOPIC` 保持一致，滚动变更时先扩消费者。

## 相关链接

- [设置 CDC](../08-工具/02-数据同步/02-设置%20CDC.md)
- [CDC 监控](../08-工具/02-数据同步/03-CDC%20监控.md)
- [集成概述](01-概述.md)
