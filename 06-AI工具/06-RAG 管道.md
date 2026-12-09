# RAG 管道

> **企业版端点提醒**：流水线中的 `semantic expand` / `subgraph` 在默认 / 社区构建返回 **403**（`Enterprise Edition required`）。社区版可保留 vector/hybrid 召回与 `explain`（社区可用）；expand/subgraph 仅企业版。

端到端对照官方示例：<https://github.com/jianzhuguo/ontodb/tree/main/examples/rag-app>。

## 管道阶段

```text
文档切分 → 写入 Class（文本字段 + 主键）
        → 生成 embedding → 普通 `INSERT`/`UPDATE` 写入向量列（字符串）
        →（可选）本体类目 / 图边
        → 在线：vector 或 hybrid 召回
        →（可选）semantic expand / subgraph
        → LLM 生成
        →（可选）explain 溯源 + 审计
```

## 示例在做什么

1. `CREATE ONTOLOGY ... (CLASS Document, PROPERTY id/title/content/category ...)`
2. `CREATE VECTOR INDEX ON Document (embedding) DIMENSION 128 METRIC cosine`
3. `INSERT INTO Document SET ... , embedding = '[...]'`
4. `POST /api/vector/search`，可带 filter

```bash
cd examples/rag-app
pip install requests
# 需已启动 ontodb-server --http 127.0.0.1:7912
python main.py
```

```bash
curl -s http://127.0.0.1:7912/api/vector/search \
  -H 'Content-Type: application/json' \
  -d '{"class":"Document","column":"embedding","query_vector":[0.1,0.2],"top_k":3}'
```

生产替换 `text_to_embedding` 为 sentence-transformers / OpenAI 等。

## SDK 辅助

```python
from ontodb import OntoDB
from ontodb.ai import OntoDBRAG
from ontodb.ai.langchain import OntoDBVectorStore  # 实验性
```

`OntoDBRAG.ingest` 内部 `insert_many`；检索请优先 `vector_search`。

## 进阶

- 高级 RAG：subgraph / explain（教程 03）
- 语义 API 融合（教程 09）
- 多模态目录（`examples/multi-modal`）

## 相关链接

- [构建 RAG 教程](../10-教程/02-使用%20OntoDB%20构建%20RAG.md) · [搜索模式](04-搜索模式.md)
