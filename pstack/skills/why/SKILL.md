---
name: why
description: "Use for 'why does X work this way', 'why we picked Y', design rationale, regressions, postmortems, or data-backed thresholds. Returns a cited read on decisions and tradeoffs. Use how for runtime behavior."
disable-model-invocation: true
---

> **中文用途导读：追溯为什么这么设计**
>
> 适用场景：想了解设计动机、技术选型、回归原因或数据阈值，而不是仅仅读当前代码。
>
> 具体作用：阅读提交、PR 讨论、事故记录等真实依据，指出最初决策和后续变化；引用证据，区分记录事实、推断及未知。
>
> 预期产出：有出处的设计理由、权衡和未决问题。
>
> 原版执行规则保留如下；本导读不替代原版详细流程。

# Why

Answer from the record, not the code: read the commits and PR discussions that introduced the target and each later change, and other sources if the trail is thin. Cite what the authors wrote, mark your own inferences as inferences, and say what the record does not answer.
