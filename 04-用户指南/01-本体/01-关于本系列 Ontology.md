# 关于本系列：Ontology

本系列说明如何在 OntoDB 中创建、查看、修改与删除 Ontology，以及管理 Class / Property 与 OWL 约束。OntoDB 把 Ontology 当作**语义 Schema**：结构声明与可推理知识共用同一套 Class / Property 目录，而不是「表结构一份、OWL 文件另一份」。

## 阅读顺序

1. [创建 Ontology](02-创建%20Ontology.md) — `CREATE ONTOLOGY` / `CREATE CLASS`
2. [查看](03-查看%20Ontology.md) — `SHOW CLASSES` / `DESCRIBE`
3. [修改](04-修改%20Ontology.md) — `ALTER CLASS` / `ALTER PROPERTY`
4. [管理 Class](05-管理%20Class.md) / [Property](06-管理%20Property.md)
5. [OWL 约束](07-OWL%20约束.md) — disjoint / 传递 / 逆属性等
6. [删除](08-删除%20Ontology.md) — `DROP ONTOLOGY`

概念背景：

- [本体与 OWL](../../03-概念/05-本体与%20OWL.md)
- [Schema 与 Ontology（参考）](../../03-概念/16-Schema%20与%20Ontology（参考）.md)
- [统一语义锚点](../../03-概念/04-统一语义锚点.md)

## 权限与导入

`CREATE` / `DROP ONTOLOGY` 与多数 DDL 需 Admin 或显式授权。生产启用 `--auth` 后，先用最小权限账号验证只读发现语句。外部 `.owl`/`.ttl` 无官方一键装载时，转换为 OntoQL DDL，见 [导入本体](../../05-数据导入/04-导入本体.md)。

## 与数据、索引的关系

| 阶段 | 建议 |
|------|------|
| 1 | 定 Class 层次与主键（语义锚点 `{Class}::PK`） |
| 2 | 声明 Property（RANGE / REQUIRED / OWL 特性） |
| 3 | 导入实例；闸门拦截类型与逻辑矛盾 |
| 4 | 按查询模式加标量 / 向量 / NGRAM / 空间索引 |
| 5 | 需要时再挂图边、三元组、ExecOnt、规则 DSL |

先定 Ontology 再灌数，可把类型错误挡在写入闸门。ExecOnt、规则 DSL 在本体稳定后再叠加。

## 属性值域速查

本体属性 `RANGE` 常见别名（`crates/onto-ontology/src/model.rs`）：

| 规范名 | 别名示例 |
|--------|----------|
| STRING | STR / VARCHAR / TEXT |
| INT64 | INT / INTEGER / BIGINT |
| FLOAT64 | FLOAT / DOUBLE / DECIMAL / NUMERIC |
| BOOL | BOOLEAN |
| BYTES | BINARY / BLOB |
| ARRAY | LIST |
| OBJECT | MAP / JSON |

## 常见失败模式

| 现象 | 排查 |
|------|------|
| INSERT 被拒 | REQUIRED / RANGE / disjoint / guard |
| 查父类无子类 | 是否 `EXTENDS`（或 ONTOLOGY 内 `SUBCLASS OF`）成功 |
| SHOW 看不到类 | 命名空间 / 权限 / 未提交 |
| 与 SDK 字段不符 | DESCRIBE 对齐属性名 |

先读本系列再灌数，可显著减少「先脏数据后补 Schema」。

## 相关链接

- [数据类型概述](../02-数据类型/01-概述.md)
- 产品仓库：<https://github.com/jianzhuguo/ontodb>
