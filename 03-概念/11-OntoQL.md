# OntoQL

OntoQL 是 OntoDB 的统一查询语言：一种语法覆盖关系过滤、图遍历、向量检索、本体推理与时空谓词。解析与执行位于 `crates/onto-query`。

## 形态示例

```sql
-- 关系
SELECT * FROM users WHERE age > 25;

-- 图
GRAPH TRAVERSE FROM 'Person::1' OUT LABEL 'knows' DEPTH 3;

-- 向量
VECTOR SEARCH ON documents (embedding) QUERY [0.1, 0.2] TOP 10;

-- 类层次：查父类自动含子类实例
SELECT * FROM Device;

-- 空间
SELECT * FROM pois
WHERE ST_Distance(location, ST_Point(116.4, 39.9)) < 1000;

-- 文本（NGRAM + LIKE）
SELECT id FROM Article WHERE body LIKE '%知识图谱%';
```

## 入口

| 通道 | 说明 |
|------|------|
| HTTP `POST /api/query` | SDK / curl / WebUI 主路径 |
| TCP CLI `--listen` | `ontodb-cli` |
| `--pgwire` / `--mysql` | 协议兼容口，语义仍是 OntoQL 子集 |

## 与专用 API

OntoQL 之外还有语义 HTTP（`/api/semantic/*`）、向量 `/api/vector/search`、混合 `/api/hybrid/query`、SPARQL 等。复杂多跳推荐优先语义 API；简单 CRUD 用 OntoQL。

## 语法成熟度

完整语法在演进中。以服务器实际接受、集成测试与 `--help` 为准；文档示例摘自公开测试与 README，不保证每个发行版字面一致。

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

- [查询概述](../04-用户指南/05-查询与搜索/01-概述.md)
- [SPARQL](12-SPARQL.md) · [INFER 子句](../04-用户指南/05-查询与搜索/12-INFER%20子句.md)

- 示例语句以解析器测试与实机为准。

- 示例语句以解析器测试与实机为准。
