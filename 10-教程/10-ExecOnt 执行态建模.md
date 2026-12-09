# ExecOnt 执行态建模

对照：<https://github.com/jianzhuguo/ontodb/tree/main/examples/execont>

ExecOnt 把流程运行时状态提升为**可推理事实**（状态、事件、转移卫士），而不仅是内存里的状态机镜像。

## 材料清单

| 文件 | 作用 |
|------|------|
| `exec_onto_meta.sql` | 执行态元模型 DDL |
| `test_execont_m1.py` | 基础闸门 / 守卫 |
| `test_execont_m5.py` 等 | 进阶 |
| `test_execont_m6_*.py` | 机器人 / 数字孪生 / 生物医药 / 工作台等场景 |
| `test_execont_ecommerce_order.py` | 电商订单 |
| `test_lake_pipeline_semantic.py` | 湖仓 CDC 变更 → ExecEvent 链 |
| `execont_workbench.py` | 从场景定义生成 `CREATE ONTOLOGY` |

## 建议路径

```bash
cd examples/execont
# 1. 阅读 exec_onto_meta.sql
# 2. 按依赖顺序跑测试（先 m1）
python test_execont_m1.py
# 3. 电商或湖仓流水线
python test_execont_ecommerce_order.py
python test_lake_pipeline_semantic.py
```

关注：

- 非法 `guard` 转移被拒写  
- `caused_by` 事件链与传递闭包  
- StateReach / explain 可达性  

## 与 CDC

内核 Kafka CDC 与 ExecOnt **解耦**：湖仓示例演示应用层把变更写成执行态事件。真实部署可：Kafka Consumer → 映射 → INSERT ExecEvent。

## 相关链接

- [ExecOnt 概述](../04-用户指南/07-ExecOnt/01-概述.md) · [转移卫士](../04-用户指南/07-ExecOnt/04-转移卫士.md)
