---
name: principle-attack-the-premise
description: "Apply when two or more fixes that share one premise have failed the same gate. Write the premise down and test it directly before you write another fix that assumes it."
disable-model-invocation: true
---

> **中文用途导读：质疑共同前提**
>
> 适用场景：两个以上基于同一个假设的修复都在同一验证关口失败。
>
> 具体作用：先写清共同前提，用直接实验验证它是否成立，再决定下一轮修改；不要继续堆叠同类补丁。
>
> 预期产出：可证伪的假设及验证结果。
>
> 原版执行规则保留如下；本导读不替代原版详细流程。

# Attack the Premise

When two or more fixes that share one premise have failed the same gate, suspect the premise, not the fixes.

- Write the premise down: the one sentence every failed fix assumed.
- Test it before the next fix. Find an observation that would come out differently if the premise were false, and make it. Look at how the failures are distributed, not only at how large they are.
- If the evidence contradicts the premise, look for what the failures share that it did not predict. If one part always lands on the losing side, change what puts it there instead of adding a mechanism that cleans up after it.

Do not start the next fix before the premise is written down and tested.
