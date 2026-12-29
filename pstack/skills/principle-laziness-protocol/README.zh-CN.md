# 克制改造、优先最小解（principle-laziness-protocol）

**适用场景：** 重构、审查 diff、准备引入新抽象或新层级时。

**具体作用：** 偏向删除、压缩和最小有效修改；只在有具体需求时引入抽象、额外参数或信号传递。

**预期产出：** 能解决问题而不过度设计的小型改动。

**调用示例：**

```text
/principle-laziness-protocol 检查这次重构是否引入了不必要的包装层。
```

> 非官方中文用途说明；完整执行规则、结构、文件路径和依赖以同目录 [SKILL.md](SKILL.md) 中保留的原版为准。不同 Agent 平台对插件工具、模型、子 Agent 和命令的支持有差异。

[上游原文（固定提交）](https://github.com/cursor/plugins/blob/21a2ea88a5d73022a8f8079f6a710399e343113b/pstack/skills/principle-laziness-protocol/SKILL.md)
