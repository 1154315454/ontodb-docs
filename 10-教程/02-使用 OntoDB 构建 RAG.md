# 使用 OntoDB 构建 RAG

对照官方示例：<https://github.com/jianzhuguo/ontodb/tree/main/examples/rag-app>

## 1. 启动服务

```bash
ontodb-server --data-dir ./data --http 127.0.0.1:7912
curl -f http://127.0.0.1:7912/api/health
```

## 2. 运行示例

```bash
cd examples/rag-app
pip install requests
python main.py
```

## 示例步骤（与 main.py 一致）

1. `CREATE ONTOLOGY ... (CLASS Document, PROPERTY id/title/content/category DOMAIN Document RANGE STRING)`
2. `CREATE VECTOR INDEX ON Document (embedding) DIMENSION 128 METRIC cosine`
3. 对每篇文档：`INSERT INTO Document SET ... , embedding = '[...]'`（向量为字符串列值）
4. `POST /api/vector/search`，`top_k: 3`
5. 带 `filter: "category = 'database'"` 再搜一次

示例内 `text_to_embedding` 为 SHA256 占位；生产请换真实模型。

## 手工 curl

```bash
curl -s http://127.0.0.1:7912/api/vector/search \
  -H 'Content-Type: application/json' \
  -d "{
    \"class\": \"Document\",
    \"column\": \"embedding\",
    \"query_vector\": [0.1, 0.2],
    \"top_k\": 3,
    \"filter\": \"category = 'search'\"
  }"
```

## SDK 版本

```python
from ontodb import OntoDB
from ontodb.ai import OntoDBRAG

db = OntoDB("http://localhost:7912")
# 生产检索请用 db.vector_search(...)；OntoDBRAG 适合快速试写
```

## 下一步

- [高级 RAG](03-高级%20RAG.md) — subgraph / explain
- [混合搜索](05-混合搜索.md)
- LangChain：`ontodb.ai.langchain.OntoDBVectorStore`
