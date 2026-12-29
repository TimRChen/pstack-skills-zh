---
name: principle-fix-root-causes
description: "Apply when debugging. Trace each symptom back to the first place the system went wrong and fix it there. A guard is a fix only when the state it handles is legitimate."
disable-model-invocation: true
---

> **中文用途导读：修复根因**
>
> 适用场景：调试缺陷、失败或异常状态。
>
> 具体作用：将症状追到系统首次偏离正确状态的位置，在源头修复；只有被处理状态确实合法时，额外防御才算合理修复。
>
> 预期产出：首个异常点、根因修复及复现验证。
>
> 原版执行规则保留如下；本导读不替代原版详细流程。

# Fix Root Causes

Fix the fault, not the place where it surfaced. The root cause is the first place the system did something it should not do, or failed to handle a state it should handle.

- Reproduce first. Ask "why" until the answer is a wrong decision in the code. When stuck, instrument and read the actual state.
- Ask whether the state that triggered the symptom is legitimate. If it is, handle it where the code broke. If it should never exist, a check there hides the bug, so find what produced it. Guards, retries, swallowed errors, clamped values, and discarded state are the usual ways to hide a bug.
- Fix the pattern, not the instance. Find every place with the same fault.
- If the deciding fact took a deep dig, propose the cheap, always-on signal that would have shown it at first look.
