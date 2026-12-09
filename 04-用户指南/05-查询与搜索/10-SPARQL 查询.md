# SPARQL 查询

OntoDB 内置 SPARQL 解析与到 OntoQL/SQL 的翻译（`crates/onto-query/src/sparql.rs`），适合 RDF / 知识图谱工作流。HTTP：`POST /api/sparql`；Python SDK：`db.sparql(...)`。

## 支持的查询形态

| 类型 | 说明 |
|------|------|
| `SELECT` | 变量绑定；可 `DISTINCT`、`ORDER BY`、`LIMIT`、`OFFSET` |
| `CONSTRUCT` | 构造三元组模板 |
| `ASK` | 布尔询问 |
| 图模式 | 基本三元组、`FILTER`、`OPTIONAL`、`UNION` |

`PREFIX` 声明按行解析。

## 示例

```sparql
PREFIX ex: <http://example.org/>
SELECT ?name ?age
WHERE {
  ?p a ex:Person .
  ?p ex:name ?name .
  OPTIONAL { ?p ex:age ?age }
  FILTER (?age > 18)
}
ORDER BY ?name
LIMIT 50
```

```sparql
ASK WHERE { ?s <http://example.org/type> <http://example.org/Sensor> }
```

## SDK / HTTP

```python
results = db.sparql('''
    PREFIX ex: <http://example.org/>
    SELECT ?name WHERE { ?p ex:name ?name }
''')
for row in results:
    print(row)
```

```bash
curl -s http://127.0.0.1:7912/api/sparql \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer YOUR_KEY' \
  -d '{"query":"SELECT ?s ?p ?o WHERE { ?s ?p ?o } LIMIT 10"}'
```

## 与 OntoQL / 图 API 的分工

| 需求 | 建议 |
|------|------|
| RDF 标准查询、OPTIONAL/UNION | SPARQL |
| 属性图多跳、最短路径 | `GRAPH TRAVERSE` / SDK `graph_traverse` |
| 业务表过滤聚合 | OntoQL `SELECT` |
| 语义近邻 | `VECTOR SEARCH` / `/api/semantic/similar` |

## 边界

- 联邦 SPARQL `SERVICE` 等高级特性：对照仓库测试与当前 `sparql.rs`；未在解析器声明的形态勿假定可用。
- 复杂正则 `FILTER` 会尽量落到 `LIKE` 模式；极复杂正则可能受限。

## 相关链接

- [SPARQL 概念](../../../03-概念/12-SPARQL.md)
- 示例：<https://github.com/jianzhuguo/ontodb/tree/main/examples/knowledge-graph>
- SDK：<https://github.com/jianzhuguo/ontodb/tree/main/sdk/python>
