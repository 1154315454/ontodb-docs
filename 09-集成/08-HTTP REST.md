# HTTP REST

HTTP **默认不监听**。须 `--http <addr>` 或环境变量 `SERVER_HTTP`（常用 `0.0.0.0:7912` / `127.0.0.1:7912`）。`ONTODB_HTTP` / `ONTODB_HTTP_PORT` **不是**服务器 clap 变量（后者若出现在 Compose `.env`，仅作宿主机端口映射）。SDK（Python/JS/Java/Go/TS）与语义 API 均走此通道。路由定义见 `crates/onto-server/src/http.rs`。

## 核心端点

| 方法 | 路径 | 用途 |
|------|------|------|
| GET | `/api/health` `/api/health/ready` `/api/health/live` | 健康 / 探针 |
| GET | `/metrics` | Prometheus |
| GET | `/api/metrics` | JSON 指标 |
| POST | `/api/query` | OntoQL |
| POST | `/api/sparql` | SPARQL |
| POST | `/api/vector/search` | 向量检索 |
| POST | `/api/hybrid/query` | 混合检索 |
| GET | `/api/schema` | Schema |
| POST | `/api/backup` `/api/restore` `/api/flush` | 运维（见权限说明：ReadWrite 亦可调用） |
| POST | `/api/backup/incremental` | **企业版**；社区 403 |
| POST | `/api/batch` | **企业版**；社区 403 |
| POST | `/api/activate` | Living Data 激活（服务端需启用 value scorer；见 Living Data 章） |
| POST | `/api/semantic/*` | 社区：`trace`/`infer`/`path`/`explain`；企业：`similar`/`expand`/`gap`/`bridge`/`subgraph` |
| * | `/api/admin/*` | 密钥、用户、角色、授权 |
| GET | `/api/openapi.json` `/api/docs` | OpenAPI / Swagger |

另有事务、游标、导入导出、分片管理等路由——以 OpenAPI 为准。分片相关 API 的生产成熟度 **待核实**。

## 鉴权与限流

```bash
curl -s http://127.0.0.1:7912/api/query \
  -H 'Authorization: Bearer YOUR_KEY' \
  -H 'Content-Type: application/json' \
  -d '{"query":"SELECT * FROM Product LIMIT 5"}'
```

亦支持 `X-API-Key`。限流默认按 key（`RATE_LIMIT_RPM` / `RATE_LIMIT_BURST`）。

```bash
curl -s http://127.0.0.1:7912/api/vector/search \
  -H 'Authorization: Bearer YOUR_KEY' \
  -H 'Content-Type: application/json' \
  -d "{
    \"class\":\"Document\",
    \"column\":\"embedding\",
    \"query_vector\":[0.1,0.2],
    \"top_k\":3,
    \"filter\":\"category = 'database'\"
  }"
```

## 与其它入口对照

| 入口 | 用途 |
|------|------|
| HTTP（须 `--http`，常用 `:7912`） | 本页；应用与 SDK 主路径 |
| TCP CLI `:7913`（`--listen`） | `ontodb-cli -a host:port` |
| `--pgwire` / `--mysql` | 可选兼容协议 |

## 相关链接

- [查询概述](../04-用户指南/05-查询与搜索/00-概述.md)
- [RBAC 概述](../07-管理指南/12-RBAC%20概述.md)
- OpenAPI：`GET /api/openapi.json`
