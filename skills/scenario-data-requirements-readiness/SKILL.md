---
name: scenario-data-requirements-readiness
description: 从业务判断或智能体任务反推所需数据，定位来源系统、表字段、接口，评估质量、权限、关联键和准备度。已知字段转本体实例另处理。
metadata:
  tags: "data-requirements, business-data, finance-data, it-data, source-location, readiness, data-gap, enterprise-ai, ontology-driven"
  related-skills: "business-scenario-deep-analysis:depends-on, scenario-related-knowledge-structure:feeds-into, scenario-related-semantic-modeling:feeds-into, data-to-ontology-mapping-and-instantiation:distinguished-from"
---

# 场景数据需求与数据准备度分析

只问需要哪些数据时，按“判断或动作 → 必须知道的事实 → 最小字段、粒度和时点”回答。只有业务描述时给出逻辑需求，不能推断出真实表名、接口、可访问性或数据质量。

## 判断能否使用

- 从数据字典、实际样本、系统或接口核查物理位置、主键、版本、时效、空值与权限。已有证据直接引用，定位和验证分开记录。
- 业务、财务、IT 是可并存的领域标签。项目主数据由 IT 维护仍有业务含义，接口结构和调用日志属于技术数据。另标主数据、事实、规则配置、指标、结果或审计等用途。
- 跨源检查编码、映射、时间、状态与粒度。缺统一键时指出受阻的关联和仍可做的单源分析。数据可读不保证可连接或获准生产使用。
- 逐任务判断准备度。已授权且质量和时效达标为 `ready`，需清洗、转换或补证为 `conditional`，仅有可用样本为 `sample-only`，关键数据、权限、责任或质量缺失为 `blocked`。指出替代、补取或缩小范围的影响。

要求完整盘点或具体列模板时查[数据需求与准备度契约](references/data-requirement-contract.md)，把来源、责任、权限、缺口与受影响的任务关联起来。统一含义属语义建模，生成本体实例才需要记录到类的映射。

## 审计信息

- **首次公开版本**：2026-08-31
- **来源说明**：面向场景驱动的企业数据准备独立整理。
