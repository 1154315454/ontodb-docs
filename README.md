# OntoDB 中文文档

[OntoDB](https://github.com/jianzhuguo/ontodb) 官方中文文档仓库。

OntoDB 是全球首个将 **OWL 推理引擎嵌入数据库内核** 的多模态语义数据库：12 种数据类型统一存储，OntoQL 一语法覆盖关系 / 图 / 向量 / 推理。

> 当前文档以目录骨架为主，正文持续补充中。完整导航见 [目录.md](目录.md)。

---

## 快速入口

| 你想… | 去这里 |
|------|--------|
| 了解 OntoDB 是什么 | [01-关于](01-关于/01-什么是%20OntoDB.md) |
| 5 分钟跑起来 | [02-开始使用 / 快速入门](02-开始使用/01-快速入门.md) |
| 搞清架构与核心概念 | [03-概念](03-概念/01-架构/01-概述.md) |
| 查 Ontology / 查询 / 语义 API | [04-用户指南](04-用户指南/01-命名空间.md) |
| 部署、监控、权限 | [07-管理指南](07-管理指南/01-使用%20Docker.md) |
| 做 RAG / 知识图谱示例 | [10-教程](10-教程/01-概述.md) |

---

## 文档结构

```text
ontodb-docs/
├── 01-关于/          # 产品介绍、路线图、对比
├── 02-开始使用/      # 安装、部署、SDK、入门实战
├── 03-概念/          # 架构、本体、OntoQL、Living Data…
├── 04-用户指南/      # Ontology、数据类型、查询、语义 API
├── 05-数据导入/      # 批量导入与本体导入
├── 06-AI工具/        # RAG、搜索模式、AI 代理
├── 07-管理指南/      # Docker / K8s / 监控 / RBAC
├── 08-工具/          # WebUI、备份、CDC、CLI
├── 09-集成/          # LangChain、协议与生态
├── 10-教程/          # 场景化教程
└── 目录.md           # 全量目录索引
```

---

## 相关仓库

| 仓库 | 说明 |
|------|------|
| [jianzhuguo/ontodb](https://github.com/jianzhuguo/ontodb) | 产品源码、SDK、部署清单 |
| 本仓库 | 中文文档 |

产品侧部署与运维原始材料也可参考源码中的：

- [`deploy/DEPLOYMENT.md`](https://github.com/jianzhuguo/ontodb/blob/main/deploy/DEPLOYMENT.md) — Kubernetes 部署
- [`deploy/PRODUCTION.md`](https://github.com/jianzhuguo/ontodb/blob/main/deploy/PRODUCTION.md) — 生产环境说明
- [`README.zh.md`](https://github.com/jianzhuguo/ontodb/blob/main/README.zh.md) — 产品中文 README

---

## 贡献

欢迎通过 Issue / PR 补充文档、修正错漏或完善示例。新增页面请保持与现有编号目录一致，并同步更新 [目录.md](目录.md)。

## License

文档版权与产品仓库保持一致，详见 [jianzhuguo/ontodb](https://github.com/jianzhuguo/ontodb)。
