# trace

`POST /api/semantic/trace` — 从锚点沿关系链多跳展开（融合模式 M2）。

## 请求字段

| 字段 | 说明 |
|------|------|
| `anchor` | 字符串键，或 `{"class","id"}` |
| `chain` | 跳列表：关系名字符串，或 `{"relation","direction","limit"}` |
| `infer_relations` | 链尾可选 INFER 的关系 |
| `rules` | INFER 规则过滤，如 `["Prp-inv"]`；空=全部 |
| `limit_per_hop` | 每跳边数上限（默认 100，封顶 5000） |
| `inferred_limit` | 推理事实上限（默认 500，封顶 50000） |

`direction`：`out`（默认，prev 为 source）/ `in`（prev 为 target）。

## 示例

```json
{
  "anchor": {"class": "Drug", "id": "DIACEREIN"},
  "chain": [
    "treats",
    {"relation": "associated_with", "direction": "out", "limit": 50}
  ],
  "infer_relations": ["treats"],
  "rules": [],
  "limit_per_hop": 100
}
```

## 响应

`anchor`、`hops[]`（每跳 relation/direction/count/edges）、`inferred` / `inferred_count`。

## 相关链接

- 源码：<https://github.com/jianzhuguo/ontodb/blob/main/crates/onto-server/src/semantic.rs>
