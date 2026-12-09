# bridge

> **企业版（Enterprise）**：默认 / 社区构建下本端点返回 **403**（`Enterprise Edition required`）。下文请求形态仅供企业版参考；社区版不可调用。社区可用：`trace` / `infer` / `path` / `explain`。

`POST /api/semantic/bridge` — 跨本体 / ID 空间实体对齐。

## 请求字段

| 字段 | 说明 |
|------|------|
| `anchor` | 源实体 |
| `target_class` | 目标类 |
| `target_field` | 目标上用于匹配的字段 |
| `strategy` | `exact` / `case_insensitive` / `prefix` / `contains` |
| `limit` | 候选数（默认 10，封顶 50） |

## 示例

```json
{
  "anchor": {"class": "DiseaseName", "id": "lung cancer"},
  "target_class": "MONDO",
  "target_field": "label",
  "strategy": "case_insensitive",
  "limit": 10
}
```

## 响应

`source`、`target_class`、`strategy`、`candidates[]`（key / match_field_value / score）。

## 相关链接

- 源码：<https://github.com/jianzhuguo/ontodb/blob/main/crates/onto-server/src/semantic.rs>
