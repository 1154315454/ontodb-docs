# gap

`POST /api/semantic/gap` — 评估关系表两端实体引用是否落得住。

## 请求字段

| 字段 | 说明 |
|------|------|
| `relation` | 关系类名，如 `sembio.treats` |
| `source_class` | 源实体类 |
| `target_class` | 目标实体类 |

## 示例

```json
{
  "relation": "sembio.treats",
  "source_class": "sembio.Drug",
  "target_class": "sembio.Disease"
}
```

## 响应（摘要）

`total_edges`、`unique_sources` / `unique_targets`、解析成功数与百分比、`sample_dangling_sources` / `sample_dangling_targets`。

用于入库质检与知识完备性看板。

## 相关链接

- 源码：<https://github.com/jianzhuguo/ontodb/blob/main/crates/onto-server/src/semantic.rs>
