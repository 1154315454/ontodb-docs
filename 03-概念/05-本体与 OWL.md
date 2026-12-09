# 本体与 OWL

OntoDB 将 Ontology 作为可推理的元数据，内嵌 **OWL 2 RL** 规则引擎——不是「表结构一份、OWL 文件另一份」。

## 定义示例

```sql
CREATE ONTOLOGY kb (
  CLASS kb.Compound,
  PROPERTY id DOMAIN kb.Compound RANGE STRING,
  PROPERTY smiles DOMAIN kb.Compound RANGE STRING
);

CREATE CLASS EGFRInhibitor EXTENDS Drug;
ALTER CLASS Drug DISJOINT WITH Disease;
```

独立类用 `EXTENDS`；`CREATE ONTOLOGY (...)` 内可用 `SUBCLASS OF`。属性可声明 `inverseOf` / `transitive`；类可 `disjointWith`。

## 规则摘要

| 规则 | 含义 |
|------|------|
| 子类传播 | 子类实例属于父类 |
| 等价类 / 等价属性 | 相互包含 / 互换 |
| 传递 / 对称 / 逆属性 / 子属性 | 关系语义自动派生 |

查询父类自动展开子类；写入时做逻辑一致性闸门。覆盖面是 RL 子集，不是完整 OWL 2 DL。

## 三层叙事（含 ExecOnt）

| 层 | 管什么 |
|----|--------|
| T-Box | 词：类、属性、约束 |
| A-Box | 账：静态事实 |
| Exec-Box | 行：过程 / 状态 / 事件（ExecOnt） |

|

## 最小复现模板

```bash
curl -s http://127.0.0.1:7912/api/health
curl -s http://127.0.0.1:7912/api/query   -H 'Content-Type: application/json'   -d '{"query":"SHOW CLASSES"}'
```

生产启用 `--auth` 后为请求加 Bearer / API Key。TCP CLI：`ontodb-cli -a 127.0.0.1:7913`。

## 交叉引用

- 本主题用户操作见相邻「用户指南」同名章节
- 端口语义：HTTP `7912`；TCP CLI `--listen`（默认 `127.0.0.1:7913`）；PG wire 需 `--pgwire`
- 权威：https://github.com/jianzhuguo/ontodb · README.zh.md
- 未知项（CDC / Raft / 分片 / DEFAULT）见 [OntoDB 限制](../01-关于/04-OntoDB%20限制.md) 或站点限制页

## 相关链接

- [推理引擎](01-架构/04-推理引擎.md)
- 用户指南 [本体系列](../04-用户指南/01-本体/01-关于本系列%20Ontology.md)
- [Schema 与 Ontology（参考）](16-Schema%20与%20Ontology（参考）.md)

- 示例语句以解析器测试与实机为准。

- 示例语句以解析器测试与实机为准。

- 示例语句以解析器测试与实机为准。
