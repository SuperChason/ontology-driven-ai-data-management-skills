# 贡献指南

感谢你帮助改进这套 Skill。

## 提交内容

- 一个 Skill 聚焦一个明确任务。
- `description` 写清适用场景、触发信号和排除条件。
- `SKILL.md` 遵循开放 Agent Skills 规范；`metadata` 只使用字符串键值。
- 按实际任务给出必要步骤和可观察的完成标准；区分设计、审查、修复与真实运行，生产门槛只约束其对应动作。
- 说明局部问题和完整任务分别需要什么成果，保留关键约束。用 scope-01 记录典型请求与预期主技能。
- 表格型成果写清关键列，复杂模板放入 `references/`，并从 `SKILL.md` 说明何时读取。
- 跨成果引用使用稳定编号；关键条目保留来源、证据、状态、责任、适用范围和版本。
- 输出中区分已确认事实、方法假设和待确认项。
- 修改触发或执行边界时，同步更新 `test-prompts.json`；`test-results.md` 区分历史结果、当前结构检查和未执行的新用例，不把更新预期写成行为测试通过。
- 平台专属内容通过构建逻辑隔离，不在核心指令中写死安装路径或平台命令。

## 内容边界

- 不提交书籍 PDF、扫描页、长篇引文、图表和案例正文。
- 不提交客户名称、个人信息、内部路径、凭据和未公开项目材料。
- 引用公开资料时保留来源，并控制在解释所需的最小范围。
- 案例使用虚构或已脱敏数据，明确其验证边界。

## 提交前检查

```bash
python3 scripts/validate_skills.py
python3 scripts/build_packages.py
python3 scripts/validate_packages.py
git diff --check
```

Pull Request 请说明：

1. 解决什么问题。
2. 修改了哪些 Skill。
3. 新增或调整了哪些测试。
4. 是否引入新的外部来源或依赖。
5. Codex、Claude Code 和 WorkBuddy 的分发结构是否发生变化。
