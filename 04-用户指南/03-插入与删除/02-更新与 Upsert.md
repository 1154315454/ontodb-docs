# 更新与 Upsert

更新同样经过写路径闸门；非法状态、REQUIRED 缺失或 ExecOnt guard 失败会被拒。

## UPDATE

```sql
UPDATE Sensor SET temperature = 37.2 WHERE id = 'T1';
```

HTTP：

```bash
curl -s http://127.0.0.1:7912/api/query \
  -H 'Authorization: Bearer YOUR_KEY' \
  -H 'Content-Type: application/json' \
  -d '{"query":"UPDATE Sensor SET temperature = 37.2 WHERE id = '\''T1'\''"}'
```

```python
db.execute("UPDATE Sensor SET temperature = 37.2 WHERE id = 'T1'")
```

API Key 的 ReadWrite / Admin 档允许 `UPDATE`；只读角色不可写。

## Upsert

解析器支持 `ON CONFLICT` 形态的 Upsert 路径（见 `crates/onto-query/src/parser.rs` 相关分支）。精确语法以当前版本与测试用例为准；也可用「先查后插/更」在应用层保证幂等。

```sql
-- 形态示意：以目标版本解析器 / 测试为准
-- INSERT INTO Sensor (...) VALUES (...) ON CONFLICT ... DO UPDATE SET ...
```

## 注意

1. 更新带向量的对象后，确认向量列是否需同步 `VECTOR INSERT` / 专用更新。  
2. 大量更新后可对向量索引 `COMPACT VECTOR INDEX`。  
3. REQUIRED / OWL / guard 仍在写路径生效。  
4. Living Data 场景下，更新访问可能影响价值分（若已启用 `value_scorer_enabled`）。  
5. 属性 `DEFAULT` 在 UPDATE 省略列时的行为：**待核实**。  

```sql
COMPACT VECTOR INDEX ON Document (embedding);
```

## 验收

1. ReadOnly 密钥无法 UPDATE。  
2. 违反 REQUIRED / OWL 的 UPDATE 被拒。  
3. 向量列更新后检索结果反映新向量（或已 compact）。  
4. Upsert 语法以目标版本测试用例为准，勿抄过期博客。

并发更新同一 pk 时以服务器事务语义为准；应用层可用版本列做乐观锁（自行建模）。


> 端口提醒：HTTP SDK/REST 用 **7912**；TCP CLI 用 **7913**（`--listen`）；`--pgwire` 可选且地址自定。

权威源码：<https://github.com/jianzhuguo/ontodb>。
部署与生产说明见 `deploy/PRODUCTION.md`。

## 相关链接

- [插入数据](01-插入数据.md) · [删除数据](03-删除数据.md)
- [写入校验与门控](04-写入校验与门控.md)
- [压缩与维护](../04-索引/07-压缩与维护.md)
