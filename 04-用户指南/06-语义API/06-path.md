# path

`POST /api/semantic/path` — 两实体间最短语义路径（BFS）。

## 请求字段

| 字段 | 说明 |
|------|------|
| `from` / `to` | 锚点 |
| `relations` | 可遍历关系；空=全部关系属性 |
| `max_depth` | 默认 4，封顶 8 |
| `limit_per_node` | 每节点邻居上限（默认 200，封顶 2000） |

## 示例

```json
{
  "from": {"class": "Person", "id": "alice"},
  "to": {"class": "Person", "id": "dave"},
  "relations": ["KNOWS", "WORKS_AT"],
  "max_depth": 5
}
```

## 响应

`found`、`length`、`hops[]`（from/relation/to）。

## 相关链接

- 图 HTTP 亦可：`/api/graph/shortest-path`（见知识图谱教程）
- 源码：<https://github.com/jianzhuguo/ontodb/blob/main/crates/onto-server/src/semantic.rs>
