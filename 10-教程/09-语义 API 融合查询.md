# 语义 API 融合查询

把向量、图、推理固定成可复用模式。端点前缀：`/api/semantic/`。用户指南详解各动词。

## 模式表（对照产品叙事）

| 模式 | 链 | 端点组合 |
|------|----|----------|
| M1 | 向量锚点 → 关系反查 | `similar` → `path` / `trace` / graph neighbors |
| M2 | 扇出 → 定位 → 归因 | `expand` → `infer` → `trace` |
| M3 | 多跳 → 验证分离 | 检索链 ∥ `gap`/`explain`/规则校验 |

详见 [语义融合查询模式](../06-AI工具/07-语义融合查询模式.md)。

## 最小试跑

先准备锚点数据（`examples/rag-app` 或 `knowledge-graph`），再：

```bash
curl -s http://127.0.0.1:7912/api/semantic/similar \
  -H 'Content-Type: application/json' \
  -d '{"/* class, column, vector 或 entity_id — 以 OpenAPI 为准 */"}'

curl -s http://127.0.0.1:7912/api/semantic/expand \
  -H 'Content-Type: application/json' \
  -d '{"/* 概念或实体 */"}'

curl -s http://127.0.0.1:7912/api/semantic/trace \
  -H 'Content-Type: application/json' \
  -d '{"/* 追溯目标 */"}'

curl -s http://127.0.0.1:7912/api/semantic/explain \
  -H 'Content-Type: application/json' \
  -d '{"/* 待解释事实 */"}'
```

完整字段：`GET /api/openapi.json` 或 [语义 API 概述](../04-用户指南/06-语义API/01-概述.md)。

## Agent 编排提示

一次用户问题不要把 similar+expand+infer+explain 无条件全打满——按模式选 2～3 步，控制延迟与 token。

## 相关链接

- [高级 RAG](03-高级%20RAG.md) · [问答系统](13-问答系统.md)
