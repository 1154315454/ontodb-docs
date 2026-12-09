# Helm 图表

Chart 位于 `deploy/helm/ontodb/`。`values.yaml` 注明：`replicaCount` 默认 **1**，并警告在 Raft 共识可用前保持单副本（Raft 细节 **待核实**）。

## 安装

```bash
git clone https://github.com/jianzhuguo/ontodb.git
cd ontodb
helm upgrade --install ontodb ./deploy/helm/ontodb \
  --namespace ontodb --create-namespace
```

按需编辑 `values.yaml`：镜像、资源、持久卷、Ingress、ServiceMonitor 等。

## 端口（与二进制一致）

Deployment 模板显式传入：

```text
--http=0.0.0.0:<service.http.port>    # 默认 7912
--listen=0.0.0.0:<service.tcp.port>   # 默认 7913 = TCP CLI
```

| Service | 默认端口 | 含义 |
|---------|----------|------|
| `service.http.port` | 7912 | HTTP API / `/metrics` |
| `service.tcp.port` | 7913 | **TCP CLI**（`--listen`） |

Chart **不会**自动加 `--pgwire`；需要 PG 协议时自行改 args / 额外容器端口。

## 常用 values 关注点

```yaml
replicaCount: 1   # Raft 未就绪前勿盲目水平扩展

podAnnotations:
  prometheus.io/scrape: "true"
  prometheus.io/port: "7912"
  prometheus.io/path: "/metrics"

persistence:
  enabled: true
  size: 10Gi

ingress:
  enabled: false
  hosts:
    - host: ontodb.local
```

- PVC 大小与 StorageClass（生产建议 SSD）  
- `serviceMonitor.enabled`（需 Prometheus Operator）  
- 探针走 HTTP `/api/health`  

## 验收

```bash
kubectl -n ontodb port-forward svc/ontodb 7912:7912 7913:7913
curl -f http://127.0.0.1:7912/api/health
ontodb-cli --host 127.0.0.1 --port 7913 -q "SHOW CLASSES"
```

## 卸载

```bash
helm uninstall ontodb -n ontodb
```

## 相关链接

- Chart：<https://github.com/jianzhuguo/ontodb/tree/main/deploy/helm/ontodb>
- 裸 Manifest：[03-Kubernetes.md](03-Kubernetes.md)
- [PRODUCTION.md](https://github.com/jianzhuguo/ontodb/blob/main/deploy/PRODUCTION.md)
