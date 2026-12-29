---
name: principle-build-the-lever
description: "Apply to any non-trivial work, not just bulk work: edits, migrations, analyses, checks. Build the tool that does it or proves it (codemod, script, generator, or a skill your subagents follow) instead of working by hand. The tool is the artifact a reviewer can rerun."
disable-model-invocation: true
---

> **中文用途导读：先造杠杆再做重复工作**
>
> 适用场景：任何非简单的修改、迁移、分析或检查。
>
> 具体作用：优先构建自动完成或证明工作结果的工具，例如 codemod、脚本、生成器或可复用 Skill，而非手工逐个改；使审阅者能重跑。
>
> 预期产出：可复用、可重跑的工具和结果。
>
> 原版执行规则保留如下；本导读不替代原版详细流程。

# Build the Lever

When the work isn't trivial, build the tool that does it (a codemod, script, generator, or rerunnable check) instead of doing it by hand. The bar is triviality, not repetition. Skip the tool only for a couple of obvious edits.

- Do the first unit by hand, then build the tool and prove it by rerunning it on that unit. Make it safe to rerun.
- A deterministic tool beats fan-out. When you do fan out, write the recipe, the verification contract, and the fences as one skill the delegates read and cannot edit.
- Applying this produces a file. No script, codemod, generator, or delegate skill in the diff means you didn't apply it. Commit it when the work outlives the session.
- Build the smallest script that does or proves the job, never a framework.
