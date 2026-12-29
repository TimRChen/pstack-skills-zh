# 生成个人工作方式 Skill（automate-me）

**适用场景：** 希望 Agent 理解并复用自己的偏好、习惯和工作方式，而不是重复解释。

**具体作用：** 检查是否已有个人 -mode Skill，经允许从实际对话和用户补充提取证据；聚类偏好，起草或修订 Skill，用 create-skill 和 unslop 等流程打磨并确认落地。

**预期产出：** 一份个性化的工作模式 Skill，可持续修订。

**调用示例：**

```text
/automate-me 总结我写需求和评审代码的习惯，做成个人模式。
```

> 非官方中文用途说明；完整执行规则、结构、文件路径和依赖以同目录 [SKILL.md](SKILL.md) 中保留的原版为准。不同 Agent 平台对插件工具、模型、子 Agent 和命令的支持有差异。

[上游原文（固定提交）](https://github.com/cursor/plugins/blob/21a2ea88a5d73022a8f8079f6a710399e343113b/pstack/skills/automate-me/SKILL.md)
