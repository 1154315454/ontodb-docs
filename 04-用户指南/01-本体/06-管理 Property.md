# 管理 Property

Property 描述 Class 上的字段（Datatype）或对象关系（Object）。声明后，写入闸门按 RANGE / REQUIRED / OWL 特性校验。

## 在 CREATE ONTOLOGY 中声明

```sql
CREATE ONTOLOGY kb (
  CLASS Compound,
  PROPERTY id         DOMAIN Compound RANGE STRING REQUIRED,
  PROPERTY smiles     DOMAIN Compound RANGE STRING,
  PROPERTY mol_weight DOMAIN Compound RANGE FLOAT64
);
```

## 独立 CREATE / ALTER

```sql
CREATE DATATYPE PROPERTY name DOMAIN Person RANGE STRING REQUIRED;
CREATE OBJECT PROPERTY knows DOMAIN Person RANGE Person CHARACTERISTICS SYMMETRIC;
CREATE OBJECT PROPERTY hasChild DOMAIN Person RANGE Person INVERSE OF hasParent;

ALTER PROPERTY smiles DOMAIN Compound RANGE STRING REQUIRED;
ALTER PROPERTY price DOMAIN Product RANGE FLOAT64;
```

## 建模选项

| 选项 | 用途 |
|------|------|
| DOMAIN | 属性所属类 |
| RANGE | 值类型或对象类 |
| REQUIRED | 写入闸门强制非空 |
| MULTI_VALUED | 多值（语法见解析器） |
| INVERSE OF | 逆属性，对称派生 |
| CHARACTERISTICS | TRANSITIVE / SYMMETRIC / FUNCTIONAL 等 |

### RANGE 规范名

| 规范名 | 说明 |
|--------|------|
| STRING / INT64 / FLOAT64 / BOOL | 标量 |
| BYTES | 二进制 |
| ARRAY / OBJECT | 嵌套结构 |

别名见 [关于本系列](01-关于本系列%20Ontology.md)。

## 与索引、向量

- 文本检索：属性上建 NGRAM / 全文相关索引（见数据类型 / 索引章）
- 向量列：通常为 ARRAY/专用向量属性 + `VECTOR SEARCH` / HNSW
- 关系属性：配合图遍历与 `INVERSE OF`

## Datatype vs Object

| 种类 | 用途 | 示例 |
|------|------|------|
| DATATYPE | 标量字段 | name STRING、price FLOAT64 |
| OBJECT | 指向另一 Class | knows → Person、partOf → Whole |

OBJECT 属性更常配合 `INVERSE OF` / 传递特性；Datatype 更常配合索引与 REQUIRED。

## 相关链接

- [写入校验与门控](../03-插入与删除/04-写入校验与门控.md)
- [OWL 约束](07-OWL%20约束.md)
- 仓库：<https://github.com/jianzhuguo/ontodb>
