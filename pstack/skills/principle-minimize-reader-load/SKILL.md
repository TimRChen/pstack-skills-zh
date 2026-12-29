---
name: principle-minimize-reader-load
description: "Apply when reviewing or shaping code that's hard to trace. Count layers between question and answer, and hidden state in the reader's head; collapse one-caller wrappers and shrink mutable scope."
disable-model-invocation: true
---

> **中文用途导读：降低代码读者的认知负担**
>
> 适用场景：代码难追踪、跳转层次多、隐藏状态多。
>
> 具体作用：计算从问题到答案要穿过的层数与需要记住的状态；折叠单调用包装、缩小可变状态范围，把关键逻辑放回明确的位置。
>
> 预期产出：容易理解和维护的代码结构。
>
> 原版执行规则保留如下；本导读不替代原版详细流程。

# Minimize Reader Load

Reader load is the work a reader must do to understand code. It has two independent axes: layers to trace between the question and the answer, and hidden or mutable state to hold in their head. Guard both.

- Collapse layers that only forward: wrappers with one caller, adapters with no second implementation, pass-through methods. Inline them.
- Shrink state scope: returns over mutations, locals over fields, fields over module state, module state over globals. Derive instead of sync.
- Name an invariant once at the boundary, not in every consumer.

The test: can a new reader answer "where does X come from?" and "what can change X?" in under 30 seconds? If not, cut layers or cut state.
