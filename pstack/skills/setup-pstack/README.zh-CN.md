# 配置各角色使用的模型（setup-pstack）

**适用场景：** 希望配置 PStack 工作模型、推理预算或修改角色分配时。

**具体作用：** 检测实际可用模型，读取当前配置，给出角色与推理档位映射，确认并验证后写入持续生效的配置规则；可进一步建议创建验证 Skill。

**预期产出：** 一套与当前工具环境相符的模型配置。

**调用示例：**

```text
/setup-pstack 把实现与审核使用的模型和推理预算分开配置。
```

> 非官方中文用途说明；完整执行规则、结构、文件路径和依赖以同目录 [SKILL.md](SKILL.md) 中保留的原版为准。不同 Agent 平台对插件工具、模型、子 Agent 和命令的支持有差异。

[上游原文（固定提交）](https://github.com/cursor/plugins/blob/21a2ea88a5d73022a8f8079f6a710399e343113b/pstack/skills/setup-pstack/SKILL.md)
