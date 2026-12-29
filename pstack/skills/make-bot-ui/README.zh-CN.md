# 用网页操控 Grok Bot（make-bot-ui）

**适用场景：** 希望制作按钮、仪表盘或网页，通过 webhook 唤醒 Grok Bot。

**具体作用：** 创建 webhook routine，管理 URL 与 sender key，安全地完成用户需要的密钥交接；在当前电脑托管界面，可按环境配置 Tailscale 暴露，并处理唤醒请求。依赖 Grok Bot 和相应工具。

**预期产出：** 可触发 Bot 的自定义 UI、webhook 配置及连接说明。

**调用示例：**

```text
/make-bot-ui 为 Bot 做一个能触发固定任务的控制面板。
```

> 非官方中文用途说明；完整执行规则、结构、文件路径和依赖以同目录 [SKILL.md](SKILL.md) 中保留的原版为准。不同 Agent 平台对插件工具、模型、子 Agent 和命令的支持有差异。

[上游原文（固定提交）](https://github.com/cursor/plugins/blob/21a2ea88a5d73022a8f8079f6a710399e343113b/pstack/skills/make-bot-ui/SKILL.md)
