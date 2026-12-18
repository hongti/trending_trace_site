# verl-project/verl-recipe — 动态追踪

> 生成时间: 2026-12-18 13:48 CST

## AI 总结

以下是 **verl-project/verl-recipe** 仓库近期动态的中文摘要：

### 🚀 Pull Request 动态
本期共有 3 个重要的 PR，主要聚焦于新增大模型训练配方、沙盒工具以及底层架构重构：

1. **新增 Qwen4 MoE 全参数 SFT 配方 (#207)**
   - **亮点**：引入了针对 Qwen4 MoE 的文本监督微调（SFT）配方。该特性支持打包的 W4A4 路由专家以及可独立选择的 FP8 投影，并复用了 verl 现有的对数概率和 SFT loss 函数，提供了高效低精度的微调方案。

2. **重构 Dynamo rollout 插件，实现“零猴子补丁” (#206)**
   - **亮点**：对 `recipe/dynamo` 进行了深度重构，将其改造为一个极简的、**零猴子补丁**的 rollout 插件，适配 `verl` V1 (`verl.trainer.main_ppo`)。目前支持 Dynamo 1.7.0、vLLM 0.34.0 以及 SGLang 0.5.20+，提升了系统的模块化与兼容性。

3. **ReTool 引入 BlinkVM 代码执行沙盒 (#208)**
   - **亮点**：为 ReTool 的 `code_interpreter` 工具添加了 [BlinkVM](https://blinkvm.dev) 作为代码执行后端，并新增了 `CustomBlinkVMSandboxTool` 及相关配置，丰富了代码解释器的沙盒环境选择。

---

### 📝 Issue 动态
近期暂无公开的 Issue 讨论。

---

### 🏷️ Release 动态
近期未发布新版本。

---

## 🔀 Pull Requests

### #208 — [[retool] feat: add BlinkVM sandbox tool and config](https://github.com/verl-project/verl-recipe/pull/208)
- **作者**: kaijiabo  **时间**: 2026-12-18 07:38 CST
- **摘要**: ### What does this PR do?  Adds a [BlinkVM](https://blinkvm.dev) code-execution backend for ReTool's `code_interpreter` tool: `retool/blinkvm_sandbox_tool.py` (`CustomBlinkVMSandboxTool`, a `BaseTool` on the async `blinkvm` SDK), `retool/blinkvm_tool_config.yaml`, offline tests and a short README se…

### #207 — [[recipe] feat: add full-parameter Qwen4 MoE SFT with packed FP4 experts](https://github.com/verl-project/verl-recipe/pull/207)
- **作者**: zhangdw156  **时间**: 2026-12-17 17:06 CST
- **摘要**: ### What does this PR do?  Adds a Qwen4 MoE text SFT recipe with packed W4A4 routed experts and independently selectable FP8 projections. It uses the existing verl log-probability and SFT loss functions with globally normalized completion targets. The recipe owns model construction, a one-dimensiona…

### #206 — [[dynamo] refactor: minimal zero-monkeypatch rollout plugin on Dynamo 1.7](https://github.com/verl-project/verl-recipe/pull/206)
- **作者**: sophiayyya  **时间**: 2026-12-17 15:33 CST
- **摘要**: ## Summary  Refactors `recipe/dynamo` into a minimal, **zero-monkeypatch** rollout plugin for `verl` V1 (`verl.trainer.main_ppo`) targeting **Dynamo 1.7.0** with **vLLM 0.34.0** and **SGLang 0.5.20+**.  Following the Slime integration style, the recipe now registers solely through `verl`'s two offic…
