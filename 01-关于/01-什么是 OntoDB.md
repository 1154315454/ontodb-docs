# 什么是 OntoDB

OntoDB 是全球首个将 **OWL 推理引擎嵌入数据库内核** 的多模态语义数据库。

它在单一引擎中统一存储 **12 种数据类型**（键值、文档、文本、多媒体、结构化记录、图、向量、时序、空间、语义三元组、流、事件），一次 `INSERT` 走完 **7 步写入联动**，写入即语义就绪；查询侧用 **OntoQL** 覆盖关系 / 图 / 向量 / 推理，并兼容 **SPARQL / RDF**。

> 一句话：别的数据库存数据，OntoDB 让数据可理解、可推理、可校验。

## 解决什么问题

传统团队往往把关系数据放在 MySQL/PostgreSQL、图谱在 Neo4j、向量在 Milvus、时序在 InfluxDB、推理在 Jena——查一个问题要跨多套系统，写入后还要 ETL，分类知识硬编码在应用里。

OntoDB 用一套引擎覆盖这些能力：

| 维度 | 传统方案 | OntoDB |
|------|----------|--------|
| 架构 | 多系统拼装 | 1 个系统，12 种数据类型统一存储 |
| 语义 | 写后 ETL | 写入即语义就绪（微秒级） |
| 推理 | 外挂引擎 | OWL 推理内嵌数据库 |
| 查询 | SQL + Cypher + SPARQL + 专用 API | OntoQL 统一语法 |
| 元数据 | 只描述表结构 | 本体即元数据，可推理 |
| 多租户 | 应用层 `tenant_id` | 命名空间作用域隔离 |
| 部署 | 多套运维 | 边缘三级到云端统一架构 |

## 核心能力一览

- **语义元数据**：`CREATE ONTOLOGY` 定义类 / 属性 / 继承 / OWL 约束；`subClassOf` 查询自动展开子类
- **向量与知识一体**：HNSW + 二进制指纹（Tanimoto / Hamming），可与 SQL / 图 / 推理同计划
- **语义 API**：`/api/semantic/*` 九个端点（similar / trace / infer / expand / path / gap / bridge / subgraph / explain）
- **ExecOnt**：过程、状态、迁移、事件成为一等本体公民（建模与记账，不调度）
- **Living Data**：按访问价值衰减与分层，而非固定 TTL
- **协议面**：HTTP（须 `--http` / `SERVER_HTTP`，常用 `7912`，**默认不监听**）、TCP CLI（`--listen`，默认 `127.0.0.1:7913`）、可选 `--pgwire` / `--mysql`

## 最小示例

```sql
CREATE CLASS Device;
CREATE CLASS Sensor EXTENDS Device;

INSERT INTO Sensor (id, location, temperature)
VALUES ('s1', 'lab-a', 23.5);

-- 查父类自动含子类实例
SELECT * FROM Device;

VECTOR SEARCH ON documents (embedding) QUERY [0.1, 0.2] TOP 10;
```

开启 HTTP 后常用入口：`POST http://127.0.0.1:7912/api/query`，JSON 体 `{"query":"..."}`（须先以 `--http 127.0.0.1:7912` 或 `SERVER_HTTP` 启动）。

## 生产规模参考

生物医药知识图谱场景（12 核 / 32GB / NVMe）曾验证：

- 2,800 万+ 知识记录 + 245 万分子结构，7×24 在线
- 大表扫描与聚合性能相对传统路径有数量级提升
- 查「EGFR 抑制剂」可自动命中子类药物，新增子类无需改查询代码

## 谁适合用

- 知识图谱 + RAG / 多模态检索需要同一套权威数据
- 领域分类体系深、经常演进（药学、设备、工业、医疗编码）
- 希望减少「向量库 + 业务库 + 图库」三套一致性问题

不适合把 OntoDB 当成纯工作流引擎或完整 OWL 2 DL 任意表达的替代品——见 [OntoDB 限制](04-OntoDB%20限制.md)。

## 相关链接

- 产品仓库：<https://github.com/jianzhuguo/ontodb>
- 中文 README：<https://github.com/jianzhuguo/ontodb/blob/main/README.zh.md>
- [比较](03-比较.md) · [快速入门](../02-开始使用/01-快速入门.md)
