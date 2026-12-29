# 测试行为而非实现（principle-test-behavior-not-implementation）

**适用场景：** 编写、修改、审查或保留测试。

**具体作用：** 断言使用者可以观察到的结果；内部重构而行为不变时测试应继续通过，行为破坏时测试必须失败。

**预期产出：** 不依赖内部细节、能捕获真实回归的测试。

**调用示例：**

```text
/principle-test-behavior-not-implementation 把断言内部函数调用次数改成断言用户看到的结果。
```

> 非官方中文用途说明；完整执行规则、结构、文件路径和依赖以同目录 [SKILL.md](SKILL.md) 中保留的原版为准。不同 Agent 平台对插件工具、模型、子 Agent 和命令的支持有差异。

[上游原文（固定提交）](https://github.com/cursor/plugins/blob/21a2ea88a5d73022a8f8079f6a710399e343113b/pstack/skills/principle-test-behavior-not-implementation/SKILL.md)
