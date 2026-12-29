---
name: principle-encode-lessons-in-structure
description: "Apply when you catch yourself writing the same instruction a second time, or notice a recurring correction. Encode the rule as a lint, metadata flag, runtime check, or script instead of more text."
disable-model-invocation: true
---

> **中文用途导读：把教训编码进结构**
>
> 适用场景：发现反复写同一条提示，或用户总纠正同一件事。
>
> 具体作用：将可以强制的规则变成 lint、元数据、类型、运行检查或脚本，而不是继续增加说明文字。
>
> 预期产出：一个会主动防止同类错误的约束。
>
> 原版执行规则保留如下；本导读不替代原版详细流程。

# Encode Lessons in Structure

If the lesson needs judgment and cannot be encoded, make the instruction more prominent and add an example of the failure mode.

**Corollary:** If the fix is structural, only use the structural fix. The instruction is the symptom.
