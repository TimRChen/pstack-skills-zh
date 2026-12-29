# 用领域模型表达业务（principle-model-the-domain）

**适用场景：** 状态逻辑分支很多，多个文件重复假设相同数据形状时。

**具体作用：** 从业务概念、状态、事件、关系和不变量建模，让代码直接表达真实领域，而不是靠散落的条件分支维护隐含规则。

**预期产出：** 体现领域语义的类型、状态和业务操作。

**调用示例：**

```text
/principle-model-the-domain 将订单状态机表示成明确的领域模型。
```

> 非官方中文用途说明；完整执行规则、结构、文件路径和依赖以同目录 [SKILL.md](SKILL.md) 中保留的原版为准。不同 Agent 平台对插件工具、模型、子 Agent 和命令的支持有差异。

[上游原文（固定提交）](https://github.com/cursor/plugins/blob/21a2ea88a5d73022a8f8079f6a710399e343113b/pstack/skills/principle-model-the-domain/SKILL.md)
