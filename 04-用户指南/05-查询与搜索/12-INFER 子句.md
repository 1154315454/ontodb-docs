# INFER 子句

查询面显式触发规则推理，与 HTTP `POST /api/semantic/infer` 互补。

> 默认规则集为 **8** 条（含 `StateReach`），不是七条；**无**内置 `triples_view`——`query` 须指向真实类/表。

## 何时用

- 需要物化传递闭包 / 逆属性等派生事实
- 要分页拉取推理结果
- 只要部分规则（如 `Prp-trp`、`Prp-inv`、`Cax-sco`）

## HTTP 形态（稳定）

```bash
curl -s http://127.0.0.1:7912/api/semantic/infer \
  -H 'Content-Type: application/json' \
  -d '{
    "query": "SELECT * FROM my_fact_scope",
    "rules": ["Cax-sco", "Prp-trp"],
    "limit": 100,
    "offset": 0
  }'
```

响应含 `rows`、`has_more`、`next_offset`。

OntoQL 内嵌 `INFER` 关键字的完整语法以 `crates/onto-query` 解析器为准；若客户端暂未拼出子句，优先用语义 API。

## 与 explain

对单条结论调用 `/api/semantic/explain` 可看到 `stated` / `inferred` 与推导步骤。

## 相关链接

- [infer 端点](../06-语义API/04-infer.md)
- [explain](../06-语义API/10-explain.md)
