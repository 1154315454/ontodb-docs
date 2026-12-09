# expand

> **企业版（Enterprise）**：默认 / 社区构建下本端点返回 **403**（`Enterprise Edition required`）。下文请求形态仅供企业版参考；社区版不可调用。社区可用：`trace` / `infer` / `path` / `explain`。

`POST /api/semantic/expand` — 沿层级关系向上/向下展开，可附带同义关系与向量相似概念。

## 请求字段

| 字段 | 说明 |
|------|------|
| `term` | 锚点（键或 class/id） |
| `relation` | 层级关系名，如 `subclass_of` / `go_is_a` |
| `direction` | `up` / `down` / `both`（默认） |
| `max_depth` | BFS 深度（默认 3，封顶 10） |
| `synonym_relations` | 同义边关系名列表 |
| `similar` | 可选向量扩展块（class/column/key_field/key_value/top_k） |
| `limit` | 每桶节点上限（默认 200，封顶 5000） |

## 示例

```json
{
  "term": {"class": "Disease", "id": "DOID:162"},
  "relation": "subclass_of",
  "direction": "down",
  "max_depth": 3,
  "synonym_relations": ["same_as"],
  "limit": 200
}
```

## 相关链接

- 源码：<https://github.com/jianzhuguo/ontodb/blob/main/crates/onto-server/src/semantic.rs>
