# Ontology 实战（入门）

用最小例子体验「本体即元数据」与子类自动展开。

## 1. 定义类层次

```sql
CREATE CLASS Device;
CREATE CLASS Sensor SUBCLASS OF Device;
CREATE CLASS TemperatureSensor SUBCLASS OF Sensor;
```

也可使用 `CREATE ONTOLOGY` 批量声明类与属性（见产品 README 示例）。

## 2. 写入

```sql
INSERT INTO TemperatureSensor (id, location, temperature)
VALUES ('T1', 'Factory_A', 36.5);
```

一次 INSERT 会走七步写入联动（文档 → 图 → 三元组 → 闸门/推理相关步骤 → 向量/索引等，视声明字段而定）。

## 3. 查询自动展开

```sql
-- 查父类，命中子类实例
SELECT * FROM Device;
SELECT * FROM Sensor;
```

## 4. 扩展玩法

```sql
-- 图遍历
GRAPH TRAVERSE FROM 'TemperatureSensor::T1' OUT LABEL 'connects_to' DEPTH 3;

-- 向量（需先建向量列/索引）
VECTOR SEARCH ON documents (embedding) QUERY [0.1, 0.2] TOP 10;
```

## 下一步

- [本体与 OWL](../03-概念/05-本体与%20OWL.md)
- [创建 Ontology](../04-用户指南/01-本体/02-创建%20Ontology.md)
- 示例：<https://github.com/jianzhuguo/ontodb/tree/main/examples>
