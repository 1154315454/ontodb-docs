# 设置 CDC

> **未接线**：即使按下列步骤编译并传入 `--cdc-enabled`，服务端主程序当前**不实例化** `CdcManager`，写路径无业务发射。下列步骤仅说明设计/源码声明，不能保证 Kafka 出消息。

## 1. 编译 Feature

Kafka / Webhook 发布器**默认不编入**：

```text
# crates/onto-server/Cargo.toml
cdc-kafka = ["dep:rdkafka"]    # 需宿主机 librdkafka
cdc-webhook = ["dep:reqwest"]
```

构建示例（按项目实际 workspace 命令调整）：

```bash
cargo build -p onto-server --features cdc-kafka
# 或
cargo build -p onto-server --features cdc-webhook
```

确认发行镜像是否已打开对应 feature——**待核实**各公开镜像的 feature 集合。

## 2. 启动参数 / 环境变量

摘自 `crates/onto-server/src/main.rs`：

| Flag | 环境变量 | 默认 | 含义 |
|------|----------|------|------|
| `--cdc-enabled` | `CDC_ENABLED` | false | 启用 CDC |
| `--cdc-kafka-brokers` | `CDC_KAFKA_BROKERS` | `localhost:9092` | Kafka bootstrap（逗号分隔） |
| `--cdc-topic` | `CDC_TOPIC` | `ontodb-cdc` | 主题名 |

```bash
ontodb-server \
  --data-dir ./data \
  --http 0.0.0.0:7912 \
  --cdc-enabled \
  --cdc-kafka-brokers kafka1:9092,kafka2:9092 \
  --cdc-topic ontodb-cdc
```

Compose / K8s 可将上述环境变量写入 `.env` 或 ConfigMap。

## 3. CdcConfig 代码默认值

结构体默认（**未必都有 CLI 暴露**——`include_before` 等是否可配属 **待核实**）：

| 字段 | 默认 |
|------|------|
| `client_id` | `ontodb-cdc-producer` |
| `include_before` / `include_after` | `true` |
| `batch_size` | `100`（映射到 Kafka `queue.buffering.max.messages`） |
| `flush_interval_ms` | `1000`（`linger.ms`） |

Webhook 发布器构造为 URL + HTTP POST JSON；**CLI 是否提供 webhook URL flag** 属 **待核实**（源码以 feature 模块为主）。

## 4. 验收清单

1. 二进制含 `cdc-kafka`（或 webhook）。
2. Kafka 可连通，主题已创建（或允许 auto-create）。
3. 开启 `--cdc-enabled` 后执行一次 `INSERT`。
4. Consumer 读到 JSON，核对 `op`/`seq`/`key`。
5. 若无消息：检查日志中 `CDC Kafka publish error`，并确认写路径是否已挂接 `CdcManager`（见概述「成熟度」）。

## 相关链接

- [概述](01-概述.md) · [CDC 监控](03-CDC%20监控.md)
