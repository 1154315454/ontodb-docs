# 升级 OntoDB

公开仓库未提供独立的长篇「跨大版本迁移」手册；以下流程按生产部署常识 + `deploy/PRODUCTION.md` / K8s 清单整理。执行前在**目标版本 Release Notes**核对破坏性变更。

## 升级前

1. 阅读版本说明（如仓库内 `RELEASE_NOTES_*.md`）。
2. **完整备份**：`POST /api/backup` 或 Compose `docker compose run --rm backup`；保留 `manifest.json`。
3. 记录当前镜像 tag、Chart `appVersion`、ConfigMap/`.env`、`api_keys.json`。
4. 在预发用**生产备份副本**演练恢复：OntoQL `RESTORE FROM '...'` 或 `POST /api/restore`（**无** `ontodb-server --restore-from`）。
5. 确认客户端 SDK / OntoQL 兼容性（语义 API、索引 DDL）。

## Docker Compose

```bash
cd ontodb
git fetch && git checkout <tag>   # 或拉取新镜像 tag
docker compose pull
# 再次备份
docker compose run --rm backup
docker compose up -d
curl -k https://localhost/api/health
# 冒烟：query / vector search / 鉴权
```

回滚：切回旧镜像 tag + 如有必要从备份 `restore`（先 `docker compose stop ontodb`）。

## Kubernetes / Helm

```bash
# 清单模式：改 deployment 镜像 tag 后
kubectl apply -f deploy/k8s/deployment.yaml
kubectl rollout status deployment/ontodb -n ontodb

# Helm
helm upgrade ontodb ./deploy/helm/ontodb -n ontodb -f my-values.yaml \
  --set image.tag=<new-tag>
```

策略为 `Recreate` 时会有短暂停服窗口——纳入变更窗口。升级后检查 PVC 数据完好与探针通过。

## 配置迁移注意

| 项 | 注意 |
|----|------|
| API Key 文件格式 | 对照新版 `config/api_keys.example.json` |
| 环境变量改名 | 对照新版 `--help` |
| 默认限流 / memtable | 新版本默认值可能变化，显式钉死生产值 |
| feature（raft/sharding/enterprise） | 确认镜像编译 feature 集合 |
| 前端 / OpenAPI | 管理 UI 与 `/api/openapi.json` 是否同步 |

## 数据目录兼容性

**待核实**：LSM / 索引文件跨小版本是否保证原地兼容。若 Release Notes 要求「必须经 backup/restore」，禁止只换二进制挂旧目录。

## 相关链接

- [生产检查清单](18-生产部署检查清单.md) · [备份概述](../08-工具/02-备份/01-备份概述.md)
- 产品仓库：<https://github.com/jianzhuguo/ontodb>
