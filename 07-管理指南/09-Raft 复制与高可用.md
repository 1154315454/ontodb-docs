# Raft 复制与高可用

> **未接线 / 私有依赖（重要）**：公开仓库**没有**可用的 `onto-raft` 实现（根 `Cargo.toml` 标注 Enterprise-only / private，目录不在社区树）。这不是「stub 占位可编译」叙事——社区公开树无法按多节点 Raft 落地。下列参数仅在链接真实私有实现的发行版上有意义。

README 声明：Raft 复制 + 分片扩展；持久化日志、集群白名单、配置同步（crate `onto-raft`）。

## 社区树现状（重要）

| 事实 | 说明 |
|------|------|
| `crates/onto-raft` | **公开树缺失**（私有 / 企业依赖，非可运行 stub） |
| Cargo feature | `raft = ["dep:onto-raft"]` |
| Helm | `replicaCount: 1`，注释：*until Raft consensus is functional* |
| K8s Deployment | `replicas: 1` + `Recreate`，单 PVC；HPA `maxReplicas: 1` |

**结论**：公开社区构建默认按**单副本有状态服务**运维。启用前勿把 `replicaCount`/`HPA` 调到大于 1。

## 已声明的服务器参数

| Flag | 环境变量 | 含义 |
|------|----------|------|
| `--raft-node-id` | `RAFT_NODE_ID` | 节点 ID（`u64`） |
| `--raft-listen` | `RAFT_LISTEN` | 节点间通信监听地址 |
| `--raft-peers` | `RAFT_PEERS` | 对等节点，格式 `id=addr,id=addr` |

示例（**仅在确认二进制已链接真实 Raft 实现后**使用）：

```bash
ontodb-server \
  --data-dir /data/ontodb \
  --http 0.0.0.0:7912 \
  --listen 0.0.0.0:7913 \
  --raft-node-id 1 \
  --raft-listen 0.0.0.0:7950 \
  --raft-peers "1=10.0.0.1:7950,2=10.0.0.2:7950,3=10.0.0.3:7950"
```

## 单节点高可用替代

在 Raft 未就绪时：

1. **主机/AZ 级**：系统盘与数据盘快照 + 定时 `POST /api/backup`（见备份章节）。
2. **Compose**：Nginx TLS + 健康检查 + Prometheus/Grafana（PRODUCTION.md）。
3. **K8s**：PVC + 备份 Job；故障时 Recreate 拉起同一卷。
4. **RPO/RTO**：用备份频率与演练恢复定义，而非假设同步副本。

## 与分片关系

分片配置 JSON/API 中出现 `raft_group`、`replicas` 字段（feature `sharding`）。完整 HA = Raft 副本 × 分片拓扑；两块在社区 stub 阶段都应谨慎承诺。

## 相关链接

- [分片与扩展](08-分片与扩展.md) · [升级 OntoDB](10-升级%20OntoDB.md) · [备份概述](../08-工具/02-备份/01-备份概述.md)
