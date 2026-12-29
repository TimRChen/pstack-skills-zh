---
name: principle-redesign-from-first-principles
description: "Apply when integrating a new requirement into an existing design."
disable-model-invocation: true
---

> **中文用途导读：从第一性原理重审设计**
>
> 适用场景：新要求需要嵌入既有设计，老结构可能不再适合。
>
> 具体作用：先回到当前需求的基本约束和不变量，问如果从今天重新设计会怎样；比较最简单的整体设计与不断给旧结构补丁的代价。
>
> 预期产出：适合新需求的设计判断，而非机械叠加。
>
> 原版执行规则保留如下；本导读不替代原版详细流程。

# Redesign From First Principles

When integrating a change, don't bolt it onto the existing design. Redesign as if the requirement had been a foundational assumption from the start.

- Read all affected files and understand the current design
- Ask: "if we were writing this from scratch with this new requirement, what would we build?"
- Propagate the change through every reference: types, docs, examples, rationale sections
- Think about the whole redesign, then deliver it incrementally

This is the method for preserving option value when integrating changes into an existing design.
