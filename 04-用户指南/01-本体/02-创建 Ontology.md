# 创建 Ontology

## CREATE ONTOLOGY（推荐批量声明）

解析器支持（测试用例摘录自 `crates/onto-ontology` / `onto-query`）：

```sql
CREATE ONTOLOGY shop (
  CLASS Product,
  CLASS Customer,
  PROPERTY name   DOMAIN Product  RANGE STRING REQUIRED,
  PROPERTY price  DOMAIN Product  RANGE INT64,
  PROPERTY active DOMAIN Product  RANGE BOOL,
  PROPERTY email  DOMAIN Customer RANGE STRING
);
```

也可只声明类，属性稍后用独立 DDL 补：

```sql
CREATE ONTOLOGY shop (CLASS Product);
```

生物医药示例（README）：

```sql
CREATE ONTOLOGY kb (
  CLASS kb.Compound,
  PROPERTY id         DOMAIN kb.Compound RANGE STRING,
  PROPERTY smiles     DOMAIN kb.Compound RANGE STRING,
  PROPERTY inchi_key  DOMAIN kb.Compound RANGE STRING,
  PROPERTY formula    DOMAIN kb.Compound RANGE STRING,
  PROPERTY mol_weight DOMAIN kb.Compound RANGE STRING
);
```

## 逐步声明类层次

```sql
CREATE CLASS Device;
CREATE CLASS Sensor EXTENDS Device;
CREATE CLASS TemperatureSensor EXTENDS Sensor;
```

HTTP：

```bash
curl -s http://127.0.0.1:7912/api/query \
  -H 'Content-Type: application/json' \
  -d '{"query":"CREATE CLASS Device"}'
```

CLI（连 `--listen`，默认 `127.0.0.1:7913`）：

```bash
ontodb-cli -a 127.0.0.1:7913 -q "CREATE CLASS Device"
```

## 创建后发生什么

| 效果 | 说明 |
|------|------|
| 目录可见 | `SHOW CLASSES` / `DESCRIBE` 可发现 |
| 写入闸门 | 后续 `INSERT` 按类型 / REQUIRED / OWL 校验 |
| 查询展开 | 查父类自动含子类实例 |
| 锚点 | 实例键形如 `{Class}::PK`，供图 / 向量 / 三元组共用 |

这不是「只建表」：独立 `CREATE CLASS` 用 `EXTENDS` 声明继承；在 `CREATE ONTOLOGY (...)` 内部可用 `SUBCLASS OF`。属性可后续声明 `INVERSE OF`、传递等特性。

## 相关链接

- [查看 Ontology](03-查看%20Ontology.md) · [管理 Class](05-管理%20Class.md)
- 集成测试：`crates/onto-query/tests/integration_query_storage.rs`
- 仓库：<https://github.com/jianzhuguo/ontodb>
