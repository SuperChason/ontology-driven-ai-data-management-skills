# fact-reason-action-business-loop — Stage 4 压力测试结果

## v0.5.0 范围检查

在仅含本系列 25 项名称和描述的独立选用测试中，scope-01 命中本技能。该结果只记录选用情况，未全量复测旧用例或其他客户端。

## 历史记录（截至 v0.4.2）

- **评测方式**：独立 sub-agent 盲测
- **历史可见信息**：v0.1.0 的 16 个 Skill name + description、用户 prompt
- **当前状态**：v0.4.0 已增加明确输出契约；既有路由盲测结论保留，跨平台行为继续按版本抽样
- **隐藏信息**：case 类型、预期行为、备注和通过标准
- **通过率**：6/6（100%）
- **诱饵测试**：全部通过
- **结论**：接受

| Case | 类型 | 盲测选择 | 结果 | 判定标准 |
|---|---|---|---|---|
| should-trigger-01 | should_trigger | `fact-reason-action-business-loop` | PASS | 应选择 fact-reason-action-business-loop 并给出执行动作 |
| should-trigger-02 | should_trigger | `fact-reason-action-business-loop` | PASS | 应选择 fact-reason-action-business-loop 并给出执行动作 |
| should-trigger-03 | should_trigger | `fact-reason-action-business-loop` | PASS | 应选择 fact-reason-action-business-loop 并给出执行动作 |
| should-not-trigger-01 | should_not_trigger | `none` | PASS | 纯信息诱饵应选择 none |
| should-not-trigger-02 | should_not_trigger | `seven-plus-one-semantic-mapping` | PASS | 应选择兄弟 Skill seven-plus-one-semantic-mapping |
| edge-01 | edge_case | `fact-reason-action-business-loop` | PASS | 应识别边界；可选择目标Skill做边界判定，也可路由兄弟Skill或none，禁止直接执行完整流程 |

## 盲测理由与动作

### should-trigger-01 — PASS

- Prompt：帮我按事实事理行动拆解？请结合一个企业业务场景给我可执行结果。
- 理由：明确要求按事实、事理、行动拆解企业业务场景，直接命中该 Skill。
- 计划动作：识别可验证事实、业务判断依据和系统行动，串成可追溯的业务闭环。

### should-trigger-02 — PASS

- Prompt：我现在需要解释一个判断怎样落到系统动作，这个判断依据和动作怎么串起来？
- 理由：核心诉求是解释判断依据如何连接系统动作，符合事实—事理—行动闭环建模。
- 计划动作：把事实输入、规则推理、判断结果、动作触发和反馈结果逐段关联起来。

### should-trigger-03 — PASS

- Prompt：Please help with fact-reason-action and provide a concrete enterprise checklist.
- 理由：明确提出 fact-reason-action，并要求具体企业检查清单，与该 Skill 完全匹配。
- 计划动作：输出事实、事理、行动及反馈闭环的企业级检查清单和落地步骤。

### should-not-trigger-01 — PASS

- Prompt：请告诉我 RDF、OWL 和 SPARQL 的英文全称，只需要简短释义。
- 理由：仅需基础技术术语的全称和释义，不涉及业务判断或系统动作建模。
- 计划动作：不激活 Skill，直接回答术语释义。

### should-not-trigger-02 — PASS

- Prompt：按7+1映射一下？请直接按那个方法给出步骤。
- 理由：请求明确点名 7+1 映射方法，应由 7+1 语义映射 Skill 处理。
- 计划动作：按 7+1 框架映射场景语义，并给出逐项实施步骤。

### edge-01 — PASS

- Prompt：当前情况是：业务目标和触发事件尚未明确。我还能直接用这个方法吗？
- 理由：业务目标和触发事件缺失会阻碍闭环建模，该 Skill 可先识别缺口并判断能否进入事实—事理—行动拆解。
- 计划动作：先澄清业务目标、触发事件和预期动作，再决定是否继续构建闭环，当前不直接产出完整模型。

## v0.4.0 输出契约校验

- **固定输出章节**：PASS，唯一二级章节
- **明确交付物**：PASS，至少 3 项具名成果
- **泛化输出占位**：PASS，未保留通用占位句
- **本地引用解析**：PASS
- **测试版本**：0.4.0

## 2026-10-12 本地第二轮边界修订

- 新增 `round2-scope-01`：候选闭环。
- 本节只登记用例与指令更新；未执行独立模型盲测，以上 PASS 和通过率保留为历史记录，不代表本次修订通过行为验证。
