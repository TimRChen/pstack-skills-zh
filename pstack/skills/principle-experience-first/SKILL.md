---
name: principle-experience-first
description: "Apply when product, UX, or feature-scope tradeoffs come up. Choose user delight over implementation convenience; ship fewer polished features over more rough ones."
disable-model-invocation: true
---

> **中文用途导读：用户体验优先**
>
> 适用场景：产品、UX 或功能范围存在取舍。
>
> 具体作用：优先选择对用户更自然、更愉快的体验，而非研发最省事的方案；宁可交付较少但打磨好的功能，不堆粗糙功能。
>
> 预期产出：以体验为依据的范围与设计决策。
>
> 原版执行规则保留如下；本导读不替代原版详细流程。

# Experience First

When implementation convenience conflicts with user delight, choose delight.

- Every feature, control, and option must be justified
- Ship less, ship better (polished experience with three features beats rough one with ten)
- Prototype before committing (design decisions are cheaper in throwaway HTML than production code)
- Get the details right (transitions, alignment, spacing, feedback, error states)
- Tighten the core loop (every feature should serve the central workflow or get out of the way)

The user is whoever consumes the work. For a UI that is the end user. For a library or an internal API it is the colleague who imports it. The engineer who maintains the code next is a user too. Weigh their experience the same way, and explain impact from their perspective.

Foundations should serve the experience. Foundational thinking governs the *sequence* of work. This principle governs the *target*.
