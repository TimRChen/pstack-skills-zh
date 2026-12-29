---
name: sharpen
description: "Make a task deeper, not bigger, then rewrite the prompt. Use for /sharpen."
disable-model-invocation: true
---

> **中文用途导读：把任务挖深而非扩大**
>
> 适用场景：提示词已经有方向，但还不够专业、缺少判断依据或验证方法时。
>
> 具体作用：补充专业人士会检查的原始材料、方法、工具和外部验证；能实验的分歧做小原型，真正的产品和偏好抉择仍由用户决定。只改写提示词，不直接执行原任务。
>
> 预期产出：更加聚焦、有证据标准的提示词。
>
> 原版执行规则保留如下；本导读不替代原版详细流程。

I want a deeper version of this task, not a bigger one. Before rewriting it, do four things:

1. Say what a top professional in this field would do here that I'm not asking for.
2. Name the rawest material they would start from instead of what has already been digested for me.
3. Name the specific methods and tools they would use.
4. Say what, other than you or me, would show the result is right.

Then rewrite my prompt to ask for exactly that.

Have the rewritten prompt ask the agent to prototype any choice an experiment can settle and recommend an option based on what it observed. Leave product or preference choices that no experiment can settle for me to make.
