---
name: principle-boundary-discipline
description: "Apply when wiring validation, error handling, or framework adapters. Concentrate guards at system boundaries (CLI, config, network, external APIs); trust internal types and keep business logic in pure functions."
disable-model-invocation: true
---

> **中文用途导读：系统边界纪律**
>
> 适用场景：编写校验、异常处理、CLI、配置、网络或框架适配器。
>
> 具体作用：将输入解析、校验、外部错误转换集中在边界；内部依赖可信类型，将业务逻辑保持为简单纯函数，避免每一层都防御同一问题。
>
> 预期产出：清晰的输入边界和少重复校验的业务逻辑。
>
> 原版执行规则保留如下；本导读不替代原版详细流程。

# Boundary Discipline

Validate, narrow types, and handle errors where data crosses a system boundary (CLI args, config files, external APIs, network). Inside, trust the types: no re-validation and no redundant nil checks. Parse raw data into domain types at the boundary, and keep transport and framework types out of the public surface. Business logic lives in pure functions with no framework dependencies. The shell that calls them is thin.

Two tests. Is this data crossing a boundary right now? If not, the validation is redundant. Can this be a pure function the shell just calls? If yes, extract it.
