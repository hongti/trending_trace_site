# vllm-project/vllm — 动态追踪

> 生成时间: 2026-12-10 22:46 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm** 近期动态的中文摘要：

### 📦 Release (发布)
*本次提供的数据中未包含 Release 相关动态。*

### 🐛 Issue (问题)
*本次提供的数据中未包含 Issue 相关动态。*

### 🔧 Pull Request (合并请求)
本次 PR 活动主要涵盖性能优化、Bug 修复、新模型/硬件支持以及文档更新，具体归纳如下：

**1. 性能优化与新特性**
*   **ROCm 性能提升** (#73398): 将小内核融合集成到 ROCm 插件中（从 MI300X 环境移植），以优化性能。
*   **DeepSeek-V4.1 性能优化** (#73392): 为 Hopper (SM90) 架构引入可选的 FlashMLA MegaAttention，并支持分组 FP8 输出投影，提升推理速度。
*   **Mooncake KV 传输增强** (#73395): 改进 `MooncakeConnector`，支持在 prefill 和 decode 实例间传递标准的 `kv_transfer_params`，并自动生成 `transfer_id`，从而支持无状态路由/代理。

**2. 模型与 MoE 架构支持**
*   **MXFP4 MoE 专家支持** (#73396): 允许平台插件直接注册树外的 MXFP4 MoE 专家，无需再通过 monkey-patch 修改后端。
*   **Nemotron Shortcut 模型支持** (#73391): 在 Marlin 上实现了 NVFP4 路由专家支持，这也是后续支持该模型 LoRA 的前置依赖。

**3. Bug 修复**
*   **HiSparse 修复** (#73397): 修复了开启 MTP (Multi-Token Prediction) 时，target 和 draft 行的暂存区大小分配问题。
*   **Whisper 前端修复** (#73394): 修复了 Whisper 在进行温度回退请求时，丢失数据并行 rank (`DP rank`) 的问题。
*   **调度器抢占修复** (#73393): 修复了在优先级调度发生抢占时，编码器计算预算退款未能正确保留的问题。

**4. 配置预设与文档**
*   **Ergo 预设** (#73390): 为单节点 8x B200 GPU 硬件新增了 MXFP4 配置预设。
*   **文档补充** (#73389): 新增了关于点对点 GPU 权重加载 (`modelexpress`) 和 RL rollout 容错机制的官方文档说明。

---

## 🔀 Pull Requests

### #73398 — [[ROCm][Perf] Integrate iter-29-router-small-kernel-fusion into the plugin](https://github.com/vllm-project/vllm/pull/73398)
- **作者**: mpashkovskii  **时间**: 2026-12-10 22:40 CST
- **标签**: rocm, inkling
- **摘要**: > **Draft.** Ported from the thinkingmachines/Inkling-2-Mini uplift on MI300X (vllm `v0.34.0`) onto main `355bd2373` without a GPU run on main yet. It needs my review and a GPU run on main before it leaves draft.  ## Overview  iter-29-router-small-kernel-fusion in plugin form (references/integrate.m…

### #73397 — [[Bugfix][HiSparse] Size staging for target and draft rows](https://github.com/vllm-project/vllm/pull/73397)
- **作者**: Viror-Huang  **时间**: 2026-12-10 22:40 CST
- **标签**: bug, kv-connector, hisparse
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  The HiSparse worker retains slot-mapping rows in one pinned staging buffer until `_resolve_row_mirrors()` resets the staging counter. With MTP enabled, the target forward and its draft forward can append rows to that phase before the reset, but the buff…

### #73396 — [[MoE oracle][3/N] Support out-of-tree MXFP4 MoE experts](https://github.com/vllm-project/vllm/pull/73396)
- **作者**: R3hankhan123  **时间**: 2026-12-10 22:40 CST
- **标签**: documentation, quantization
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  #68968 let platform plugins register FP8 MoE experts through `Platform.get_moe_backends()`. MXFP4 has no equivalent, so a plugin has to monkey-patch the MXFP4 backend enum, the selectors and the weight conversion code, and those patches break whenever t…

### #73395 — [[Mooncake] Return opaque kv_transfer_params from request_finished and auto-generate transfer_id](https://github.com/vllm-project/vllm/pull/73395)
- **作者**: CAICAIIs  **时间**: 2026-12-10 22:22 CST
- **标签**: documentation, kv-connector, mooncake
- **摘要**: ## Purpose  Enable `MooncakeConnector` (in default `"request"` mode) to support the standard opaque `kv_transfer_params` handoff between prefill and decode instances, so stateless routers/proxies can send `kv_transfer_params={"do_remote_decode": True}` to prefill and forward the returned `kv_transfe…

### #73394 — [[Bugfix][Frontend] Keep the DP rank on Whisper temperature fallback requests](https://github.com/vllm-project/vllm/pull/73394)
- **作者**: dundysm  **时间**: 2026-12-10 22:19 CST
- **标签**: bug, frontend
- **摘要**: ### Motivation  #67001 made speech-to-text pass the `X-data-parallel-rank` header through to `engine_client.generate`. #58274 then added a temperature fallback path for greedy transcription, and that call to `generate_with_temperature_fallback` forwards `lora_request` and `trace_headers` but not `da…

### #73393 — [[Bugfix][Scheduler] Preserve encoder budget refunds on preemption](https://github.com/vllm-project/vllm/pull/73393)
- **作者**: Lodpixel  **时间**: 2026-12-10 22:18 CST
- **标签**: bug, scheduler
- **摘要**: ### Motivation  With priority scheduling, a request can miss a scheduling step even when enough encoder compute budget is available. `Scheduler.schedule()` plans a running request's encoder work before allocating its KV blocks. If KV allocation preempts another request already scheduled in the same …

### #73392 — [[Perf][DSv4.1][SM90] Add opt-in FlashMLA MegaAttention with grouped FP8 output projection](https://github.com/vllm-project/vllm/pull/73392)
- **作者**: capt1an  **时间**: 2026-12-10 22:18 CST
- **标签**: documentation, performance, ci/build, deepseek, nvidia
- **摘要**: ## Summary  Enable `--attention-backend FLASHMLA_MEGA_ATTN_DSV41` for DeepSeek-V4.1-Flash on Hopper. The companion FlashMLA PR supplies the fused prefill and decode kernels. This PR connects them to vLLM and adds the CUTLASS W8A8 `wo_a` projection that consumes their K128-scaled FP8 output. [FlashML…

### #73391 — [[Model] Nemotron Shortcut: NVFP4 routed experts on Marlin](https://github.com/vllm-project/vllm/pull/73391)
- **作者**: danisereb  **时间**: 2026-12-10 22:17 CST
- **标签**: nemotron-shortcut
- **摘要**: ### Motivation  **This PR is required for LoRA support for Nemotron Shortcut (follow-up PR).**  Nemotron Shortcut's NVFP4 routed experts run only on FlashInfer's CuTe-DSL MoE, which implements the model's clamped ReLU² (`relu2(c * tanh(x / c))`) but not MoE LoRA. vLLM's Marlin experts apply MoE LoRA…

### #73390 — [[Recipe] Ergo: add a B200 TP8/EP8 preset](https://github.com/vllm-project/vllm/pull/73390)
- **作者**: ssaketh-ch  **时间**: 2026-12-10 22:15 CST
- **标签**: recipe
- **摘要**: ### Motivation  The [Ergo recipe](https://recipes.vllm.ai/Amazon-FMR/Ergo) has no profile for a single node with eight B200 GPUs. This adds the MXFP4 configuration that served successfully on that hardware. The original recipe in #71113 covers other hardware, and the open pull request search found n…

### #73389 — [[Doc] Document peer-to-peer weight loading and RL rollout fault tolerance](https://github.com/vllm-project/vllm/pull/73389)
- **作者**: aoshen02  **时间**: 2026-12-10 22:10 CST
- **标签**: documentation
- **摘要**: ### Motivation  vLLM already supports peer-to-peer GPU weight loading at startup via `--load-format modelexpress` (`ModelExpressModelLoader`), and with direct in-place weight reload enabled by default (#71565), this composes out of the box with native weight-transfer backends such as `--weight-trans…
