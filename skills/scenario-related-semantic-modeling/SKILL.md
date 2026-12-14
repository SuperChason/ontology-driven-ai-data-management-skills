---
name: scenario-related-semantic-modeling
description: 定义或修订场景的业务语义、对象属性、分类继承、关系方向、规则状态、权限动作和目标口径。点名 7+1 检查时用专门映射技能。
metadata:
  tags: "scenario-semantics, business-object, terminology, relationship, constraint, rule, action, goal, enterprise-ai, ontology-driven"
  related-skills: "scenario-related-knowledge-structure:depends-on, twenty-nine-sentence-knowledge-extraction:depends-on, seven-plus-one-semantic-mapping:composes-with, ontology-conceptual-model-design:feeds-into"
---

# 场景相关的语义模型

先解决用户要判断的含义。只问一条关系时，给出两端、方向、关系类型和依据。只补一张表时，沿用现有编号、字段及口径，补齐相关约束与缺口，核对直接受影响的引用。

## 容易改变业务结果的区别

- 对象先定标识和实例粒度。属性核对类型、单位、时点、版本、值域、来源与空值。同名字段可能口径不同，物理位置沿用数据准备度登记。
- 只有稳定的“每个 A 都是一种 B”且能继承其约束时才用 `is-a`。项目包含工序是组成，组织管理对象是职责，状态变化是迁移。分类维度可并存，代码枚举无需建子类。关系基数、有效期和例外按证据确定。
- 规则写清触发、条件、结论、优先级与例外。事件说明前后状态和异常恢复。区分业务判断、角色授权与动作效果，写明前置、失败和人工接管。模糊阈值保留裁决点。
- 业务目标、Agent 任务完成条件和动作结果分别给出评价依据。技术检查单独记录。候选和已确认内容用状态隔离，保留证据位置、适用范围和责任。

## 完整模型

字段按[场景语义模型契约](references/semantic-model-contract.md)的对应小节选用。完整交付覆盖术语、对象、属性、分类与继承、关系、规则、事件与状态、角色权限与动作、目标与指标、追溯与冲突。用稳定编号把来源、语义、任务与下游链接串联。仅在确有知识缺口或要求覆盖检查时，补相应的 29 类提取或 7+1 检查。

## 审计信息

- **首次公开版本**：2026-08-31
- **来源说明**：面向场景驱动的企业语义工程独立整理。
