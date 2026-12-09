# 查看 Ontology

用发现类语句确认当前命名空间下的 Class / Property，便于调试闸门错误、对齐 SDK 字段名，以及检查类层次是否按预期展开。

## 常用语句

```sql
SHOW CLASSES;
SHOW TABLES;          -- 与 SHOW CLASSES 等价路径（解析器支持）
DESCRIBE Product;
DESC Product;         -- 简写
SHOW COLUMNS FROM Product;
SELECT * FROM Product LIMIT 1;
```

`SHOW PROPERTIES` 是否在当前版本可用，以实机返回为准；若不可用，优先 `DESCRIBE <class>`。

HTTP：将语句 POST 到 `http://127.0.0.1:7912/api/query`。开启 `--auth` 后带上 Bearer / API Key。

```bash
curl -s http://127.0.0.1:7912/api/query \
  -H 'Content-Type: application/json' \
  -d '{"query":"SHOW CLASSES"}'
```

## 查看时关注什么

1. **类层次**：查父类是否含子类实例（`SELECT * FROM Device`）。
2. **REQUIRED / RANGE**：是否与写入载荷一致（STRING / INT64 / BOOL / …）。
3. **索引**：向量列、NGRAM、标量索引是否已创建。
4. **RBAC**：`SHOW GRANTS` 是否覆盖目标 Class（启用认证时）。
5. **命名空间**：是否连错 NS（见 [命名空间](../01-命名空间.md)）。
6. **行数缓存**：`DROP` 后若仍列出死类，检查执行器是否刷新了 discovery 缓存（源码有相关路径）。

## 与 WebUI

OntoDB WebUI（`frontend/`）可浏览类与样本；CLI / HTTP 适合脚本化校验。TCP CLI 走 `--listen`（默认 7913），不是 `--pgwire`。

## 冒烟脚本

```bash
ontodb-cli -q "SHOW CLASSES"
ontodb-cli -q "DESCRIBE Product"
ontodb-cli -q "SELECT * FROM Product LIMIT 1"
```

闸门报错时对照 `DESCRIBE` 的 RANGE/REQUIRED 与载荷字段名（大小写敏感以实现为准）。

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
- 未知项（CDC / Raft / 分片 / DEFAULT）见 [OntoDB 限制](../../01-关于/04-OntoDB%20限制.md) 或站点限制页

## 相关链接

- [创建 Ontology](02-创建%20Ontology.md) · [管理 Class](05-管理%20Class.md)
- [修改 Ontology](04-修改%20Ontology.md)
- 解析器：`crates/onto-query/src/parser.rs`（SHOW / DESCRIBE）
