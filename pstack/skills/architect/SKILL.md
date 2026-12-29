---
name: architect
description: "Sketch types, signatures, and module structure before code, then stay in the loop while implementation fills in. Use for /architect, 'architect this', 'design this', or non-trivial work where jumping to code would lock in the wrong shape."
disable-model-invocation: true
---

> **中文用途导读：先设计结构再编码**
>
> 适用场景：需要跨模块、跨接口或非简单实现，直接写代码容易锁死错误设计时。
>
> 具体作用：先从调用方用法出发，明确类型、函数签名、数据形状及模块归属；画出结构骨架，确认后持续参与实现，避免先堆逻辑再补架构。
>
> 预期产出：可供实现的类型与接口草图、模块边界。
>
> 原版执行规则保留如下；本导读不替代原版详细流程。

# Architect

Before writing code, trace every system the change touches, then sketch two different shapes for it (types, signatures, module boundaries) and pick the one where each piece of state has one owner, each task has one way to do it, and callers need to know least. Redesign instead of patching if workarounds repeat.

For a large or contested design, run the **arena** skill instead of sketching alone.
