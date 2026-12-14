---
name: business-scenario-deep-analysis
description: 把企业业务过程梳理成场景规格，分析现状与目标流程、判断节点、异常返工、交接和验收。适用于完整场景或其中一段流程。
metadata:
  tags: "scenario-analysis, scenario-specification, process, decision, event, state, acceptance, enterprise-ai, ontology-driven"
  related-skills: "scenario-agent-role-design:depends-on, scenario-data-requirements-readiness:feeds-into, scenario-related-knowledge-structure:feeds-into"
---

# 业务场景完整梳理与建设范围确认

从业务触发到可观察的结束状态还原过程。局部请求只写目标片段及必要的入口、出口和异常。已有场景规格按变化更新，沿直接依赖核对受影响的交接和验收。

## 完整场景规格

- 确定谁要得到什么结果、起止事件、上下游、组织与系统范围、责任主体及排除项。
- 用实际案例还原现状。按步骤关联参与人、输入、系统操作、判断、输出、等待和返工，给出痛点证据。只有理想流程时标明假设。
- 设计目标过程，区分 Agent、确定性系统和人工。关键判断写成条件、结果、执行者、权限与回退，说明缺数、例外、越权或失败后回到哪里。移除没有明确价值的自动化设想。
- 将对象、事件、状态、规则、权限、动作和所需数据或知识挂到相关步骤。标明候选范围，按需确定本体支撑点、子本体边界和首期排除内容。物理定位和正式语义留给相应任务。
- 用正常、边界、异常及权限情形核对完成条件，指出真实样本要求和验收人。若仅局部需要本体，在结论中缩小范围。

## 审计信息

- **首次公开版本**：2026-08-31
- **来源说明**：面向场景驱动本体工程独立整理。
