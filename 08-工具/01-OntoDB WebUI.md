# OntoDB WebUI

OntoDB 附带基于 **Vite + React** 的管理前端，源码在产品仓库 `frontend/`。构建产物可与 `ontodb-server` 同机或反向代理部署，用于浏览本体、执行查询与运维可视化。

## 定位

| 能力面 | 说明 |
|--------|------|
| 查询与浏览 | 对 HTTP `:7912` 发 OntoQL / 查看结果 |
| 管理辅助 | 配合开启 `--auth` 后的管理面（密钥、健康、指标） |
| 可视化 | 图 / 本体结构等（以当前前端实现为准） |

WebUI **不是**独立写入引擎；所有变更仍经服务器鉴权与写入闸门。

## 本地开发（概念步骤）

```bash
cd frontend
# 按 package.json 安装依赖并启动开发服务器
npm install
npm run dev
```

将 API 基址指向本地 OntoDB，例如 `http://127.0.0.1:7912`。生产构建：

```bash
npm run build
# 将 dist/ 挂到静态托管或由服务器静态目录提供
```

具体脚本名、代理配置以 `frontend/package.json` 与该目录 README 为准：  
<https://github.com/jianzhuguo/ontodb/tree/main/frontend>

## 与协议口的关系

- 浏览器侧通常只打 **HTTP API**（`:7912`）。  
- **TCP CLI（`--listen`，默认 7913）**、**PG wire（`--pgwire`）**、**MySQL wire（`--mysql`）** 面向 CLI/驱动，不替代 WebUI。  

## 安全注意

1. 公网暴露前必须 `--auth`，并限制 CORS（`CORS_ORIGINS`）。  
2. 勿在前端硬编码 Admin Key；用短期令牌或反向代理注入。  
3. 演示环境与生产环境分离数据目录。

## 相关链接

- [HTTP REST](../09-集成/08-HTTP%20REST.md) · [CLI 概述](03-CLI%20概述.md)
- 产品仓库：<https://github.com/jianzhuguo/ontodb>
- README：<https://github.com/jianzhuguo/ontodb/blob/main/README.zh.md>
