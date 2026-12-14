---
name: ontology-logical-model-generation
description: 将业务语义或概念模型生成为机器可用的逻辑本体，编写或修改 RDF、OWL、TTL、SKOS、SHACL、SPARQL 等指定产物。
metadata:
  tags: "logical-ontology, rdf, owl, skos, shacl, sparql, formalization, enterprise-ai, ontology-driven"
  related-skills: "ontology-conceptual-model-design:depends-on, data-to-ontology-mapping-and-instantiation:feeds-into, ontology-model-multilayer-quality-gate:feeds-into"
---

# 逻辑本体模型生成

按目标系统和用途选最少的表达形式。要求某个文件就生成该文件和必要依赖，要求修订时保留既有 URI、前缀和无关内容。来源或口径有争议时标出假设，隔离候选模块，不等待正式审批才起草。

## 从语义到实现

- RDF/OWL 表达类、属性与关系，稳定继承用 `rdfs:subClassOf`。分类和同义词可用 SKOS。区分概念推理与数据校验，必填、数量和类型等数据图约束可用 SHACL。
- 查询用 SPARQL 或已有接口。规则、状态、流程、权限和动作分别对接目标引擎与 IAM，模型声明不授予运行权限。
- 需要完整模型或决定形式化路径时查[逻辑模型契约](references/logical-model-contract.md)。按适用模块定义命名空间、版本依赖、状态、责任、适用范围和兼容性。元素保留来源语义编号和证据，关键任务有可验证的查询、约束或调用路径。简短片段可用注释集中标明来源。

## 交付检查

生成文件后用可用的解析器或目标工具验证。按改动检查未定义引用、类型、定义域值域、错误继承和候选隔离。约束用应通过和应失败的样本核对，查询对照预期结果。只报告实际执行的检查及未能覆盖的部分，区分生成自检、独立审查和业务确认。

## 审计信息

- **首次公开版本**：2026-08-31
- **来源说明**：结合开放语义标准和企业本体工程实践独立整理。
