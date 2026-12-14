---
name: twenty-nine-sentence-knowledge-extraction
description: 按“29 句话”从制度、案例或专家经验提取本体建模语句，或设计业务知识访谈。可只提取指定类别。普通摘要和会议纪要无需使用。
metadata:
  tags: "knowledge-elicitation, interview, 29-sentences, business-expert, preprocessing, enterprise-ai, ontology-driven"
  related-skills: "scenario-related-knowledge-structure:depends-on, scenario-related-semantic-modeling:feeds-into, seven-plus-one-semantic-mapping:feeds-into"
---

# 用“29句话”提取业务知识

按[29 类建模语句](references/29-modeling-statements.md)的原编号取用。1–2 为属性与关系，3–9 为分类、约束、实例及说明，10–12 为术语，13 为规则，14–18 为操作与流程，19–22 为权限，23–29 为查询和数据操作。涉及具体编号先核对相应段。

## 依据请求交付

- 局部提取只给所选类别。把材料写成可核对的自然语言语句，关联类别号、来源位置、适用条件、例外和状态。共同出处与版本可集中说明。区分必要条件、充分条件和明确禁止，材料没提到的权限保持未知。
- 要访谈提纲时，只问影响建模且资料未解答的问题。用真实案例、反例或临界值暴露隐含条件、优先级和人工裁决点。提纲直接交付，实际访谈按用户要求进行。
- 完整提取时核对 29 类覆盖，区分有答案、缺证据和不适用，按请求保留逐类编号或汇总空缺。关联任务、责任与确认角色，归并有证据的同义词。冲突保留原话、双方版本、适用范围、影响和待裁决事项。

保留草案或经验的候选状态，只有确认记录支持的内容才标为已确认。需要进一步映射时，沿用条目编号进入 7+1 或场景语义模型。

## 审计信息

- **历史验证**：v0.1.0 路由测试 6/6；v0.4.0 已通过输出契约结构校验，跨平台行为继续按版本抽样
- **首次公开版本**：2026-08-21
- **来源说明**：方法框架受《本体驱动的 AI 数据管理》启发；仓库不包含原书正文。
