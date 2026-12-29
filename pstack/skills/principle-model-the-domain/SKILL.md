---
name: principle-model-the-domain
description: "Apply when writing stateful logic, or when code branches a lot or repeats a shape assumption across files."
disable-model-invocation: true
---

> **中文用途导读：用领域模型表达业务**
>
> 适用场景：状态逻辑分支很多，多个文件重复假设相同数据形状时。
>
> 具体作用：从业务概念、状态、事件、关系和不变量建模，让代码直接表达真实领域，而不是靠散落的条件分支维护隐含规则。
>
> 预期产出：体现领域语义的类型、状态和业务操作。
>
> 原版执行规则保留如下；本导读不替代原版详细流程。

# Model the Domain

Encode the domain in a data structure instead of scattering it across conditionals. The right structure makes invalid states unrepresentable and deletes branches.

Reach for a state machine instead of scattered booleans or phase checks, a typed model instead of loose parameters, a map, registry, or discriminated union instead of branching spread across files, a reducer instead of ad hoc mutations, and an index, queue, or normalized collection where the access pattern calls for it.

Do not force it. Keep boring code when the shape is clear, local, and unlikely to grow, and distrust an abstraction that adds indirection without removing branches or invalid states.

The sign that you skipped this: a feature that grows an if/else chain by one more branch, or a second boolean that must stay in sync with the first.
