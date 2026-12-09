# subgraph

> **企业版（Enterprise）**：默认 / 社区构建下本端点返回 **403**（`Enterprise Edition required`）。下文请求形态仅供企业版参考；社区版不可调用。社区可用：`trace` / `infer` / `path` / `explain`。

`POST /api/semantic/subgraph` — 抽取锚点邻域子图，供可视化或 RAG 上下文。

## 请求字段

| 字段 | 说明 |
|------|------|
| `anchor` | 中心实体 |
| `relations` | 遍历关系；空=全部 |
| `depth` | BFS 深度（默认 2，封顶 5） |
| `limit` | 最大节点数（默认 200，封顶 2000） |

## 示例

```json
{
  "anchor": {"class": "Drug", "id": "DISULFIRAM"},
  "relations": ["inhibits", "targets"],
  "depth": 2,
  "limit": 100
}
```

响应含节点（key/depth）与边（source/relation/target）列表（字段名以实际 JSON 为准）。

## 相关链接

- [RAG 管道](../../06-AI工具/06-RAG%20管道.md)
- 源码：<https://github.com/jianzhuguo/ontodb/blob/main/crates/onto-server/src/semantic.rs>
