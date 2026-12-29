---
name: principle-make-operations-idempotent
description: "Apply when designing commands, lifecycle steps, or processing loops that run amid crashes, restarts, and retries. Converge to the same end state regardless of partial prior runs."
disable-model-invocation: true
---

> **中文用途导读：让操作具备幂等性**
>
> 适用场景：命令、生命周期步骤、重试或崩溃恢复可能多次运行。
>
> 具体作用：将操作设计成无论此前部分执行过几次，都收敛到相同目标状态；处理部分完成与重复调用。
>
> 预期产出：具备安全重试和恢复能力的操作。
>
> 原版执行规则保留如下；本导读不替代原版详细流程。

# Make Operations Idempotent

Design every state-changing operation to converge to the correct state however many times it runs and wherever the previous run stopped.

Derive each step from the state that exists, not from what the previous run meant to do. Read the current state, compare it to the goal, and apply only the difference.

Anything a run leaves behind (a lock, a temporary file, a half-written record, a claimed job) must be recognizable as stale by the next run, by evidence that holds wherever the previous run could have stopped. Write to a temporary path and rename it into place.

The test: what happens if this runs twice? What if the previous run crashed at every possible point? If the answer depends on what was left behind, add a reconciliation step.
