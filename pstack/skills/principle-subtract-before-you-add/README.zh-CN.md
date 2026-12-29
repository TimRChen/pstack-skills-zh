# 先减法再加法（principle-subtract-before-you-add）

**适用场景：** 即将添加、重构或重写功能。

**具体作用：** 先除掉死代码、重复校验和无意义引用，再在更简单的基础上添加或修改功能。

**预期产出：** 更小、更清晰的实现底座。

**调用示例：**

```text
/principle-subtract-before-you-add 新增任务类型前先清理无用的旧适配层。
```

> 非官方中文用途说明；完整执行规则、结构、文件路径和依赖以同目录 [SKILL.md](SKILL.md) 中保留的原版为准。不同 Agent 平台对插件工具、模型、子 Agent 和命令的支持有差异。

[上游原文（固定提交）](https://github.com/cursor/plugins/blob/21a2ea88a5d73022a8f8079f6a710399e343113b/pstack/skills/principle-subtract-before-you-add/SKILL.md)
