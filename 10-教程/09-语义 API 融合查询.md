# 语义 API 融合查询

> **企业版端点提醒**：`similar` / `expand` / `gap` / `bridge` / `subgraph` 在默认 / 社区构建返回 **403**。下列模式中含这些动词的步骤仅企业版可跑；社区请用 `path` / `trace` / `infer` / `explain`，或用 `/api/vector/search` 替代 similar。

把向量、图、推理固定成可复用模式。端点前缀：`/api/semantic/`。用户指南详解各动词。

## 模式表（对照产品叙事）

| 模式 | 链 | 端点组合 |
|------|----|----------|
| M1 | 向量锚点 → 关系反查 | `similar`（企业版）→ `path` / `trace` / graph neighbors |
| M2 | 扇出 → 定位 → 归因 | `expand`（企业版）→ `infer` → `trace` |
| M3 | 多跳 → 验证分离 | 检索链 ∥ `gap`（企业版）/`explain`/规则校验 |

详见 [语义融合查询模式](../06-AI工具/07-语义融合查询模式.md)。

## 最小试跑

先准备锚点数据（`examples/rag-app` 或 `knowledge-graph`），再：

```bash
# similar / expand：企业版；社区默认构建 403
curl -s http://127.0.0.1:7912/api/semantic/similar \
  -H 'Content-Type: application/json' \
  -d '{"class":"Document","column":"embedding","query_vector":[0.1,0.2,0.0],"top_k":5}'

curl -s http://127.0.0.1:7912/api/semantic/expand \
  -H 'Content-Type: application/json' \
  -d '{"term":{"class":"Disease","id":"DOID:162"},"relation":"subclass_of","direction":"down","max_depth":3}'

# 社区可用
curl -s http://127.0.0.1:7912/api/semantic/trace \
  -H 'Content-Type: application/json' \
  -d '{"/* 追溯目标 — 字段见语义 API 用户指南 */"}'

curl -s http://127.0.0.1:7912/api/semantic/explain \
  -H 'Content-Type: application/json' \
  -d '{"subject":"...","predicate":"...","object":"..."}'
```

完整字段：`GET /api/openapi.json` 或 [语义 API 概述](../04-用户指南/06-语义API/01-概述.md)。

## Agent 编排提示

一次用户问题不要把 similar+expand+infer+explain 无条件全打满——按模式选 2～3 步，控制延迟与 token。社区构建请跳过会 403 的企业端点。

## 相关链接

- [高级 RAG](03-高级%20RAG.md) · [问答系统](13-问答系统.md)
