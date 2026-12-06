# vllm-project/vllm — 动态追踪

> 生成时间: 2026-12-06 16:01 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm** 近期动态的简洁摘要：

### 🛠️ Pull Requests (PR)
本次 PR 动态主要围绕 **Rust 前端架构重构**、**内核 Bug 修复** 以及 **前端功能扩展** 展开：

1. **Rust 前端架构重构（核心亮点）**
   - **注册机制解耦**：引入 `ModelRegistry` 和 `MultimodalRegistry`，将解析器、渲染器、tiktoken 模式及多模态规范从原先的全局硬编码状态改为通过注册表统一管理（#72173, #72174）。
   - **模块拆分**：将内置模型族及其解析器迁移至全新的 `vllm-models` crate 中，使下游 crate 能够以相同方式注册，提升代码模块化与可扩展性（#72175, #72176）。
   - **测试基准清理**：从 `vllm-parser` 的 bench 测试中移除了不再使用的 smg 解析器对比（#72172）。

2. **新特性与功能增强**
   - **Rust 前端**：支持半精度 embedding 输出（#72181）。
   - **Liquid d1 模型**：在问题选项超过 26 个时，原生支持两位数代码编码，将最大 choices 数量提升至 100 个（#72180）。

3. **Bug 修复**
   - **Linear 内核调度**：修复了 `--linear-backend` 中 provider kernels 映射缺失以及 fallback 过滤错误的问题（#72178）。
   - **MoE 配置失效**：修复了 H100 Triton `fused_moe` 的 4 个 JSON 配置因带有无效 `dtype=` 后缀而无法被读取的问题，并新增了静态校验测试以防回归（#72177）。

4. **CI/测试**
   - 为 Intel GPU (XPU) 的夜间测试增加了更多测试用例（#72179）。

---
### 🐛 Issues
本次提供的数据中无近期 Issue 动态。

### 🚀 Release
本次提供的数据中无近期 Release 动态。

---

## 🔀 Pull Requests

### #72181 — [[Rust Frontend] Support half-precision embedding output](https://github.com/vllm-project/vllm/pull/72181)
- **作者**: taneem-ibrahim  **时间**: 2026-12-06 15:59 CST
- **标签**: rust
- **摘要**: ## Purpose  Stacked on [#54648](https://github.com/vllm-project/vllm/pull/54648), against its upstream `bz/embedding-support` branch. That endpoint hard-codes a rejection for every `embed_dtype` except `float32`, and its Base64 encoder always serializes four bytes per component. The Python frontend …

### #72180 — [[Frontend] Support up to 100 choices on Liquid d1](https://github.com/vllm-project/vllm/pull/72180)
- **作者**: taneem-ibrahim  **时间**: 2026-12-06 15:59 CST
- **标签**: documentation, frontend
- **摘要**: ## Purpose  Liquid d1-3B's native choice encoder switches from letters to two-digit codes when a question has more than 26 ordinary named options. vLLM inherited the generic A–Z limit and rejected the request before inference. Its prompt builder also zipped options with the 26 generic labels, so rai…

### #72179 — [[XPU][CI] Add more case in Intel GPU nightly test](https://github.com/vllm-project/vllm/pull/72179)
- **作者**: zxd1997066  **时间**: 2026-12-06 15:34 CST
- **标签**: intel-gpu, ci/build
- **摘要**: Add more case in Intel GPU nightly test

### #72178 — [[Bugfix][Kernel] Fix --linear-backend kernel map omissions and fallback filtering](https://github.com/vllm-project/vllm/pull/72178)
- **作者**: gwokhou  **时间**: 2026-12-06 14:56 CST
- **标签**: bug
- **摘要**: ### Motivation  Two `--linear-backend` dispatch bugs in `vllm/model_executor/kernels/linear/__init__.py` break explicit backend overrides:  - **Missing provider kernels in `_LINEAR_BACKEND_KERNEL_MAP`:** `AiterHipbMMPerTokenFp8ScaledMMLinearKernel` (top-priority ROCm per-token/per-channel (PTPC) FP8…

### #72177 — [[Bugfix][Kernel] Fix unreachable fused_moe config filenames and add static validation test](https://github.com/vllm-project/vllm/pull/72177)
- **作者**: gwokhou  **时间**: 2026-12-06 14:55 CST
- **标签**: bug, ci/build, cpu
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  Four H100 Triton `fused_moe` JSON configs in `vllm/model_executor/layers/fused_moe/configs/` carry invalid `dtype=` suffixes (`dtype=bf16` from #26268; `dtype=float8` from #25858) that `_get_config_dtype_str()` never emits. Because no static test valida…

### #72176 — [[Rust Frontend] Move the model-family parsers into `vllm-models`](https://github.com/vllm-project/vllm/pull/72176)
- **作者**: BugenZhao  **时间**: 2026-12-06 14:43 CST
- **标签**: ci/build, tool-calling, llama, qwen, deepseek, gpt-oss, mistral, rust, kimi, glm, minimax, inkling, cohere, agents, beam
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  After the parent PR, the families own their renderers, multimodal specs, and registration rows, but their parser types still live in `vllm-parser`, next to the parser traits and building blocks. This PR moves them, so `vllm-parser` keeps only model-agno…

### #72175 — [[Rust Frontend] Move the built-in model families into a new `vllm-models` crate](https://github.com/vllm-project/vllm/pull/72175)
- **作者**: BugenZhao  **时间**: 2026-12-06 14:43 CST
- **标签**: llama, qwen, deepseek, gpt-oss, mistral, rust, kimi, glm, minimax, inkling, cohere, agents
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  With the registries in place, the built-in model families can register the same way a downstream crate would. They still live in the generic crates, mixed with model-agnostic code: `vllm-chat` holds native renderers, multimodal specs, and the registrati…

### #72174 — [[Rust Frontend] Replace the multimodal model tables with a `MultimodalRegistry`](https://github.com/vllm-project/vllm/pull/72174)
- **作者**: BugenZhao  **时间**: 2026-12-06 14:43 CST
- **标签**: rust
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  After the parent PR, parsers, renderers, and tiktoken patterns are registered into a `ModelRegistry`, but the local multimodal specs, model type aliases, and default item limits are still `static` tables in `vllm-chat`'s `multimodal/models.rs`. So a bin…

### #72173 — [[Rust Frontend] Select parsers, renderers, and tiktoken patterns through a `ModelRegistry`](https://github.com/vllm-project/vllm/pull/72173)
- **作者**: BugenZhao  **时间**: 2026-12-06 14:43 CST
- **标签**: llama, qwen, deepseek, gpt-oss, mistral, rust, kimi, glm, minimax, inkling, cohere, beam
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  The Rust frontend picks model-specific behavior from process-wide state inside the generic crates: parsers through `global()` factories, renderers through the closed `RendererSelection` enum with per-`model_type` branches, and the tiktoken BPE pattern t…

### #72172 — [[Rust Frontend] Drop the smg parser comparison from the `vllm-parser` benches](https://github.com/vllm-project/vllm/pull/72172)
- **作者**: BugenZhao  **时间**: 2026-12-06 14:43 CST
- **标签**: llama, qwen, deepseek, rust, kimi, glm, minimax
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  Eight `vllm-parser` benches also measure smg's `tool-parser` implementations of the same formats. We no longer use that comparison: parser regressions are judged against our own earlier revisions through criterion baselines. The two dev-dependencies beh…
