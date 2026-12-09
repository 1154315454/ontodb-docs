# 安装 JavaScript SDK

官方客户端：`sdk/javascript/`。面向 **Node.js 16+** 与现代浏览器，包名 `ontodb`。默认 HTTP `:7912`。

源码：<https://github.com/jianzhuguo/ontodb/tree/main/sdk/javascript>

> 同仓库另有 `sdk/typescript/`（导出 `OntoDBClient`）。两者能力相近但 API 面略有差异；新项目可对照两边 README 选型。

## 安装

```bash
npm install ontodb
# 或
yarn add ontodb
# 或
pnpm add ontodb
```

## 快速开始

```js
import { OntoDB } from 'ontodb';
// CommonJS: const { OntoDB } = require('ontodb');

const db = new OntoDB('http://localhost:7912');

const rows = await db.query('SELECT * FROM users LIMIT 10');
for (const row of rows) {
  console.log(row.name, row.age);
}

await db.execute("INSERT INTO users (name, age) VALUES ('Alice', 30)");
await db.insertMany('users', [
  { name: 'Bob', age: 25 },
  { name: 'Charlie', age: 35 },
]);
```

## 认证

```js
const db = new OntoDB('http://localhost:7912', {
  apiKey: 'your-secret-key',
});
```

请求头形态与服务器一致：`Authorization: Bearer …` 或 `X-API-Key`。

## 查询与多语句

```js
const products = await db.query('SELECT * FROM products WHERE price > 100');
const slow = await db.query('SELECT * FROM large_table', 60_000); // timeout ms
const many = await db.queryMany([
  'SELECT COUNT(*) FROM users',
  'SELECT COUNT(*) FROM orders',
]);
```

## 向量 / 混合 / SPARQL

```js
const hits = await db.vectorSearch('documents', 'embedding', [0.1, 0.2, 0.3], {
  topK: 5,
  filter: "category = 'tech'",
});

const hybrid = await db.hybridSearch(
  'documents',
  'embedding',
  [0.1, 0.2, 0.3],
  "year > 2020",
  10,
);

const sparql = await db.sparql(`
  PREFIX ex: <http://example.org/>
  SELECT ?name WHERE { ?p ex:name ?name }
`);
```

## 图与运维

```js
const walk = await db.graphTraverse('Person::1', {
  direction: 'out',
  edgeLabel: 'knows',
  depth: 3,
});
const path = await db.graphShortestPath('Person::1', 'Person::5');

await db.health();
await db.backup('/backups/2026-08-10.ontodb'); // ReadWrite 或 Admin（非仅 Admin）
```

## 端口提醒

| 端口 | 用途 |
|------|------|
| `7912` | 本 SDK |
| `7913` + `--listen` | TCP CLI |
| `--pgwire` | 可选 PG 协议，与本 SDK 无关 |

## 相关链接

- [TypeScript SDK](05-TypeScript%20SDK.md)
- [连接到 OntoDB](../06-连接到%20OntoDB%20服务器.md)
- [JavaScript README](https://github.com/jianzhuguo/ontodb/blob/main/sdk/javascript/README.md)
