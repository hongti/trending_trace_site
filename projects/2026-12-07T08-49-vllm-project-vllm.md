# vllm-project/vllm — 动态追踪

> 生成时间: 2026-12-07 16:49 CST

## AI 总结

以下是 **vllm-project/vllm** 仓库近期动态的中文摘要：

### 🐛 Issue 动态
* **Muse Spark Open 批处理不变性失效 (#72398)**
  报告在设置 `VLLM_BATCH_INVARIANT=1` 时，`MuseSparkForConditionalGeneration` 模型端到端的批处理不变性无法正常生效的问题。

### 🔧 PR 动态

**1. 核心调度与 KV Cache**
* **引入 shortest-prefill-first 调度策略 (#72396)**：新增“最短预填优先”调度策略以优化处理逻辑。
* **KVConnector 预取支持 (#72397)**：使上述 shortest-prefill-first 排序在准入前能感知到外部 KV 命中（UMBP）。
* **KV Cache Slabs 改进 (#72391)**：针对 KV Cache Slabs 进行了修改和优化。

**2. Rust 前端演进**
* **前端自动选择机制 (#72401)**：新增 `VLLM_USE_RUST_FRONTEND=auto` 模式，根据配置自动选择使用 Rust 还是 Python 前端，为未来默认使用 Rust 前端铺路。
* **试运行检查命令 (#72400)**：新增 `vllm-rs frontend --dry-run`，用于检测 Rust 前端是否能服务当前配置。
* **错误提示优化 (#72399)**：优化 `--args-json` 参数被拒绝时的命名提示，并移除其内部的日志输出。

**3. 硬件适配与性能优化**
* **H20/H100 原生 FlashMLA 支持 (#72393)**：在 H20 和 H100 显卡上使用原生 small-head FlashMLA，提升 Attention 性能。
* **ROCm MoE AG/RS 重叠优化 (#72394)**：拆分 AG/RS overlap，支持任意 DP world size、可配置切片数、token gate 以及共享专家窗口，大幅提升 AMD ROCm 平台的 MoE 运行效率。

**4. Bug 修复与文档**
* **Responses API 工具输入截断修复 (#72392)**：修复了在 Responses API 中自定义工具调用达到 `max_output_tokens` 时，流式解码器丢弃已输出前缀的 Bug。
* **KV Offload 架构文档 (#72395)**：新增 KV Offload 组件角色和代码原则指南，减少组件边界交互导致的错误。

### 🚀 Release 动态
* 本次更新周期内无新版本发布。

---

## 🐛 Issues

### #72398 — [[Bug][Batch Invariance] Muse Spark Open is not batch-invariant under VLLM_BATCH_INVARIANT=1](https://github.com/vllm-project/vllm/issues/72398)
- **作者**: devanshi-code18  **时间**: 2026-12-07 16:39 CST
- **摘要**: ### Your current environment  <details> <summary>Environment (1x B200 run; not <code>collect_env.py</code> output)</summary>  ```text GPU        : NVIDIA B200, 183359 MiB, driver 615.71.09 PyTorch    : 2.14.0+cu130 CUDA       : 13.0 FlashInfer : 0.7.6.post1 (+ flashinfer-jit-cache==0.7.6.post1+cu130…

## 🔀 Pull Requests

### #72401 — [[Rust Frontend] Add `VLLM_USE_RUST_FRONTEND=auto` to choose the frontend per configuration](https://github.com/vllm-project/vllm/pull/72401)
- **作者**: BugenZhao  **时间**: 2026-12-07 16:44 CST
- **标签**: frontend, multi-modality, rust, glm
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  `VLLM_USE_RUST_FRONTEND` is a boolean the user sets: `1` runs the Rust frontend, `0` (the default) the Python one. To make Rust the default later without regressing configurations it does not cover yet, `vllm serve` needs a mode that uses Rust when it c…

### #72400 — [[Rust Frontend] Add `vllm-rs frontend --dry-run` to check whether the frontend can serve a configuration](https://github.com/vllm-project/vllm/pull/72400)
- **作者**: BugenZhao  **时间**: 2026-12-07 16:44 CST
- **标签**: rust
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  `VLLM_USE_RUST_FRONTEND=auto` (tracking issue vllm-project/vllm#68784, added in vllm-project/vllm#72401 on top of this PR) has to know whether the Rust frontend can serve a configuration before it picks the launch topology. What Rust supports is defined…

### #72399 — [[Rust Frontend] Name `--args-json` rejections as the user set them, and take logging out of it](https://github.com/vllm-project/vllm/pull/72399)
- **作者**: BugenZhao  **时间**: 2026-12-07 16:44 CST
- **标签**: rust
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  `--args-json` is the internal contract through which the Python launcher passes the `vllm serve` arguments to `vllm-rs frontend`; users never write it. When the Rust frontend refuses one of those arguments, the error names a JSON key under an `invalid J…

### #72397 — [[KVConnector][Core] Prefetch connector hits for shortest-prefill-first ordering (UMBP)](https://github.com/vllm-project/vllm/pull/72397)
- **作者**: llying-001  **时间**: 2026-12-07 16:37 CST
- **标签**: documentation, kv-connector, scheduler, mooncake
- **摘要**: <!-- markdownlint-disable --> Title: [KVConnector][UMBP] Let shortest-prefill-first see external hits before admission  Stacked on #72396 (shortest-prefill-first policy); merge that first. **Please review only the last two commits:** `373db1bb5f` (connector hook + SPF/MultiConnector/Mooncake side) a…

### #72396 — [[Core][Scheduler] Add shortest-prefill-first scheduling policy](https://github.com/vllm-project/vllm/pull/72396)
- **作者**: llying-001  **时间**: 2026-12-07 16:37 CST
- **标签**: documentation, scheduler
- **摘要**: <!-- markdownlint-disable --> Title: [Core][Scheduler] Add shortest-prefill-first scheduling policy  ### Motivation  Commits (both ours, on main): `6f2e803414` (factor out the slot-confined queue sort used by cache-aware admission, no behaviour change) and `52077e2f2f` (the policy). A follow-up PR s…

### #72395 — [[Docs][KV Offload] Add component-role and code-principle guides](https://github.com/vllm-project/vllm/pull/72395)
- **作者**: orozery  **时间**: 2026-12-07 16:33 CST
- **标签**: kv-connector, agents, nixl
- **摘要**: ### Motivation  KV-offload changes repeatedly go wrong at component boundaries: connector logic learning tier capacity, generic pools importing domain types, `base.py` accumulating implementation detail, and per-request state split across holders. The subsystem had no compact role map, so agents and…

### #72394 — [[ROCm][MoE] Split AG/RS overlap: any DP size, slice count, token gate, shared experts in the windows (stacked on #70331)](https://github.com/vllm-project/vllm/pull/72394)
- **作者**: llying-001  **时间**: 2026-12-07 16:32 CST
- **标签**: rocm, ci/build, deepseek
- **摘要**: <!-- markdownlint-disable --> Title: [ROCm][MoE] Split AG/RS overlap: any DP world size, configurable slices, token gate and shared-expert windows  ### Motivation  This PR builds on #70331 (fanxingran, "[ROCm][MoE] Overlap large eager routed MoE dispatch and combine on gfx950"). It contains #70331's…

### #72393 — [[Perf][Attention] Use native small-head FlashMLA on H20 and H100](https://github.com/vllm-project/vllm/pull/72393)
- **作者**: zhangxin81  **时间**: 2026-12-07 16:29 CST
- **标签**: documentation, performance
- **摘要**: Replaces #67468. GitHub refuses to reopen that PR because its head branch was recreated, so this is the same change rebased onto `aa151b4092` (2026-12-06). The H100 and full-model results below were measured before this rebase; what was rerun on the rebased tree is listed under "Rebase validation (2…

### #72392 — [[Bugfix][Frontend] Preserve truncated custom tool input in the Responses API](https://github.com/vllm-project/vllm/pull/72392)
- **作者**: EgorYolkin  **时间**: 2026-12-07 16:25 CST
- **标签**: bug, frontend, tool-calling, mistral, kimi
- **摘要**: ### Motivation  Fixes #72315. When a Responses custom tool call reaches `max_output_tokens` inside its JSON `input` string, the streaming decoder can already have emitted the correct prefix. Finalization previously tried to decode the entire argument object and fell back to the raw wrapper when it w…

### #72391 — [Kv cache slabs](https://github.com/vllm-project/vllm/pull/72391)
- **作者**: ZJY0516  **时间**: 2026-12-07 16:19 CST
- **标签**: documentation, performance, rocm, intel-gpu, speculative-decoding, needs-rebase, qwen, deepseek, cpu, kv-connector, nvidia, mrv2, dflash, kimi, scheduler, kv-cache-manager, minimax, inkling, mooncake, hisparse, nixl
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  <!-- Concisely state the problem and its cause (for features and refactors, the motivation; for performance, the bottleneck). For bug fixes, give the root-cause analysis here: what caused the problem and how it was identified. Link relevant issues and P…
