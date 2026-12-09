# similar

> **企业版（Enterprise）**：默认 / 社区构建下本端点返回 **403**（`Enterprise Edition required`）。下文请求形态仅供企业版参考；社区版不可调用。社区可用：`trace` / `infer` / `path` / `explain`。

`POST /api/semantic/similar`

在指定 **class（含类层次）** 上做向量相似检索，可用查询向量或锚点实体向量。

## 请求字段

| 字段 | 说明 |
|------|------|
| `class` | 目标类（搜索范围 = 类 + 子类层次） |
| `column` | 向量列名 |
| `query_vector` | 查询向量（与 `entity_id` 二选一） |
| `entity_id` | 用该实体已有向量作查询 |
| `id_column` | 实体查找列，默认 `id`；键可用 `__pk__` |
| `top_k` | 返回条数（上限 10000） |
| `filter` | 可选 SQL WHERE（同向量搜索校验） |

## 示例

```bash
curl -s http://127.0.0.1:7912/api/semantic/similar \
  -H 'Content-Type: application/json' \
  -d "{
    \"class\": \"Document\",
    \"column\": \"embedding\",
    \"query_vector\": [0.1, 0.2, 0.0],
    \"top_k\": 5,
    \"filter\": \"category = 'database'\"
  }"
```

用实体锚点：

```json
{
  "class": "Compound",
  "column": "fp",
  "entity_id": "ASPIRIN",
  "top_k": 10
}
```

## 响应

`count` + `rows`（命中行字典列表）。

## 相关链接

- [向量搜索](../05-查询与搜索/05-向量搜索.md)
- 源码 `SemanticSimilarRequest`：<https://github.com/jianzhuguo/ontodb/blob/main/crates/onto-server/src/semantic.rs>
