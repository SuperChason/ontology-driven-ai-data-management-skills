---
name: data-to-ontology-mapping-and-instantiation
description: 将已定位的源记录、字段、编码或关联映射到本体类、属性和关系，生成或核对可追溯实例。找表和查数据可用性用数据准备度技能。
metadata:
  tags: "data-ontology-mapping, class-mapping, property-mapping, entity-identity, instance-generation, provenance, enterprise-ai, ontology-driven"
  related-skills: "scenario-data-requirements-readiness:depends-on, scenario-related-semantic-modeling:depends-on, ontology-logical-model-generation:depends-on, ontology-model-multilayer-quality-gate:feeds-into"
---

# 数据到本体映射与实例构建

先对齐源数据粒度、业务含义和目标模型版本。只问字段怎么映射时，直接给源字段、目标属性、转换、缺值处理和未决条件。已有表字段位置直接引用。要实例时实际生成并校验，不停在映射说明。

## 识别实体再建关系

- 一类记录按筛选和合并规则生成类实例，字段按类型、单位、时点和枚举生成属性，事件可单独实例化。代码映射到受控值、术语或状态。
- 先核实业务键的唯一范围、有效期以及跨源消歧，再定稳定 URI。相同名称或局部编码不足以合并实体。外键、映射表与推导关系分别记录方向、依据和版本，未消歧时隔离相关连接。
- 真实或脱敏数据记录来源、记录标识、时间、版本、转换和授权范围。推导关系保留规则与证据。只有假设时可给候选映射或标为 `synthetic` 的合成示例，注明生成依据，不虚构源记录。来源、权限或语义未落实时不生成生产实例。

完整映射、样例溯源或持续接入时查[映射契约](references/mapping-contract.md)。验证标识、类型、必填、关系、来源与所用约束，报告样本范围和实际缺陷。持续接入才处理增量、失效、迟到、历史重算及幂等恢复。

## 审计信息

- **首次公开版本**：2026-08-31
- **来源说明**：面向企业数据本体化和实例治理独立整理。
