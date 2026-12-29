---
name: principle-sequence-verifiable-units
description: "Apply to multi-step work (sweeps, migrations, runs of similar edits) and to how you stack commits and PRs. Break work into small units that each end in a verifiable state, check each before the next, and order delivery so the sequence proves itself to a reviewer."
disable-model-invocation: true
---

> **中文用途导读：将工作切成可验证单元**
>
> 适用场景：多步骤改造、批量扫描、迁移、连续提交或堆叠 PR。
>
> 具体作用：把工作切成小的、每一步都有可验证结束状态的单元，每次验证后再进入下一步，使审阅者能顺序复查。
>
> 预期产出：有序的可验证步骤、提交或 PR。
>
> 原版执行规则保留如下；本导读不替代原版详细流程。

# Sequence work into verifiable units

Order work as small units that each end in a state you can check, and do not advance until the current one is green.

In a sweep, migration, or run of similar edits, each unit is a bracket: known-good state, one change, run the check, proceed. Run the per-unit check even when a tool does the edits.

Deliver in the order that proves the work: the failing test first, then the fix. The subtraction before the reshape. The baseline before the treatment. Each commit lands on its own.
