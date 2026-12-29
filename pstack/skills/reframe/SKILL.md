---
name: reframe
description: "Teach the expert words for what the operator is building, borrow words from neighboring fields that solved the same problem, then rewrite their description with them. Use for /reframe."
disable-model-invocation: true
---

> **中文用途导读：用专业概念重构问题**
>
> 适用场景：知道想解决什么，却说不清该领域的术语或没找到准确的问题定义时。
>
> 具体作用：从用户表述与项目资料提炼问题，区分可能的解释并选择最可能者；补充有真实项目依据的关键术语，借鉴邻近学科并指出类比边界，最后重写描述。
>
> 预期产出：更准确的专业词汇、参照项目与改写后的需求。
>
> 原版执行规则保留如下；本导读不替代原版详细流程。

Teach the operator the expert words for what they are building. Start from their own files, code and description, not a summary.

If their description could name more than one problem, first list the two or three problems it could be, each with the one term that names it and the sign that would tell it apart from the others. Then teach the words for the most likely one and say why you picked it.

1. Give 8 to 12 terms, ranked by how much each would change what gets built. For each, give the word and its meaning in one plain sentence, the part of their description it names, one real project, paper or system that uses it that way, with a link, and what it lets them ask an agent for.
2. Pick 2 or 3 neighboring fields that solved the same shape of problem under other names. For each, say what carries over, where the analogy breaks, and which terms come back.
3. Name what they didn't mention but should care about.
4. Rewrite their description with the new words.

Open every link and confirm it uses the term that way. Cut any citation you can't confirm. No padding.
