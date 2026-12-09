# 管理 Class

Class 是 OntoDB 的类型与实例容器：存储键、图顶点、向量文档键、三元组主体都围绕 `{Class}::PK`。

## 创建与继承

```sql
CREATE CLASS Drug;
CREATE CLASS EGFRInhibitor SUBCLASS OF Drug;
CREATE CLASS ThirdGenEGFR SUBCLASS OF EGFRInhibitor;

-- 或批量
CREATE ONTOLOGY pharma (
  CLASS Drug,
  CLASS EGFRInhibitor SUBCLASS OF Drug
);
```

也可事后挂继承：

```sql
ALTER CLASS Sensor EXTENDS Device;
```

## 查询自动展开

```sql
INSERT INTO ThirdGenEGFR (id, name) VALUES ('osi', 'Osimertinib');

-- 查父类即可命中子孙实例
SELECT * FROM Drug;
SELECT * FROM EGFRInhibitor;
```

无需在应用层维护 `IN ('ThirdGenEGFR', ...)` 列表。新增子类后，旧查询代码可继续命中。

## 互斥与唯一

```sql
ALTER CLASS Drug DISJOINT WITH Disease;
ALTER CLASS Drug UNIQUE (drug_id, atc_code);
```

互斥用于挡住「同一实体同时是药又是病」这类语义矛盾；唯一约束保护业务键。

## 与权限

对 CLASS 的 `GRANT` 默认可覆盖子类；需要收窄时用 `ONLY`（见 RBAC 文档）。改继承前确认授权是否意外放大。

## 发现

```sql
SHOW CLASSES;
DESCRIBE Drug;
```

## 层次深度建议

| 深度 | 建议 |
|------|------|
| 2～4 层 | 常见业务分类，查询展开收益明显 |
| 过深过宽 | 注意推理预算与授权继承面 |
| 频繁横跳 | 优先等价类 / 桥接，而非复制实例 |

生物医药「药 → 抑制剂 → 代际」是典型受益层次。

## 相关链接

- [创建 Ontology](02-创建%20Ontology.md) · [OWL 约束](07-OWL%20约束.md)
- [统一语义锚点](../../03-概念/04-统一语义锚点.md)
- 仓库：<https://github.com/jianzhuguo/ontodb>
