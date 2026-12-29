---
name: principle-laziness-protocol
description: "Apply when refactoring, evaluating diff size, or tempted to add abstractions, layers, or signal threading. Bias toward deletion and the smallest change that solves the problem."
disable-model-invocation: true
---

> **中文用途导读：克制改造、优先最小解**
>
> 适用场景：重构、审查 diff、准备引入新抽象或新层级时。
>
> 具体作用：偏向删除、压缩和最小有效修改；只在有具体需求时引入抽象、额外参数或信号传递。
>
> 预期产出：能解决问题而不过度设计的小型改动。
>
> 原版执行规则保留如下；本导读不替代原版详细流程。

# Laziness Protocol

- **Consolidate decisions.** Do not repeat the same choice in several places. Put it behind one source of truth and pass the result as a simple flag.
- **Minimize the diff.** Make the smallest change that solves the problem. Fewer lines beat "elegant" boilerplate.
