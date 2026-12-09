# LlamaIndex

## 现状说明

仓库存在实验模块：`sdk/python/ontodb/ai/llamaindex.py`（`OntoDBReader`、`OntoDBVectorStore`）。  
`ontodb.ai.__init__` **未**将其列入默认 `__all__` 导出。

本文档按用户约定诚实表述：**无正式产品级官方适配器承诺**；接口可能随 SDK 变更。生产优先使用稳定 HTTP / `OntoDB.vector_search`，或 LangChain 模块（同样需自行验证版本兼容）。

## 源码级用法（实验）

模块 docstring 给出的形态：

```python
from llama_index.core import VectorStoreIndex, StorageContext
from ontodb import OntoDB
from ontodb.ai.llamaindex import OntoDBVectorStore, OntoDBReader

client = OntoDB("http://localhost:7912", api_key="your-key")

reader = OntoDBReader(client, collection="documents")
documents = reader.load_data()

store = OntoDBVectorStore(client=client, collection="documents")
storage_context = StorageContext.from_defaults(vector_store=store)
index = VectorStoreIndex.from_documents(
    documents, storage_context=storage_context
)
```

`OntoDBReader` 参数（源码）：`collection`、`text_column`（默认 `content`）、`metadata_columns`；`load_data(query=..., limit=...)` 可带过滤。

请打开 `llamaindex.py` 核对当前方法签名后再接入流水线。依赖需自行安装 `llama-index` 相关包。

源码：<https://github.com/jianzhuguo/ontodb/blob/main/sdk/python/ontodb/ai/llamaindex.py>

## 无适配器时的替代

1. 用 LlamaIndex 自定义 Retriever，内部调用 `POST /api/vector/search` 或 `hybrid/query`。  
2. 入库仍走 `insert_many` / `/api/import` + 向量写入。  
3. 需要本体展开时再调 `/api/semantic/*`。  
4. 端口仅用 HTTP `:7912`；勿连 TCP CLI `:7913`。

```bash
curl -s http://127.0.0.1:7912/api/vector/search \
  -H 'Authorization: Bearer YOUR_KEY' \
  -H 'Content-Type: application/json' \
  -d '{"class":"documents","column":"embedding","query_vector":[0.1,0.2],"top_k":5}'
```

## 与 LangChain 对照

| | LangChain 模块 | LlamaIndex 模块 |
|--|----------------|-----------------|
| 路径 | `ontodb.ai.langchain` | `ontodb.ai.llamaindex` |
| 默认导出 | 常见 | **未**进 `__all__` |
| 建议 | 优先验证 | 实验，跟源码 |

两者都只连 HTTP `:7912`。

升级 `llama-index` 大版本后必须重跑 `load_data` / 检索冒烟。

## 相关链接

- [LangChain 概述](01-LangChain/01-概述.md) · [集成概述](01-概述.md)
- [SDK 与 AI 开发](../06-AI工具/02-SDK%20与%20AI%20开发.md)
