# infer

`POST /api/semantic/infer` — 对一段事实收集查询跑规则闭包，支持 offset/limit 分页。

## 请求字段

| 字段 | 说明 |
|------|------|
| `query` | 内层 SELECT（推理事实范围） |
| `rules` | 如 `["Prp-trp","Prp-inv"]`；空=七条规则全开 |
| `limit` | 页大小（默认 100，封顶 10000） |
| `offset` | 偏移（默认 0） |

## 示例

```json
{
  "query": "SELECT * FROM triples_view",
  "rules": ["Cax-sco", "Prp-trp"],
  "limit": 100,
  "offset": 0
}
```

## 响应

`count`、`has_more`、`next_offset`、`rows`。

> `query` 具体可写的 SELECT 形态依赖你的三元组/关系落地方式，请用小范围查询试跑。

## 相关链接

- [INFER 子句](../05-查询与搜索/12-INFER%20子句.md)
- 源码：<https://github.com/jianzhuguo/ontodb/blob/main/crates/onto-server/src/semantic.rs>
