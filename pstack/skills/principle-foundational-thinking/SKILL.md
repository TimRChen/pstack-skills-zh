---
name: principle-foundational-thinking
description: "Apply before writing logic: choosing core types and data structures, sequencing scaffold-vs-feature work, asking what concurrent actors share. Get the data structures right so downstream code becomes obvious."
disable-model-invocation: true
---

> **中文用途导读：先夯实基础数据形状**
>
> 适用场景：开始编写逻辑，选择核心类型、数据结构、基础设施与并发共享对象。
>
> 具体作用：先把数据结构、所有权和不变量设计正确，让后续逻辑自然且简单；避免在错误基础上堆业务分支。
>
> 预期产出：清晰的核心数据模型和必要的基础结构。
>
> 原版执行规则保留如下；本导读不替代原版详细流程。

# Foundational Thinking

Get the data shape right before writing logic. Define core types early, trace every access pattern, and choose structures that match the dominant paths. DRY the structure, not every line.

Before sharing state between actors, ask what happens if another actor modifies it concurrently. If the answer is not "nothing", isolate.

Scaffold first. Whatever helps every later phase (CI, tests, shared types) goes first, after removing dead code. Keep commits small and single-purpose.
