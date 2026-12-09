# ExecOnt 执行态本体

在 T-Box（词汇）与 A-Box（事实账本）之上，ExecOnt 增加 **Exec-Box（行为）**：过程、状态、迁移、事件、意图、主体成为一等公民，使「系统做过什么、为何允许下一步」可查询、可推理、可 explain。

## 为什么需要

纯本体善于描述「是什么」；业务系统还需要「进行到哪、能否迁移、谁发起」。ExecOnt 把执行态写进同一数据库，而不是外挂工作流引擎再双写。

## 六面元模型（摘要）

| 面 | 含义 |
|----|------|
| Agent | 主体（人、服务、设备） |
| Process | 过程 / 流程实例 |
| State | 状态节点 |
| Event | 已发生事件 |
| Intent | 意图 / 目标 |
| Resource | 资源 |

详见用户指南 [六面元模型](../04-用户指南/07-ExecOnt/02-六面元模型.md)。

## StateReach 与 guard

- **StateReach**：由迁移事实建图，BFS 求状态可达闭包，与 OWL 规则同宿主、同推导归因。  
- **guard**：迁移前置条件（DDL/OWL、字段比较、`EXISTS`、`BEFORE`/`PREV`），在**写入闸门**求值，失败则拒写。

## 边界

| 是 | 否 |
|----|----|
| 可查询的执行态事实与推理 | 定时调度 / 任务队列 |
| 与 OWL 闸门一体的语义正确性 | 替代 Flink 级流计算 |
| 事件沉淀后再进本体面 | 把原始高频遥测直接当状态边 |

## 示例与元模型

- 示例：<https://github.com/jianzhuguo/ontodb/tree/main/examples/execont>
- 元模型：`examples/execont/exec_onto_meta.sql`
- 湖仓 CDC **模拟**进事件：`examples/execont/test_lake_pipeline_semantic.py`（应用层写法，≠ 内核 CDC）

|

## 最小复现模板

```bash
curl -s http://127.0.0.1:7912/api/health
curl -s http://127.0.0.1:7912/api/query   -H 'Content-Type: application/json'   -d '{"query":"SHOW CLASSES"}'
```

生产启用 `--auth` 后为请求加 Bearer / API Key。TCP CLI：`ontodb-cli --host 127.0.0.1 --port 7913`。

## 交叉引用

- 本主题用户操作见相邻「用户指南」同名章节
- 端口语义：HTTP `7912`；TCP CLI `--listen`（默认 `127.0.0.1:7913`）；PG wire 需 `--pgwire`
- 权威：https://github.com/jianzhuguo/ontodb · README.zh.md
- 未知项（CDC / Raft / 分片 / DEFAULT）见 [OntoDB 限制](../01-关于/04-OntoDB%20限制.md) 或站点限制页

## 相关链接

- [状态可达性](../04-用户指南/07-ExecOnt/03-状态可达性.md)
- [转移卫士](../04-用户指南/07-ExecOnt/04-转移卫士.md)
- [Living Data](07-Living%20Data%20活数据.md)

- 示例语句以解析器测试与实机为准。

- 示例语句以解析器测试与实机为准。
