# Prometheus

OntoDB 以 Prometheus 格式暴露 `GET /metrics`。仓库提供示例抓取配置。

## 单机抓取

参考 <https://github.com/jianzhuguo/ontodb/blob/main/monitoring/prometheus.yml>：

```yaml
scrape_configs:
  - job_name: 'ontodb'
    metrics_path: '/metrics'
    static_configs:
      - targets: ['localhost:7912']
        labels:
          instance: 'ontodb-01'
    scrape_timeout: 10s
```

可选：另建 job 抓 `/api/health`（注意 health 不是标准 metrics 文本时，需确认 scrape 兼容性）。

## Kubernetes

- Prometheus Operator：`deploy/k8s/servicemonitor.yaml`（path `/metrics`）
- 独立 Prometheus：拷贝 `deploy/k8s/prometheus.yaml`
- Pod 注解常见：`prometheus.io/path: "/metrics"`

见 <https://github.com/jianzhuguo/ontodb/blob/main/deploy/DEPLOYMENT.md>。

## 查询示例

```bash
curl 'http://localhost:9090/api/v1/query?query=ontodb_queries_total'
```

关注：`ontodb_query_duration_seconds`、`ontodb_rate_limited_total`、`ontodb_auth_attempts_total`、`ontodb_compactions_total`。

## 鉴权注意

若全局强制 API Key，确认 `/metrics` 是否在放行列表（实现里常见与 `/api/health` 一并特殊处理）。生产可用网络策略限制仅 Prometheus 网段访问。

## 相关链接

- [监控概述](../07-监控概述.md) · [Grafana](02-Grafana.md)
