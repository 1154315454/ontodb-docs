# OntoQL 基础

OntoQL 是 OntoDB 的统一查询语言：SQL 形关系子句 + 向量 / 图 / 推理 / 备份等扩展关键字。解析与 AST 定义在 `crates/onto-query/src/parser.rs`。

## 语句骨架

```text
SELECT [DISTINCT] <cols|*>
FROM <class> [AS <alias>]
[JOIN ... ON ...]
[WHERE <filter>]
[GROUP BY ...]
[HAVING <filter>]
[ORDER BY col [ASC|DESC], ...]
[LIMIT n [OFFSET m]]
```

其它常用族：

| 族 | 关键字 |
|----|--------|
| DML | `INSERT` / `UPDATE` / `DELETE` / `UPSERT`（`ON CONFLICT DO UPDATE`） |
| DDL | `CREATE CLASS` / `CREATE INDEX` / `CREATE NGRAM INDEX` / `CREATE VECTOR INDEX` |
| 图 | `GRAPH TRAVERSE` / `GRAPH MATCH` / `GRAPH SHORTEST PATH` / `GRAPH ANALYZE` |
| 向量 | `VECTOR SEARCH` / 普通 `INSERT` 写向量列 |
| 推理 | `INFER` / `EXPLAIN REASONING` |
| 元数据 | `SHOW CLASSES` / `DESCRIBE` / `SHOW GRANTS` / `ANALYZE` |
| 运维 | `BACKUP TO` / `RESTORE FROM` / `FLUSH` / `VACUUM TABLE` |

## SELECT 要点

```sql
SELECT DISTINCT category, COUNT(*) AS cnt
FROM Product
WHERE price BETWEEN 10 AND 100 AND name LIKE 'i%'
GROUP BY category
HAVING cnt > 5
ORDER BY cnt DESC
LIMIT 50 OFFSET 0;
```

- `FROM` 对象是**类（Class）**，不是传统「表」；命名空间下裸类名会点前缀隔离。
- `JOIN`：`INNER` / `LEFT` / `RIGHT` / `FULL`（及 `OUTER` 写法），`ON left = right`。
- 过滤表达式支持比较、`AND`/`OR`/`NOT`、`LIKE`/`NOT LIKE`、`BETWEEN`、`IN`、`EXISTS`、`IS NULL`。

## EXPLAIN

```sql
EXPLAIN SELECT * FROM Product WHERE price > 100;
EXPLAIN REASONING SELECT * FROM Device;
```

- `EXPLAIN`：执行计划（不跑业务结果）。
- `EXPLAIN REASONING`：本体推导链（子类 / 传递等）。
- 另有 `EXPLAIN ANALYZE` 解析入口（以当前版本执行为准）。

## MATCH（类模式）

```sql
MATCH (p: Product) WHERE p.price > 100 RETURN p.id, p.name;
```

与 `GRAPH MATCH`（边模式）不同：前者按本体类筛选实例。

## 写入

```sql
INSERT INTO Product (id, name, price) VALUES ('p1', 'Widget', 19.9);
UPDATE Product SET price = 21.0 WHERE id = 'p1';
DELETE FROM Product WHERE id = 'p1';
```

`UPDATE` 的 `SET` 右侧支持字面量或**列引用**（`SET synonym = synonyms`）；函数表达式 RHS 会被解析器拒绝。

## 实践建议

1. 先 `DESCRIBE Class` / `SHOW CLASSES` 确认 schema。
2. 慢查询加 `EXPLAIN`；推理路径用 `EXPLAIN REASONING`。
3. 向量 / 图 / 联邦用专用子句，不要硬塞进伪 SQL。
4. 生产经 HTTP 时带 `Authorization: Bearer` 或 `X-API-Key`。

## 相关链接

- [关系查询](03-关系查询.md) · [过滤搜索](06-过滤搜索.md) · [INFER 子句](12-INFER%20子句.md)
- 解析器源码：<https://github.com/jianzhuguo/ontodb/blob/main/crates/onto-query/src/parser.rs>
