# 修复根因（principle-fix-root-causes）

**适用场景：** 调试缺陷、失败或异常状态。

**具体作用：** 将症状追到系统首次偏离正确状态的位置，在源头修复；只有被处理状态确实合法时，额外防御才算合理修复。

**预期产出：** 首个异常点、根因修复及复现验证。

**调用示例：**

```text
/principle-fix-root-causes 找出请求重复创建的第一个错误环节。
```

> 非官方中文用途说明；完整执行规则、结构、文件路径和依赖以同目录 [SKILL.md](SKILL.md) 中保留的原版为准。不同 Agent 平台对插件工具、模型、子 Agent 和命令的支持有差异。

[上游原文（固定提交）](https://github.com/cursor/plugins/blob/21a2ea88a5d73022a8f8079f6a710399e343113b/pstack/skills/principle-fix-root-causes/SKILL.md)
