# 修改 Ontology

解析器支持的演进 DDL（摘自 `crates/onto-query/src/parser.rs`）。生产变更建议先在独立命名空间验证。

## ALTER CLASS

```sql
ALTER CLASS Sensor EXTENDS Device;
ALTER CLASS Drug DISJOINT WITH Disease;
ALTER CLASS Product UNIQUE (sku);
ALTER CLASS Product UNIQUE (sku, region);

-- 限制公理（示例来自解析器测试）
ALTER CLASS Protein RESTRICT MINCARDINALITY has_structure 1;
ALTER CLASS Drug RESTRICT SOMEVALUESFROM treats Disease;
```

| 形式 | 用途 |
|------|------|
| `EXTENDS <parent>` | 调整 / 补充继承 |
| `DISJOINT WITH <other>` | 互斥类（对称语义由引擎处理） |
| `UNIQUE (cols...)` | 唯一约束 |
| `RESTRICT <axiom>` | 基数 / someValuesFrom 等限制 |

## ALTER PROPERTY

```sql
ALTER PROPERTY price DOMAIN Product RANGE INT64;
ALTER PROPERTY price DOMAIN Product RANGE FLOAT64;
ALTER PROPERTY name DOMAIN Product RANGE STRING REQUIRED;
```

`ALTER PROPERTY` 至少要改 RANGE 和/或特性；仅改 DOMAIN 而无 RANGE/特性变更时解析器会报错（见测试）。

## 独立创建属性（OntoQL）

```sql
CREATE DATATYPE PROPERTY name DOMAIN Person RANGE STRING REQUIRED;
CREATE OBJECT PROPERTY worksAt DOMAIN Employee RANGE Company CHARACTERISTICS TRANSITIVE;
CREATE OBJECT PROPERTY hasChild DOMAIN Person RANGE Person INVERSE OF hasParent;
```

## 注意

1. 新约束主要作用于**之后的写入**；历史脏数据需单独治理
2. 改继承关系会影响查询展开与授权继承（RBAC 的 CLASS 授权）
3. `DISJOINT` 冲突可能在写入闸门拒写，或在推理面暴露一致性问题
4. 变更后用 `DESCRIBE` / 抽样 `INSERT` 做冒烟

## 变更工单模板

1. 变更说明（继承 / 互斥 / RANGE / REQUIRED）
2. 影子 NS 执行 DDL + 抽样写入
3. 评估历史数据是否违规
4. 生产窗口执行 + `DESCRIBE` 确认
5. 通知 SDK / 导入任务负责人

禁止在未备份时对核心 Class 做破坏性收紧。

## 相关链接

- [OWL 约束](07-OWL%20约束.md) · [管理 Property](06-管理%20Property.md)
- 仓库：<https://github.com/jianzhuguo/ontodb>
