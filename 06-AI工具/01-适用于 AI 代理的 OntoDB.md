# 适用于 AI 代理的 OntoDB

> **企业版端点提醒**：`/api/semantic/similar`、`expand`、`gap`、`bridge`、`subgraph` 在默认 / 社区构建返回 **403**（`Enterprise Edition required`）。社区 Agent 请优先用 `trace` / `infer` / `path` / `explain`，以及 `/api/vector/search`、`/api/hybrid/query`、`/api/query`。

OntoDB 把**向量召回、图关系、OWL-lite 推理、可解释语义 API**放在同一服务里，适合作为 Agent 的「记忆 + 工具」后端，而不是只接一个向量库。

## Agent 常用能力

| 目标 | 入口 | 说明 |
|------|------|------|
| 相似文档 / FAQ | `POST /api/vector/search`、`/api/hybrid/query` | Top-K + 可选 SQL filter |
| 结构化事实 | `POST /api/query`（OntoQL） | 过滤、聚合、关系 |
| 知识图谱邻居 | `/api/graph/*`、`GRAPH TRAVERSE` | 多跳上下文 |
| 子类 / 等价展开 | `/api/semantic/expand`、`infer` | 减少「关键词对不上类名」 |
| 溯源与解释 | `/api/semantic/explain`、`trace`、`path` | 回答「为什么召回」 |
| 执行态 / 流程 | ExecOnt + Living Data | 订单、孪生、质检状态可推理 |

## 推荐接入方式

1. **HTTP + API Key**（所有语言通用；生产走 TLS / Nginx，见 PRODUCTION.md）。
2. **Python SDK** `ontodb` + `ontodb.ai`（LangChain VectorStore、内置 `OntoDBRAG`）。
3. **PG/MySQL Wire**（BI / 既有 SQL 工具只读探查；复杂语义仍走 HTTP）。

**MCP / Dify / HayStack**：无官方一等适配器；可用 HTTP 工具封装自行接入（见 [09-集成](../09-集成/00-概述.md)）。

## 最小 Agent 工具集（示例）

把下列端点注册为 function-calling 工具即可起步：

- `query(ontoql)` → `/api/query`
- `vector_search(class, column, query_vector, top_k, filter?)`
- `semantic_similar` / `expand` / `explain` → `/api/semantic/*`
- `graph_neighbors(id)`

系统提示中应写入：Base URL、鉴权头、**当前 Ontology 的 Class 清单**、禁止臆造表名。参见 [AI 提示词入口](08-AI%20提示词入口.md)。

## 示例仓库

- RAG：`examples/rag-app`
- 多模态目录：`examples/multi-modal`
- 图谱：`examples/knowledge-graph`
- 规则：`examples/rules`

## 相关链接

- [SDK 与 AI 开发](02-SDK%20与%20AI%20开发.md) · [RAG 管道](06-RAG%20管道.md)
- 产品：<https://github.com/jianzhuguo/ontodb>
