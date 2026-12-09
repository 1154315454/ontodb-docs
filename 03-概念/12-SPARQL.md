# SPARQL

OntoDB 支持 **SPARQL 1.1** 常用构造（FILTER / OPTIONAL / UNION / EXISTS 等），对接 RDF / 语义网工具链。三元组事实可来自写入管线的 SPO 化与显式 `INSERT TRIPLE`。

## SDK 示例（Python）

```python
results = db.sparql("""
  PREFIX ex: <http://example.org/>
  SELECT ?name WHERE {
    ?p rdf:type ex:Employee .
    ?p ex:name ?name .
  }
""")
```

各语言 SDK 提供 `sparql(...)`；亦可经 HTTP 等价入口（见 OpenAPI / REST 文档）。OntoQL 侧还可：

```sql
SELECT TRIPLE WHERE subject = "Drug::osi" LIMIT 20;
```

## 与 OntoQL / 图 API

| 方式 | 适合 |
|------|------|
| SPARQL | RDF 风格模式、OPTIONAL/UNION |
| `GRAPH TRAVERSE` / MATCH | 路径、标签边 |
| `INSERT TRIPLE(S)` | 显式 SPO 写入 |
| 语义 API | 多跳融合、explain |

统一语义锚点，避免「SPARQL 一套 IRI、图 API 另一套 ID」。IRI 与 `{Class}::PK` 的映射策略应在项目内固定。

## 示例

知识图谱示例：
<https://github.com/jianzhuguo/ontodb/tree/main/examples/knowledge-graph>

|

## 最小复现模板

```bash
curl -s http://127.0.0.1:7912/api/health
curl -s http://127.0.0.1:7912/api/query   -H 'Content-Type: application/json'   -d '{"query":"SHOW CLASSES"}'
```

生产启用 `--auth` 后为请求加 Bearer / API Key。TCP CLI：`ontodb-cli --host 127.0.0.1 --port 7913`。

## 交叉引用

- 本主题用户操作见相邻「用户指南」同名章节
- 端口语义：HTTP `7912`；TCP CLI `--listen`（默认 `127.0.0.1:7913`）；PG wire 需 `--pgwire`
- 权威：https://github.com/jianzhuguo/ontodb · README.zh.md
- 未知项（CDC / Raft / 分片 / DEFAULT）见 [OntoDB 限制](../01-关于/04-OntoDB%20限制.md) 或站点限制页

## 相关链接

- [语义三元组](../04-用户指南/02-数据类型/13-语义三元组.md)
- [explain](../04-用户指南/06-语义API/10-explain.md)
- [OntoQL](11-OntoQL.md)

- 示例语句以解析器测试与实机为准。

- 示例语句以解析器测试与实机为准。
