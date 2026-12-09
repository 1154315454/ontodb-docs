# Schema 与 Ontology（参考）

在 OntoDB 中，**Ontology 即语义 Schema**：结构声明与可推理知识共用同一套 Class / Property 目录。

## 对照

| 传统 Schema | OntoDB Ontology |
|-------------|-----------------|
| 表、列、类型 | Class、Property、RANGE 类型 |
| PRIMARY KEY | 语义锚点 `{Class}::PK` |
| FOREIGN KEY / JOIN | 图边、属性引用、SPARQL |
| CHECK 约束 | REQUIRED、OWL 限制、ExecOnt guard |
| 视图 / 派生 | `INFER`、规则 DSL、语义 API |
| `information_schema` | `SHOW CLASSES` / `DESCRIBE` + 本体推理 |

## DDL 一览

```sql
CREATE ONTOLOGY shop (
  CLASS Product,
  CLASS Component,
  PROPERTY name DOMAIN Product RANGE STRING REQUIRED,
  PROPERTY part_of DOMAIN Component RANGE Product
);

CREATE CLASS Sensor SUBCLASS OF Device;
ALTER CLASS Drug DISJOINT WITH Disease;
```

`CREATE CLASS` / `CREATE ONTOLOGY` / `PROPERTY ... DOMAIN ... RANGE` 既描述存储形态，也描述可推理关系。主键策略见 [主键与语义锚点](../04-用户指南/02-数据类型/02-主键与语义锚点.md)。

## 实践顺序

1. 先建模分类体系与关键关系（T-Box）
2. 再定向量维度、标量过滤列与索引
3. 最后接语义 API、规则与 ExecOnt（若需要过程态）

外部 `.owl` / `.ttl` 文件无官方一键装载时，应转换为上述 DDL（见 [导入本体](../05-数据导入/04-导入本体.md)）。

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

- [本体与 OWL](05-本体与%20OWL.md) · [创建 Ontology](../04-用户指南/01-本体/02-创建%20Ontology.md)
- 产品仓库：<https://github.com/jianzhuguo/ontodb>

- 示例语句以解析器测试与实机为准。

- 示例语句以解析器测试与实机为准。
