# 高级 RAG

在 [基础 RAG](02-使用%20OntoDB%20构建%20RAG.md) 之上叠加知识层，减少「只靠向量邻近」的误召回。

## 流水线

```text
1. vector / hybrid 召回候选文档或实体
2. semantic expand — 同义 / 上下位扩展查询概念
3. subgraph / trace — 邻域或机制链进入 prompt
4. LLM 生成（约束：只依据证据）
5. explain / gap — 标注陈述 vs 推理，提示缺口
```

## 子图扩上下文

```bash
curl -s http://127.0.0.1:7912/api/semantic/subgraph \
  -H 'Content-Type: application/json' \
  -d '{"anchor":{"class":"Document","id":"doc3"},"depth":2,"limit":50}'
```

先跑 `examples/rag-app` 写入 `doc3`（Ontology Reasoning），再试 subgraph；或用 `examples/knowledge-graph` 的人物公司图做锚点。

## 解释与审计

```bash
curl -s http://127.0.0.1:7912/api/semantic/explain \
  -H 'Content-Type: application/json' \
  -d '{"/* 按 OpenAPI 填写推导目标 */"}'
```

将 explain 结果中的公理/边 ID 写进回答脚注或审计日志。

## 提示词约束

- 仅使用工具返回的 `id` / `content`  
- 区分「库中陈述」与「推理得出」  
- 证据不足时调用 gap / 明确拒答  

## 相关链接

- [语义融合模式](../06-AI工具/07-语义融合查询模式.md) · [语义 API](../04-用户指南/06-语义API/01-概述.md)
