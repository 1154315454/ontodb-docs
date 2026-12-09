# OntoDB 限制

本文汇总使用 OntoDB 时需要知晓的边界与约束，便于架构选型。条目随版本演进，以源码与发布说明为准；不确定处标「待核实」。

## 产品边界

| 边界 | 说明 |
|------|------|
| ExecOnt 不是工作流引擎 | 建模与记账执行语义，不调度 / 不驱动执行；控制环留在机器人 / PLC 等侧 |
| 高频原始传感流 | 不建议整条塞进本体推理路径；进入本体面的应是事件化后的语义事实 |
| 向量索引形态 | 主推 HNSW 与二进制指纹路径；不要按 Milvus 全套 IVF/GPU 索引矩阵理解 |
| 一致性模型 | 提供 MVCC 快照隔离与 OWL **逻辑一致性**闸门，不是可调「Strong / Bounded / Session」向量库一致性级别 API |
| OWL 覆盖面 | 以 **OWL 2 RL** 规则集为准，并非完整 OWL 2 DL 任意表达 |

## 部署与运维

- **端口语义（以二进制为准）**：
  - HTTP：`--http`，常见 `0.0.0.0:7912`
  - TCP CLI：`--listen` / `SERVER_LISTEN`，**默认 `127.0.0.1:7913`**（供 `ontodb-cli`）
  - PostgreSQL wire：`--pgwire` / `PGWIRE_LISTEN`，**可选，无默认绑定**
  - MySQL wire：`--mysql`，可选
- `docker-compose.yml` 注释若把 7913 标成「PostgreSQL Wire」，与 clap 默认「7913 = `--listen` TCP」不一致——**以实际进程参数为准**
- K8s / Helm 清单面向单 Deployment + PVC 的常见形态；大规模多租户分片需按 `config/sharding` 与集群文档规划（分片运维细节 **待核实**）
- 无认证模式仅适合内网演示 / 调试；生产务必启用 `--auth`（API Key 或完整 RBAC）
- Raft / 多节点：源码存在 `--raft-*` 相关参数，生产拓扑与故障切换以 `deploy/` 与发布说明为准（**待核实**）

## 推理与查询

- OWL 覆盖：子类、等价、传递、对称、逆属性、子属性等；ExecOnt 另有 StateReach
- 推理有事实数预算、循环检测等安全阀，极端本体可能导致预算耗尽（需调参或拆分）
- 联邦查询依赖外部源映射为命名空间——连接性与一致性受外部系统约束
- Wire 协议开启后语法仍是 **OntoQL 子集**，不是完整 PostgreSQL / MySQL 方言

## SDK 与生态

- LangChain 等 AI 集成以 Python SDK 适配器为主（如 `OntoDBVectorStore`）
- 部分集成文档页描述「协议级可对接」能力；若仓库暂无官方 connector，文中会标明待核实 / 社区集成
- CDC 任务管理 / 监控：文档有章节，与源码 `cdc` 模块对齐程度以实机验证为准（**待核实**）

## 许可

开源与商业许可条款见产品仓库：

- <https://github.com/jianzhuguo/ontodb/blob/main/LICENSE>
- <https://github.com/jianzhuguo/ontodb/blob/main/LICENSE.COMMERCIAL>

## 选型检查清单（简）

1. 是否真的需要同库推理 + 向量 + 图，而不是「只用 SQL」？
2. 本体能否落在 OWL 2 RL 子集内？
3. 向量是否只需 HNSW/指纹，而非完整 Milvus 索引矩阵？
4. 生产是否已规划 `--auth`、备份与监控？
5. CDC / Raft / 分片若列为依赖，是否已做实机验收（待核实项）？

任一项「否」时，先读比较页与本页边界，再决定是否引入 OntoDB 作为系统中枢。

## 交叉引用

- 本主题用户操作见相邻「用户指南」同名章节
- 端口语义：HTTP `7912`；TCP CLI `--listen`（默认 `127.0.0.1:7913`）；PG wire 需 `--pgwire`
- 权威：https://github.com/jianzhuguo/ontodb · README.zh.md
- 未知项（CDC / Raft / 分片 / DEFAULT）见 [OntoDB 限制](04-OntoDB%20限制.md) 或站点限制页

## 相关链接

- [路线图](02-路线图.md) · [比较](03-比较.md)
- [系统配置](../03-概念/02-系统配置/01-系统配置.md)
- [PostgreSQL 协议](../09-集成/06-PostgreSQL%20协议.md)
