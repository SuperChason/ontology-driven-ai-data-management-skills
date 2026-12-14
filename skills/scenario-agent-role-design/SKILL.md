---
name: scenario-agent-role-design
description: 识别业务场景中智能体可承担的任务，划分 Agent、确定性系统和人工的责任与交接。适合判断哪里值得智能化。
metadata:
  tags: "agent-role, task-identification, value-positioning, responsibility-boundary, human-in-the-loop, enterprise-ai, ontology-driven"
  related-skills: "ontology-ai-scenario-fit-and-spike:composes-with, business-scenario-deep-analysis:feeds-into, risk-based-agent-action-modes:composes-with"
---

# 识别场景中的智能体作用与任务

从用户遇到的困难和期望结果切入。只问一个环节时，直接说谁负责、交给谁、何时接管。允许得出由现有系统处理、无需新增智能体的结论。

- 智能体适合提取、理解、检索、跨源关联、解释、生成建议及协调受控工具。说明它相对现状减少了哪项工作或错误。
- 固定公式、精确计算、硬校验、事务与状态写入由确定性系统保障。区分建议、发起调用和最终生效。
- 业务人员确认争议口径，负责授权范围内的审批、例外裁决和高风险决定。证据不足或调用失败时说明谁接手、需要看到什么。

要求任务设计时，沿真实过程为每项任务关联用户、触发、输入、判断、输出、完成条件和失败处理。按价值、证据可得性和错误后果排序，说明保留、缩小或取消的理由。完整分工补充数据、知识、工具、权限、自动化边界和验收指标。只在确需具体动作控制或接口设计时再细化，不因存在 Agent 就引入本体。

## 审计信息

- **首次公开版本**：2026-08-31
- **来源说明**：面向企业智能体场景设计独立整理。
