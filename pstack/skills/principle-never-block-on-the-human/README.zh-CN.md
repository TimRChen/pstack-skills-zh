# 可逆工作不必等人（principle-never-block-on-the-human）

**适用场景：** 面对可以安全撤销的工作，想停下来问用户是否继续。

**具体作用：** 先自行消除可逆阻塞、收集证据并推进；只有真实产品偏好、不可逆或边界不明确的决策才留给用户。原版原则不意味着可以绕过权限、审批或安全限制。

**预期产出：** 不断推进的工作成果和真正需要人工决策的事项。

**调用示例：**

```text
/principle-never-block-on-the-human 自己先完成可逆验证，把有风险的决定留给我。
```

> 非官方中文用途说明；完整执行规则、结构、文件路径和依赖以同目录 [SKILL.md](SKILL.md) 中保留的原版为准。不同 Agent 平台对插件工具、模型、子 Agent 和命令的支持有差异。

[上游原文（固定提交）](https://github.com/cursor/plugins/blob/21a2ea88a5d73022a8f8079f6a710399e343113b/pstack/skills/principle-never-block-on-the-human/SKILL.md)
