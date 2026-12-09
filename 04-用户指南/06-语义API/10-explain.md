# explain

`POST /api/semantic/explain` — 解释某条三元组为何成立（stated 或 inferred）。

## 请求字段

| 字段 | 说明 |
|------|------|
| `subject` / `predicate` / `object` | 目标三元组 |
| `scope` | 可选：收集前提事实的 SQL SELECT |
| `rules` | 规则过滤；空=全部 |

## 示例

```json
{
  "subject": "Sensor::T1",
  "predicate": "rdf:type",
  "object": "Device",
  "rules": ["Cax-sco"]
}
```

## 响应

| 字段 | 说明 |
|------|------|
| `explained` | 能否解释 |
| `stated` | 是否直接陈述（非推理） |
| `derivations` | 步骤：rule / conclusion / premises |
| `rule_summary` | 规则名 → 次数 |

RBAC 下，不可读的前提会在 explain 链中脱敏。

## 相关链接

- 源码：<https://github.com/jianzhuguo/ontodb/blob/main/crates/onto-server/src/semantic.rs>
