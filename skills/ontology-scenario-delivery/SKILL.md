---
name: ontology-scenario-delivery
description: 围绕单个业务场景交付完整本体建设包，或根据已有成果判断跨阶段缺口、衔接建模与验证。单项产物直接用对应专项技能。
metadata:
  tags: "orchestration, scenario-delivery, ontology-work-package, artifact-chain, traceability, enterprise-ai, ontology-driven"
  related-skills: "ontology-ai-scenario-fit-and-spike:depends-on, scenario-agent-role-design:orchestrates, business-scenario-deep-analysis:orchestrates, scenario-data-requirements-readiness:orchestrates, scenario-related-knowledge-structure:orchestrates, scenario-related-semantic-modeling:orchestrates, ontology-conceptual-model-design:orchestrates, ontology-logical-model-generation:orchestrates, data-to-ontology-mapping-and-instantiation:orchestrates"
---

# 场景驱动的本体建设交付

以用户要拿到的结果确定起点和终点。先看可复用的材料、版本与证据，沿用已有标识。技能之间的关联说明哪里可以取得方法或输入，已有可靠成果可直接使用。

## 先确定范围

- 只问当前阶段或下一步，指出已有证据、阻碍哪项结果、最先补什么及怎样判断补齐。可以并行推进的工作顺带说明。到此即可。
- 只要一个成果，直接完成该项。例如定义关系用 `scenario-related-semantic-modeling`，生成约束用 `ontology-logical-model-generation`，评审现有模型用 `ontology-model-multilayer-quality-gate`。不展开建设目录。
- 跨阶段制作或续做时，从首个影响目标的缺口开始。按需查[阶段与返回条件](references/end-to-end-workflow.md)的相关行。修改已有成果只沿引用检查受影响部分，保留其他有效结论。
- 要求完整建设包时，按[建设包目录与字段](references/deliverable-package.md)覆盖适用内容，实际产出模型、映射、验证材料和运行方案，附索引、缺口与追溯。可合并文件，避免用计划、目录或空表代替成果。需要衔接示例时再看[进度变化与预算影响](references/example-progress-budget.md)。

## 交接要点

- 初判是否需要本体、哪些工作值得交给智能体。普通查询或工作流足够时说明轻量方案。用户已指定制作候选本体时，说明适用性后继续完成约定产物。
- 由任务和异常反推数据与知识。数据准备度定位物理字段及权限，知识结构登记证据，场景语义定义统一口径。业务审查看概念视图，机器处理用逻辑模型，实例映射复用既有来源。
- 用稳定编号串起来源、知识条目、语义、模型、实例、测试和已有运行结果。新建条目标明状态、适用范围、版本和责任，未知项留待确认。资料不足时隔离假设，只暂停依赖该缺口的结论或操作。
- 按可用样本做技术校验和业务用例检查。合成样本、真实联调、专家验收分别记录。缺少运行结果就注明未执行。实际发布另需授权、适用准入条件及回滚保障，发布后核对版本、健康和回执。

## 审计信息

- **首次公开版本**：2026-08-31
- **来源说明**：方法框架受《本体驱动的 AI 数据管理》启发，并结合场景化本体工程实践独立整理；仓库不包含原书正文。
