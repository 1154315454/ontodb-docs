# 使用 Kubernetes

清单目录：`deploy/k8s/`。说明文档：<https://github.com/jianzhuguo/ontodb/blob/main/deploy/DEPLOYMENT.md>。要求 **Kubernetes 1.19+**；可选 Prometheus Operator、Grafana。

## 快速部署

```bash
kubectl apply -f deploy/k8s/namespace.yaml
kubectl apply -f deploy/k8s/configmap.yaml
kubectl apply -f deploy/k8s/pvc.yaml
kubectl apply -f deploy/k8s/deployment.yaml
kubectl apply -f deploy/k8s/service.yaml

# 可选
kubectl apply -f deploy/k8s/servicemonitor.yaml   # Prometheus Operator
kubectl apply -f deploy/k8s/hpa.yaml
# 或把 deploy/k8s/prometheus.yaml 并入自建 Prometheus
# Grafana：导入 deploy/k8s/grafana-dashboard.json
```

## 访问

集群内：

```bash
curl http://ontodb:7912/api/health
ontodb-cli --host ontodb --port 7913
```

集群外：

```bash
kubectl port-forward svc/ontodb 7912:7912 7913:7913 -n ontodb
curl http://localhost:7912/api/health
```

## Deployment 要点

`deployment.yaml`：

- `replicas: 1`，`strategy: Recreate`（有状态，避免多副本抢同一 PVC）  
- 容器参数：`--data-dir=/data/ontodb --http=0.0.0.0:7912 --listen=0.0.0.0:7913`  
- 资源默认：requests `100m/256Mi`，limits `1 CPU / 1Gi`  
- 探针与 Helm 一致（live / ready / health）  
- 镜像默认 `ontodb:latest` — 生产请改为固定 tag 与私有仓库  

## ConfigMap 环境变量

`configmap.yaml` 常用键：

| 变量 | 默认 | 含义 |
|------|------|------|
| `STORAGE_DATA_DIR` | `/data/ontodb` | 数据目录 |
| `STORAGE_MEMTABLE_SIZE` | `4194304` | MemTable 字节 |
| `STORAGE_BLOCK_SIZE` | `4096` | 块大小 |
| `STORAGE_NUM_LEVELS` | `7` | LSM 层数 |
| `STORAGE_COMPRESSION_LEVEL` | `3` | zstd |
| `SERVER_LISTEN` / `SERVER_HTTP` | `0.0.0.0:7913` / `:7912` | 监听 |
| `RATE_LIMIT_RPM` / `BURST` | `60` / `10` | 限流 |

鉴权、CDC、Raft、TLS 等可追加到 ConfigMap/Secret（对应 `AUTH_*`、`CDC_*`、`RAFT_*`、`TLS_*`）。

## 监控与备份

- 指标：`GET http://ontodb:7912/metrics`  
- 关键指标：`ontodb_queries_total`、`ontodb_query_duration_seconds`、连接数、`ontodb_sstable_count`、`ontodb_storage_entries`  
- 备份：`POST /api/backup`；或 `kubectl create job ... --from=cronjob/ontodb-backup`（若已创建 CronJob）  

## 排障

```bash
kubectl logs -f deployment/ontodb -n ontodb
kubectl describe pod -l app.kubernetes.io/name=ontodb -n ontodb
kubectl exec -it deployment/ontodb -n ontodb -- curl http://localhost:7912/api/health
kubectl exec -it deployment/ontodb -n ontodb -- ls -la /data/ontodb
```

## 相关链接

- [使用 Helm](02-使用%20Helm.md) · [分配资源](04-分配资源.md) · [生产检查清单](18-生产部署检查清单.md)
