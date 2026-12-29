---
name: how
description: "Use for \"how does X work\", code walkthroughs before changing something, and placement / ownership / layering questions (\"where should this live\", \"which package owns this\", \"is this the right layer\"). Explains subsystem architecture, runtime flow, onboarding mental models. Use why for motivation."
disable-model-invocation: true
---

> **中文用途导读：讲清代码如何运转**
>
> 适用场景：想知道子系统运行方式、数据流、模块位置、职责归属或分层。
>
> 具体作用：阅读真实代码和调用路径，解释结构、运行过程和组件边界，按读者的理解顺序呈现。若问题是设计为何如此，使用 why。
>
> 预期产出：架构与运行流程说明、代码定位。
>
> 原版执行规则保留如下；本导读不替代原版详细流程。

# How

Explore the codebase to answer "how does X work?" questions.

If the scope is ambiguous, state your interpretation and explore. The user can redirect.

## 1. Explain

Spawn one Task subagent with `subagent_type: generalPurpose` and `readonly: true` that explores and explains in one pass. Give it the user's question and this brief:

> You are writing an architectural explanation for a senior engineer. Explore the codebase and write an explanation that a senior engineer unfamiliar with this area could read and walk away with a solid mental model. They should understand the architecture well enough to start working in it confidently. You have read-only access to the codebase.

## 2. Present

Present the subagent's output. Light edits for clarity or context from the conversation are fine. Do not substantially rewrite it.
