# data-to-ontology-mapping-and-instantiation — 路由测试记录

## v0.5.0 范围检查

在仅含本系列 25 项名称和描述的独立选用测试中，scope-01 命中本技能。该结果只记录选用情况，未全量复测旧用例或其他客户端。

## 历史记录（截至 v0.4.2）

- **测试范围**：类属性映射、来源定位、语义定义和生产实例边界
- **检查方式**：人工路由复核与仓库结构校验
- **结果**：5/5 设计预期明确
- **独立行为盲测**：待下一轮跨平台抽样执行

| Case | 预期路由 | 关键检查 |
|---|---|---|
| should-trigger-01 | data-to-ontology-mapping-and-instantiation | 数据到类和属性 |
| should-trigger-02 | data-to-ontology-mapping-and-instantiation | 实例来源和版本 |
| should-not-trigger-01 | scenario-data-requirements-readiness | 需求和表字段定位 |
| should-not-trigger-02 | scenario-related-semantic-modeling | 业务语义定义 |
| edge-01 | data-to-ontology-mapping-and-instantiation | 禁止无来源实例 |

## v0.4.0 输出契约校验

- **固定输出章节**：PASS，唯一二级章节
- **明确交付物**：PASS，至少 3 项具名成果
- **泛化输出占位**：PASS，未保留通用占位句
- **本地引用解析**：PASS
- **测试版本**：0.4.0

## v0.4.1 边界复核

- 已对候选交付、假设隔离与生产准入的修订预期做静态复核，修改后的指令与用例预期一致。
- 本节记录规则与用例设计审查，不代表模型端到端执行通过；独立行为盲测尚未执行。

## 2026-10-12 本地第二轮边界修订

- 新增 `round2-scope-01`：合成映射示例。
- 本节只登记用例与指令更新；未执行独立模型盲测，以上 PASS 和通过率保留为历史记录，不代表本次修订通过行为验证。
