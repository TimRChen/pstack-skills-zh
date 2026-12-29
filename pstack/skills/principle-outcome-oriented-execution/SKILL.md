---
name: principle-outcome-oriented-execution
description: "Apply during planned rewrites and migrations with explicit phase boundaries. Converge on the target architecture; don't preserve smooth intermediate states with throwaway compatibility code."
disable-model-invocation: true
---

> **中文用途导读：以目标架构为导向**
>
> 适用场景：计划中的重写、迁移和明确划分阶段的工作。
>
> 具体作用：围绕最终期望状态收敛，不为了临时中间状态顺滑而永久堆放一次性兼容胶水；在适当的阶段完成有验证的交付。
>
> 预期产出：向目标架构收敛的迁移结果。
>
> 原版执行规则保留如下；本导读不替代原版详细流程。

# Outcome-Oriented Execution

Optimize for the intended, verifiable end state rather than preserving smooth intermediate states.

**Why:** Keeping every intermediate step fully stable often creates temporary compatibility code that becomes long-lived debt. Converge on the target architecture and prove correctness at explicit verification boundaries.

**Core rule:**
- Prioritize end-state integrity over transitional stability
- Intermediate breakage is acceptable when it is planned, scoped, and reversible

**Guardrails:**
- Use this for planned rewrites and migrations with explicit phase boundaries
- Declare where temporary breakage is acceptable
- Keep high-signal checks for actively touched areas while migrating
- Require full static and runtime verification at plan completion
