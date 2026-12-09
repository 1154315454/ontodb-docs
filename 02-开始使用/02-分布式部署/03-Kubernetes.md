# Kubernetes 部署

使用 `deploy/k8s/` 下的 YAML 逐步应用。

## 快速应用顺序

```bash
kubectl apply -f deploy/k8s/namespace.yaml
kubectl apply -f deploy/k8s/configmap.yaml
kubectl apply -f deploy/k8s/pvc.yaml
kubectl apply -f deploy/k8s/deployment.yaml
kubectl apply -f deploy/k8s/service.yaml
# 可选
kubectl apply -f deploy/k8s/servicemonitor.yaml
kubectl apply -f deploy/k8s/hpa.yaml
```

## 访问

集群内：

```bash
curl http://ontodb:7912/api/health
```

集群外：

```bash
kubectl port-forward svc/ontodb 7912:7912 7913:7913 -n ontodb
curl http://localhost:7912/api/health
```

## 监控

- 指标：`http://<pod>:7912/metrics`
- Grafana：导入 `deploy/k8s/grafana-dashboard.json`

## 相关链接

- 完整指南：<https://github.com/jianzhuguo/ontodb/blob/main/deploy/DEPLOYMENT.md>
- 管理指南： [../../07-管理指南/03-使用%20Kubernetes.md](../../07-管理指南/03-使用%20Kubernetes.md)
