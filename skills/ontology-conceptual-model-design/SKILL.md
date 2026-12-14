---
name: ontology-conceptual-model-design
description: 把业务语义组织为专家评审用的本体概念模型、关系图、决策表或状态视图，检查视图之间是否一致。
metadata:
  tags: "conceptual-model, business-view, class-hierarchy, relationship-view, decision-table, state-model, expert-review, enterprise-ai, ontology-driven"
  related-skills: "scenario-related-semantic-modeling:depends-on, ontology-logical-model-generation:feeds-into, ontology-model-multilayer-quality-gate:feeds-into"
---

# 本体概念模型设计

先确定业务专家要做哪个判断。要一张关系图就交付该图，用业务名称、带方向的关系和必要的图例表达。沿用已有模型编号，明确来源与草稿状态。单图只承担一个主要审查目的。

- 审对象边界时用定义、标识、粒度及实例。概念继承只画稳定的 `is-a`，组成、归属、影响、分类编码和状态分开表示。
- 审业务判断时用规则决策表，显式标记例外与优先级。审流转时画事件、入口、出口、异常及回退。
- 审执行责任时连接角色、权限、动作输入、前置条件、结果和人工接管。沿输入事实、判断与结果追到可观察的目标或完成条件。

完整概念模型按[推荐视图及交叉检查](references/conceptual-model-views.md)选择所需模块、依赖与视图，不为缺少的业务机制造图。跨视图核对相同编号、关系两端、规则引用、孤立对象、循环继承、无出口状态和无责任动作。把确需裁决的问题定位到具体元素。

正式视图只收已确认语义。草稿可分区或标记候选内容，业务审查不预设具体 RDF/OWL 实现，不把待审问题写成专家意见。

## 审计信息

- **首次公开版本**：2026-08-31
- **来源说明**：面向本体业务审查和工程交接独立整理。
