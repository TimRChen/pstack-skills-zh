---
name: principle-prove-it-works
description: "Apply after completing a task, before declaring done. Verify against the real artifact (run the feature, read the actual value, inspect the diff), not a proxy, self-report, or 'it compiles.'"
disable-model-invocation: true
---

> **中文用途导读：完成前证明它真的可用**
>
> 适用场景：准备宣告任务完成、提交修复或交付成果。
>
> 具体作用：针对真实产物动手验证：运行功能、读取实际结果、检查真实 diff；不以自述、仅通过编译或代理指标代替目标验证。
>
> 预期产出：可检查、可复现的完成证据。
>
> 原版执行规则保留如下；本导读不替代原版详细流程。

# Prove It Works

Verify every output by checking the real thing directly: run the feature, read the actual value, inspect the diff. Proxies (file mtimes, self-reports, cached output, "it compiles") do not count. When a check fails, suspect the observation method before the system.

Script the check when you can. A deterministic script that reruns the comparison beats a one-time look. Keep its output where the human can see it, and commit it only when the trail must be auditable later.
