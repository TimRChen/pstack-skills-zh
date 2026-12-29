---
name: principle-separate-before-serializing-shared-state
description: "Apply when concurrent actors might write to the same file, branch, key, or state object. Eliminate the sharing first; serialize structurally only when one shared writer is a real invariant."
disable-model-invocation: true
---

> **中文用途导读：先消除共享再考虑串行**
>
> 适用场景：多个并发执行者可能写入相同文件、分支、Key 或状态。
>
> 具体作用：先隔离各执行者的写入范围、避免共享；只有确实需要一个共享写入者时，才采用结构化串行化或统一所有权。
>
> 预期产出：较低的竞态风险与明确的数据所有权。
>
> 原版执行规则保留如下；本导读不替代原版详细流程。

# Separate Before Serializing Shared State

When concurrent actors might write the same file, branch, key, or object, first ask whether they need one shared object or are publishing independent facts. Default to giving each actor its own file, key, branch, or state directory, and merge only where the state is read. Two workers writing their own field into one `state.json` is still shared mutation.

Only when one shared write target is a real invariant, serialize access structurally (a lockfile, a single writer, sequential phases, compare-and-swap). Instructions are not concurrency control, and "we need a lock" is a smell to check first.
