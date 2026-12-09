# MCP（Model Context Protocol）

> **企业版端点提醒**：`semantic_similar` / `expand` 在默认 / 社区构建返回 **403**。MCP 工具表请区分社区可用（`explain` / `trace` / `infer` / `path`）与企业版。

**OntoDB 无官方 MCP Server。** Agent 若需 MCP，请自建薄封装，将 HTTP API（`:7912`）暴露为 tools。不要把 TCP CLI（`:7913`）直接塞进 MCP——协议与会话模型都不匹配。

## 建议 Tools

与 [AI 提示词入口](../06-AI工具/08-AI%20提示词入口.md) 对齐：

| Tool | 背后 API |
|------|----------|
| `query(ontoql)` | `POST /api/query` |
| `vector_search(...)` | `POST /api/vector/search` |
| `hybrid_query(...)` | `POST /api/hybrid/query` |
| `semantic_explain` / `trace` / `infer` / `path` | `/api/semantic/*`（社区可用） |
| `semantic_similar` / `expand` | `/api/semantic/*`（**企业版**；社区 403） |
| `graph_neighbors(id)` | 图相关 HTTP / SDK |
| `health()` | `GET /api/health` |

实现可用任意语言的 MCP SDK，内部 `requests` / `fetch` 访问 OntoDB。

## 最小伪实现（示意）

```python
from ontodb import OntoDB

db = OntoDB("http://localhost:7912", api_key='readonly-key')

def query(ontoql: str):
    return db.query(ontoql)

def vector_search(table: str, column: str, vector: list[float], top_k: int = 5):
    return db.vector_search(table, column, vector, top_k=top_k)
```

将上述函数注册为 MCP tools 即可；参数 schema 按 MCP SDK 要求声明。

## 安全

> **权限实然行为（`auth.rs`）**：当前实现中 ReadOnly 放行**所有 GET**（含 `GET /api/admin/*`）以及以 `/query`、`/vector/search`、`/hybrid/query` 结尾的 POST；ReadWrite **仅拦截**路径含 `/admin` 的请求，因此 `POST /api/backup`、`/restore`、`/flush`、`/shutdown` 对 ReadWrite **可用**。勿把「ReadWrite 不能备份」当成现状。该矩阵可能日后收紧——Agent 侧仍应用 OntoQL 允许列表收窄能力。

- 只读 Agent → ReadOnly API Key（并勿暴露 admin 读接口给 Agent）
- 禁止默认暴露 `RESTORE` / `DROP` / backup / flush / shutdown
- 生产强制 TLS；CORS 勿用 `*`
- 对 Agent 输入的 OntoQL 做允许列表（仅 SELECT / VECTOR SEARCH 等）

## 验收

1. MCP 客户端能调用 `health` 与只读 `query`。
2. 用 ReadOnly 密钥时**写入** tool 失败（POST 非 query/search/hybrid）。
3. OntoQL 允许列表拒绝 `DROP` / `RESTORE`。
4. 生产经 HTTPS，密钥不进提示词明文。

## 与 LangChain / Dify 的分工

| 路径 | 适用 |
|------|------|
| MCP | 桌面 / IDE Agent 工具协议 |
| LangChain | Python RAG 流水线 |
| Dify | 可视化工作流 + OpenAPI 工具 |

三者都走 HTTP `:7912`；密钥分级与允许列表策略应一致。

工具 JSON Schema 应限制数组长度与字符串长度，防止 Agent 传入超大向量拖垮超时。

权威源码：<https://github.com/jianzhuguo/ontodb>。

## 相关链接

- [适用于 AI 代理的 OntoDB](../06-AI工具/01-适用于%20AI%20代理的%20OntoDB.md)
- [HTTP REST](08-HTTP%20REST.md) · [LangChain 概述](01-LangChain/01-概述.md)
