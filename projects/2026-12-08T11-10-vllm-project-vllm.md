# vllm-project/vllm — 动态追踪

> 生成时间: 2026-12-08 19:10 CST

## AI 总结

以下是 **vllm-project/vllm** 仓库近期动态的中文摘要：

### 🚀 Release（版本发布）
- **v0.35.0 正式发布**
  - **版本亮点**：本次版本包含了来自 571 位贡献者（其中 193 位为新加入）的 1709 次提交。
  - **重磅新特性**：**Kimi K3.1 Pro** 模型现已全面支持部署与服务化。

### 💡 Issue（议题讨论）
- **#72776 社区插件提案：4-bit 分页 KV-Cache 与动态块稀疏 GQA 后端**
  - 作者提出了一款适用于 vLLM V1 的树外注意力插件（`paged-k4v4`）。该插件结合了非对称 4-bit 分页 KV 缓存量化（按页/按通道）与动态块稀疏 GQA 后端（基于 Triton 编写），旨在进一步优化显存占用与推理性能。

### 🔧 Pull Request（代码合并请求）

**1. 前端与 Rust 集成**
- **#72769 默认采用 `auto` 模式启用 Rust 前端**：将 `VLLM_USE_RUST_FRONTEND` 的默认值设为 `auto`，系统会自动判断配置是否兼容，若兼容则优先使用 Rust 前端运行 `vllm serve`。
- **#72779 保留最终 assistant 回合的 tool calls**：修复了 Rust 前端在 `/v1/messages` 接口下，当最终 assistant 回合包含文本时，错误截断 `tool_use` 块的问题。
- **#72777 拒绝 render 接口的 `use_beam_search`**：修复了 `/v1/*/render` 接口原先对 `use_beam_search: true` 返回 HTTP 200 并静默丢弃参数的 Bug，现在会正确拒绝该请求。

**2. 性能优化与核心调度**
- **#72774 优化 SWA 块回收与延迟机制**：引入了感知完成度的滑动窗口注意力（SWA）区块回收和感知容量的延迟机制，在保证 GPU 消耗安全的前提下修复了异步调度中的冲突问题。
- **#72775 提升 MoE 性能**：为 H20-3e 和 RTX PRO 5000 显卡在部署 `Qwen3.8-Flash-Next-FP8` 时，新增了调优后的 FP8 `[32,32]` fused_moe 配置，提升了张量并行（TP=4）下的性能。

**3. 关键 Bug 修复**
- **#72778 KV Offload 修复**：修复了 ARC 缓存策略在驱逐数据时，无法越过不符合条件的共享 T1 区块向下查找的缺陷。
- **#72773 Mamba/CPU NO-OP 修复**：修复了在 vLLM V1 中，`NULL_BLOCK_ID`（槽 0）在 Mamba 循环状态内核上未执行真正的空操作（NO-OP）而导致的潜在问题。
- **#72772 NVFP4 KV Cache 布局修复**：修复了非 FA2 的 NVFP4 KV 缓存路径未强制使用侧连续布局的问题。
- **#72771 Bailing prefill 检查点导出修复**：避免了导出检查点时对 `NULL_BLOCK_ID` 进行读-改-写（RMW）操作及不必要的主机同步。
- **#72780 类型诊断修复**：修复了工具集中 106 个与函数调用相关的 `ty` 类型诊断错误。

---

## 🐛 Issues

### #72776 — [RFC / Community Plugin] 4-bit Paged KV-Cache + Dynamic Block-Sparse GQA Backend for vLLM V1 (Triton)](https://github.com/vllm-project/vllm/issues/72776)
- **作者**: irislogic0  **时间**: 2026-12-08 18:54 CST
- **标签**: feature request
- **摘要**: ### 🚀 The feature, motivation and pitch  Hey everyone,  I put together an out-of-tree vLLM V1 attention plugin (`paged-k4v4`) that combines asymmetric 4-bit Paged KV-Cache quantization (per-page/per-channel K4 + per-token group-32 V4) with dynamic block-sparse page pruning in Triton:  https://github…

## 🔀 Pull Requests

### #72780 — [[Ty][Core] Fix Phase 1 item 4 call-related ty diagnostics (#72417)](https://github.com/vllm-project/vllm/pull/72780)
- **作者**: Miya555orz  **时间**: 2026-12-08 19:06 CST
- **标签**: frontend, multi-modality, tool-calling, llama, qwen, deepseek, gpt-oss, kv-connector, nvidia, kimi, scheduler, glm, minimax, inkling, nixl
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  Fixes Phase 1 item 4 of #72417. There are 106 call-related `ty` diagnostics in `tools/pre_commit/ty-baseline.json` across five error codes (`call-non-callable`, `missing-argument`, `no-matching-overload`, `too-many-positional-arguments`, `unknown-argume…

### #72779 — [[Rust Frontend] Keep tool calls of a final assistant turn on /v1/messages](https://github.com/vllm-project/vllm/pull/72779)
- **作者**: vMaroon  **时间**: 2026-12-08 19:05 CST
- **标签**: rust
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  On `/v1/messages`, the Rust frontend continues a final assistant turn as a prefill whenever it has text. When that turn also has `tool_use` blocks, the continuation cuts the rendered prompt right after the text, so the tool calls never reach the model. …

### #72778 — [[Bugfix][KV Offload] Descend past ineligible shared T1 chunks in ARC](https://github.com/vllm-project/vllm/pull/72778)
- **作者**: Heman10x-NGU  **时间**: 2026-12-08 19:04 CST
- **标签**: bug, nixl
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  In `ARCCachePolicy.evict()` (`vllm/v1/kv_offload/cpu/policies/arc.py`), `take_tail()` only descends into shared running owners (`self._running.get(key)`) when the current chunk is itself evictable (`chunk.ref_cnt == 0 and key not in protected and chunk.…

### #72777 — [[Bugfix][Rust Frontend] Reject use_beam_search on /v1/*/render](https://github.com/vllm-project/vllm/pull/72777)
- **作者**: Heman10x-NGU  **时间**: 2026-12-08 19:04 CST
- **标签**: bug, rust
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  `/v1/chat/completions/render` and `/v1/completions/render` currently return HTTP 200 for requests with `use_beam_search: true`, dropping `use_beam_search` and `length_penalty` from the rendered `GenerateRequest`. Sending that request to `/inference/v1/g…

### #72775 — [[Perf][MoE] Add tuned FP8 [32,32] fused_moe configs for H20-3e and RTX PRO 5000 (Qwen3.8-Flash-Next TP4)](https://github.com/vllm-project/vllm/pull/72775)
- **作者**: bwhe2000  **时间**: 2026-12-08 18:48 CST
- **标签**: qwen
- **摘要**: ### Motivation  When serving `Qwen/Qwen3.8-Flash-Next-FP8` (`E=512`, `hidden_size=2560`, `moe_intermediate_size=640`, `topk=10`, checkpoint `weight_block_size=[128, 128]`) at `TP=4`, the per-partition intermediate size is `N=160` (`160 % 64 != 0`), so `refine_fp8_moe_block_shape` refines the FP8 blo…

### #72774 — [[Core][Scheduler] Completion-aware SWA block reclamation and capacity-aware deferral](https://github.com/vllm-project/vllm/pull/72774)
- **作者**: Zwannfrederick  **时间**: 2026-12-08 18:43 CST
- **标签**: scheduler, kv-cache-manager
- **摘要**: ### Motivation  Fixes #49878 (while preserving the #47728 safety guarantee that in-flight sliding-window blocks are never freed before the GPU finishes consuming them).  Under async scheduling (`max_in_flight_tokens = 2 * max_num_batched_tokens`) or pipeline parallelism (`(PP + 1) * max_num_batched_…

### #72773 — [[Bugfix][Mamba][CPU] Enforce true NO-OP on NULL_BLOCK_ID across recurrent state kernels](https://github.com/vllm-project/vllm/pull/72773)
- **作者**: Zwannfrederick  **时间**: 2026-12-08 18:43 CST
- **标签**: bug, cpu
- **摘要**: ### Motivation  Fixes #63620.  In vLLM V1, slot `0` (`NULL_BLOCK_ID`) is shared across KV cache groups and assigned to padded/dummy rows. Rather than allocating a writable scratch slot (which introduces data races across concurrent padding rows), every recurrent state kernel must enforce a **true NO…

### #72772 — [[Bugfix][Attention][KV Cache] Enforce side-contiguous layouts for NVFP4 KV cache](https://github.com/vllm-project/vllm/pull/72772)
- **作者**: Zwannfrederick  **时间**: 2026-12-08 18:42 CST
- **标签**: bug, nvidia
- **摘要**: ### Motivation  Fixes #61225.  Non-FA2 NVFP4 KV cache paths (`nvfp4_split_data_scale` in `vllm/utils/torch_utils.py` and `reshape_and_cache_nvfp4_dispatch` in `csrc/nvfp4_kv_cache_kernels.cu`) assume each KV side occupies a contiguous `[K_data | K_scale | V_data | V_scale]` region per page. Interlea…

### #72771 — [[Bugfix][Model] Avoid NULL_BLOCK_ID RMW and host sync in Bailing prefill checkpoint export](https://github.com/vllm-project/vllm/pull/72771)
- **作者**: Zwannfrederick  **时间**: 2026-12-08 18:42 CST
- **标签**: bug
- **摘要**: ### Motivation  Related to #63620 (independent regression introduced by #69244 / commit `d9c1672049`; intentionally does not close #63620, which tracks missing padding guards across CPU/ARM/Mamba2/GDN/ShortConv recurrent kernels).  In `vllm/model_executor/layers/mamba/linear/bailing_linear_attn.py` …

### #72769 — [[Frontend] Default `VLLM_USE_RUST_FRONTEND` to `auto`](https://github.com/vllm-project/vllm/pull/72769)
- **作者**: BugenZhao  **时间**: 2026-12-08 18:39 CST
- **标签**: documentation, frontend, rust
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  vllm-project/vllm#72401 adds `VLLM_USE_RUST_FRONTEND=auto`: `vllm serve` runs the Rust frontend when it can serve the configuration (judged by `vllm-rs frontend --dry-run`) and the Python frontend otherwise, with the reason logged. It keeps `0` as the d…

## 🚀 Releases

### [v0.35.0](https://github.com/vllm-project/vllm/releases/tag/v0.35.0)
- **作者**: khluu  **时间**: 2026-12-08 19:07 CST
- **摘要**: # v0.35.0  ## Highlights  This release features 1709 commits from 571 contributors (193 new)!  * **New models**: Kimi K3.1 Pro is now fully servable across NVIDIA Blackwell and AMD MI355X with specialized decode, DCP, P/D disaggregation, and GQA DSpark drafts (#66037, #66532, #65685, #66027, #68701)…
