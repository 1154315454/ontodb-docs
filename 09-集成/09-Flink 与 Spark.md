# Flink 与 Spark

产品定位：湖仓 / Spark / Flink 负责冷数据与批量分析，OntoDB 负责在线语义；两边经 **CDC 或导入管道**衔接（README）。

## 消费 CDC（Kafka）

前置：[设置 CDC](../08-工具/02-数据同步/02-设置%20CDC.md)。事件 JSON 字段见 CDC 概述。

### Flink SQL 示意

```sql
CREATE TABLE ontodb_cdc (
  ts BIGINT,
  op STRING,
  class STRING,
  pk STRING,
  `key` STRING,
  after ROW<name STRING, price DOUBLE>,  -- 按实际 payload 调整
  before ROW<name STRING, price DOUBLE>,
  seq BIGINT
) WITH (
  'connector' = 'kafka',
  'topic' = 'ontodb-cdc',
  'properties.bootstrap.servers' = 'localhost:9092',
  'format' = 'json',
  'scan.startup.mode' = 'latest-offset'
);

SELECT class, op, COUNT(*) FROM ontodb_cdc GROUP BY class, op;
```

按 `class` 过滤后写入湖仓表，或触发告警。

### Spark Structured Streaming 示意

```python
df = (spark.readStream.format("kafka")
      .option("kafka.bootstrap.servers", "localhost:9092")
      .option("subscribe", "ontodb-cdc")
      .load())
json_df = df.selectExpr("CAST(value AS STRING) AS payload")
# from_json 解析为 op/class/pk/seq/...
```

## 反向：批量进 OntoDB

1. Spark 产出 JSON/JSONL  
2. 分批 `POST /api/import`（≤10000 行）或 SDK  
3. 先保证 Ontology 已创建  

**无官方** `spark-ontodb` / `flink-ontodb` connector JAR——均属自研或通用 HTTP/Kafka。

## 执行态示例

`examples/execont/test_lake_pipeline_semantic.py`：模拟 CDC 变更写入 ExecOnt 事件链，展示「湖仓变更 → 可推理执行态」，可与真实 Kafka CDC 对接时参考事件建模。

## 相关链接

- [Kafka](10-Kafka.md) · [批量导入](../05-数据导入/03-批量导入.md)
