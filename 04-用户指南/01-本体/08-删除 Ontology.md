# 删除 Ontology

```sql
DROP ONTOLOGY shop;
```

HTTP 示例：

```bash
curl -s http://127.0.0.1:7912/api/query \
  -H 'Authorization: Bearer ADMIN_KEY' \
  -H 'Content-Type: application/json' \
  -d '{"query":"DROP ONTOLOGY shop"}'
```

需 Admin / 相应 DDL 权限。无认证模式仅适合演示。

## 删除前检查清单

1. 是否仍有业务流量与 SDK 硬编码类名
2. 图边、向量、三元组是否需要先清理或迁移
3. RBAC `GRANT`、联邦映射、监控面板是否引用
4. 是否已备份（`/api/backup` 或数据目录快照）
5. Living Data / CDC 下游是否仍订阅该类变更（CDC 行为细节 **待核实**）
6. ExecOnt 过程 / 事件是否引用即将删除的类

`DROP` 后 `SHOW CLASSES` 不应再列出该类（执行器会刷新行数 / discovery 缓存）。若仍出现，重启或检查是否连错命名空间。

## 建议流程

| 步骤 | 动作 |
|------|------|
| 1 | 影子命名空间演练 DDL + 抽样查询 |
| 2 | 停写或切只读 |
| 3 | 备份 |
| 4 | `DROP ONTOLOGY` |
| 5 | `SHOW CLASSES` + 健康检查确认 |

> 生产建议：先在影子命名空间演练，再切流量删除。误删恢复依赖备份，而不是「回收站」。

## 误删恢复

| 手段 | 说明 |
|------|------|
| 数据目录快照 | 停写后按备份文档还原 |
| `/api/backup` | 定期全量 / 增量 |
| 影子 NS | 删除前演练，降低风险 |

没有回收站：`DROP` 后依赖备份，不依赖「撤销 DDL」。

## 最小复现模板

```bash
curl -s http://127.0.0.1:7912/api/health
curl -s http://127.0.0.1:7912/api/query   -H 'Content-Type: application/json'   -d '{"query":"SHOW CLASSES"}'
```

生产启用 `--auth` 后为请求加 Bearer / API Key。TCP CLI：`ontodb-cli --host 127.0.0.1 --port 7913`。

## 相关链接

- [创建 Ontology](02-创建%20Ontology.md) · [修改 Ontology](04-修改%20Ontology.md)
- [备份概述](../../08-工具/01-备份/01-备份概述.md)
- [关于本系列](01-关于本系列%20Ontology.md)
