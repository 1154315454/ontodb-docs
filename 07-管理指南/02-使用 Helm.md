# 使用 Helm

Chart 路径：`deploy/helm/ontodb`（<https://github.com/jianzhuguo/ontodb/tree/main/deploy/helm/ontodb>）。`Chart.yaml`：`appVersion` 默认 `latest`，描述为本体语义多模数据库。

## 安装

```bash
git clone https://github.com/jianzhuguo/ontodb.git
cd ontodb

helm upgrade --install ontodb ./deploy/helm/ontodb \
  --namespace ontodb --create-namespace \
  -f my-values.yaml

# 默认 ClusterIP 时本地访问
kubectl port-forward -n ontodb svc/ontodb 7912:7912 7913:7913
curl http://127.0.0.1:7912/api/health
```

安装后 NOTES 会打印健康检查与 TCP `:7913` 说明。

## 关键 values

摘自 `values.yaml`：

| 键 | 默认 / 说明 |
|----|-------------|
| `replicaCount` | **`1`** — 注释明确：*keep at 1 until Raft consensus is functional* |
| `image.repository` / `tag` | `ontodb` / Chart appVersion |
| `service.http.port` / `tcp.port` | `7912` / `7913` |
| `ingress.enabled` | `false`；可配 hosts/tls |
| `persistence.enabled` / `size` | `true` / `10Gi`，`ReadWriteOnce` |
| `config.storageMemtableSize` | `"4194304"`（4MB） |
| `config.storageCompressionLevel` | `"3"` |
| `config.rateLimitRpm` / `Burst` | `60` / `10` |
| `resources.requests` | cpu `100m`，memory `256Mi` |
| `resources.limits` | cpu `1`，memory `1Gi` |
| `autoscaling.enabled` | `false`；且 `maxReplicas: 1`（与 Raft 未就绪一致） |
| `monitoring.serviceMonitor.enabled` | `false` |
| 探针 | live `/api/health/live`，ready `/api/health/ready`，startup `/api/health` |

Pod 注解默认开启 Prometheus 抓取：`prometheus.io/port=7912`，`path=/metrics`。

## 示例 my-values.yaml

```yaml
replicaCount: 1
image:
  repository: your-registry/ontodb
  tag: "0.6.2"
persistence:
  size: 50Gi
  storageClassName: fast-ssd
resources:
  requests:
    cpu: "500m"
    memory: 1Gi
  limits:
    cpu: "2"
    memory: 4Gi
config:
  storageMemtableSize: "16777216"
  rateLimitRpm: "300"
ingress:
  enabled: true
  className: nginx
  hosts:
    - host: ontodb.example.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: ontodb-tls
      hosts:
        - ontodb.example.com
monitoring:
  serviceMonitor:
    enabled: true
```

通过 `extraEnv` 注入 `AUTH_*`、`CDC_*`、`TLS_*` 等（见服务器 flag / 环境变量）。

## 相关清单

- 原始 YAML 清单（非 Helm）：[使用 Kubernetes](03-使用%20Kubernetes.md)  
- 单机 Compose：[使用 Docker](01-使用%20Docker.md)  
- Raft 未就绪前勿水平扩副本：[Raft 复制与高可用](09-Raft%20复制与高可用.md)

## 相关链接

- DEPLOYMENT：<https://github.com/jianzhuguo/ontodb/blob/main/deploy/DEPLOYMENT.md>
