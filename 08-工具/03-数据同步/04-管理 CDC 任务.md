# 管理 CDC 任务

> **未接线**：无 `/api/cdc/tasks`；进程级 `--cdc-enabled` 亦未接到运行中的 `CdcManager`。本章描述配置意图，非已交付任务管理面。

## 当前模型

OntoDB CDC 在源码中是**进程级开关 + 发布器**，不是独立「任务」CRUD 实体：

- 开启/关闭：重启进程并设置 `CDC_ENABLED` / `--cdc-enabled`
- 改 brokers/topic：改环境变量或 flag 后滚动重启
- **未见** `/api/cdc/tasks` 一类管理 API（检索社区树无匹配）

因此「任务管理」在现阶段 ≈ **配置管理 + 发布版本变更**。

## 关键配置

| Flag | 环境变量 | 默认 |
|------|----------|------|
| `--cdc-enabled` | `CDC_ENABLED` | false |
| `--cdc-kafka-brokers` | `CDC_KAFKA_BROKERS` | `localhost:9092` |
| `--cdc-topic` | `CDC_TOPIC` | `ontodb-cdc` |

```bash
ontodb-server \
  --data-dir /data/ontodb \
  --http 0.0.0.0:7912 \
  --listen 0.0.0.0:7913 \
  --cdc-enabled \
  --cdc-kafka-brokers kafka1:9092,kafka2:9092 \
  --cdc-topic ontodb-cdc
```

## 推荐操作手册

1. **变更主题或集群**：先扩容下游 consumer 订阅新主题，再滚动 OntoDB。
2. **暂停消费**：停下游消费组即可；源端若需停发，关闭 `CDC_ENABLED` 并重启。
3. **过滤 Class**：`CdcEvent` 含 `class` 字段——优先在 **Flink/Spark SQL / Kafka Streams** 侧过滤。服务端 Class 白名单是否存在属 **待核实**。
4. **多租户**：按命名空间部署多套 OntoDB+主题，或在下游按 `key` 前缀分流。
5. **与 ExecOnt**：内核 CDC ≠ 自动写入 `ExecEvent`；执行态需应用层转换（见仓库测试 `test_lake_pipeline_semantic.py`）。
6. **写路径成熟度**：社区树是否在所有 DML 路径调用 `CdcManager` 属 **待核实**——变更配置前用插入实测。

## Feature 与依赖

| Feature | 依赖 | 用途 |
|---------|------|------|
| `cdc-kafka` | rdkafka | 生产到 Kafka |
| `cdc-webhook` | reqwest | HTTP POST 事件 |

```bash
cargo build -p onto-server --features cdc-kafka
# 或
cargo build -p onto-server --features cdc-webhook
```

无上述 feature 的二进制即使设置 `CDC_ENABLED` 也可能无法真正外发——部署前确认发行镜像的 feature 集合（**待核实** 各公开镜像）。

## 变更检查表

- [ ] 下游已订阅新 topic / 新 broker
- [ ] 二进制含对应 feature
- [ ] 滚动重启后 `/api/health` 正常
- [ ] 测试 INSERT 能在下游看到事件
- [ ] consumer lag 看板已更新消费组名

## 相关链接

- [设置 CDC](02-设置%20CDC.md) · [CDC 监控](03-CDC%20监控.md) · [Kafka](../../09-集成/10-Kafka.md)
