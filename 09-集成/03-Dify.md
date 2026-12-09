# Dify

> **企业版端点提醒**：`ontodb_semantic_similar`（`/api/semantic/similar`）在默认 / 社区构建返回 **403**。社区工作流请用 query / vector / hybrid；企业版再加 similar。

**无官方 OntoDB 适配器或插件。** 通过 Dify「自定义工具 / OpenAPI」对接 HTTP 即可。权威端点以实例 `GET /api/openapi.json` 为准。

## 推荐封装工具

| 工具名 | 方法 | 路径 |
|--------|------|------|
| `ontodb_health` | GET | `/api/health` |
| `ontodb_query` | POST | `/api/query` |
| `ontodb_vector_search` | POST | `/api/vector/search` |
| `ontodb_hybrid` | POST | `/api/hybrid/query` |
| `ontodb_semantic_similar` | POST | `/api/semantic/similar`（**企业版**；社区 403） |

鉴权头：`Authorization: Bearer <KEY>` 或 `X-API-Key`。建议给 Dify 工作流使用 **ReadOnly** 或受限 ReadWrite 密钥，勿下发 Admin。

## 知识库策略

| 选项 | 做法 | 适用 |
|------|------|------|
| A | Dify 自带向量库存切片，OntoDB 只作结构化/图谱工具 | 快速试点 |
| B | 切片写入 OntoDB Class，Dify 检索工具只调向量/混合 API | 统一锚点、多模态与本体共用 |

选项 B 与多模态教程一致：同一实体可挂文本、向量与关系。

## 接入步骤

1. 确认 `curl http://host:7912/api/health` 正常。
2. 拉取 OpenAPI：`GET /api/openapi.json`，按 Dify 要求裁剪后导入。
3. 配置 Base URL（经 Nginx 则用 `https://…`）与 API Key。
4. 在对话流中绑定工具；用一条已知文档做召回冒烟。
5. 观察限流（`RATE_LIMIT_RPM` / `RATE_LIMIT_BURST`）与错误日志。

```bash
curl -s http://127.0.0.1:7912/api/vector/search \
  -H "Authorization: Bearer YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"class":"Document","column":"embedding","query_vector":[0.1,0.2],"top_k":3}'
```

## 验收

1. Dify 工具能打通 `ontodb_health`。
2. 向量检索返回已知文档。
3. 错误密钥得到 401/403，而不是空结果。
4. 限流触发时工作流有可读错误提示。

## 安全注意

- 工具描述中勿嵌入真实 Admin 密钥。
- 对 `ontodb_query` 做语句前缀白名单（仅 SELECT / VECTOR SEARCH）。
- 经 Nginx HTTPS 暴露时校验证书与 CORS。

工作流超时建议大于 OntoDB `timeout`，并在失败分支记录请求 id。


> 端口提醒：HTTP SDK/REST 用 **7912**（须 `--http` / `SERVER_HTTP`）；TCP CLI 用 **7913**（`--listen`）；`--pgwire` 可选且地址自定。

权威源码：<https://github.com/jianzhuguo/ontodb>。
部署与生产说明见 `deploy/PRODUCTION.md`。

## 相关链接

- [HTTP REST](08-HTTP%20REST.md) · [AI 提示词入口](../06-AI工具/08-AI%20提示词入口.md)
- 本地 OpenAPI：`GET http://localhost:7912/api/openapi.json`
