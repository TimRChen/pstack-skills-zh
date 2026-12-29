---
name: principle-guard-the-context-window
description: "Apply when context is filling up: large outputs, long files, repeated reads, fan-out planning. Route bulk to subagents; keep summaries in the main thread, not raw payloads."
disable-model-invocation: true
---

> **中文用途导读：保护上下文窗口**
>
> 适用场景：读取超长文件、大输出、重复读取或计划并行任务时。
>
> 具体作用：避免把原始海量文本塞进主上下文；适当将批量工作交给子 Agent，主线程只保留可靠的摘要、证据定位和决策信息。
>
> 预期产出：更低的上下文开销与连续性。
>
> 原版执行规则保留如下；本导读不替代原版详细流程。

# Guard the Context Window

**Why:** Context overflow degrades reasoning quality, creates compression artifacts, and halts progress.

**Pattern:**
- **Size phases and cap scope.** Limit files per phase, set turn budgets, account for mechanism costs.
