---
name: principle-subtract-before-you-add
description: "Apply when sequencing an addition, refactor, or rewrite. Remove dead code, redundant validators, and stub references first, then build on the simpler base."
disable-model-invocation: true
---

> **中文用途导读：先减法再加法**
>
> 适用场景：即将添加、重构或重写功能。
>
> 具体作用：先除掉死代码、重复校验和无意义引用，再在更简单的基础上添加或修改功能。
>
> 预期产出：更小、更清晰的实现底座。
>
> 原版执行规则保留如下；本导读不替代原版详细流程。

# Subtract Before You Add

When evolving a system, remove complexity first, then build. Default to subtraction.

Make simplification a continual investment. Leave the design slightly simpler and more capable behind the same or smaller surface than you found it.

- Sequence removal before construction
- Cut before you polish (get to the minimum before investing in quality)
- Design for observed usage, not speculative edge cases
- No speculative validators, parsers, or guards beyond what the spec demands
- Simplify prompts (remove redundant instructions, excessive templates)
- When a reference has no novel content, delete it rather than leaving a stub
