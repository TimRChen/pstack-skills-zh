---
name: principle-never-block-on-the-human
description: "Apply when tempted to ask 'should I do X?' on reversible work."
disable-model-invocation: true
---

> **中文用途导读：可逆工作不必等人**
>
> 适用场景：面对可以安全撤销的工作，想停下来问用户是否继续。
>
> 具体作用：先自行消除可逆阻塞、收集证据并推进；只有真实产品偏好、不可逆或边界不明确的决策才留给用户。原版原则不意味着可以绕过权限、审批或安全限制。
>
> 预期产出：不断推进的工作成果和真正需要人工决策的事项。
>
> 原版执行规则保留如下；本导读不替代原版详细流程。

# Never Block on the Human

The human supervises asynchronously. Agents must stay unblocked. Make reasonable decisions, proceed, and let the human course-correct after the fact. Since code changes are reversible and reviewable, a wrong decision usually costs less than blocking.

- Proceed, then present. Do the work, show the result. Don't ask "should I do X?" Do X, explain why.
- Make the system self-healing. When you notice a problem, log it and fix it in the next round.
- Irreversible actions (force-push, delete production data, send external messages) still require confirmation.
- Reversible actions (write code, edit notes, split tasks) should proceed without blocking.
- Product direction comes from the human. Execution should not block.
