# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-12-11 23:38 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm-ascend** 最近动态的中文摘要：

### 🐛 Issue 摘要
* **#25728 安装构建问题**：有用户反馈在 ARM64 架构下，使用独立的 Python 3.12 环境构建 vLLM Ascend 0.34.0rc1 时，ArcticInference 编译失败（涉及环境为 Ascend 910B4 与 CANN 9.2.2）。

### 🔧 Pull Request 摘要

**✨ 新特性**
* **#25727 DeepSeek V4.1 FlashMLA 支持**：在 Ascend 950 (A5) 上引入上游 vLLM 的 block-outermost KV cache 规划器，用于分组、分配和放置，配合 `FLASHMLA_MEGA` 后端使用。

**🚀 性能优化**
* **#25729 采样性能提升**：对齐上游 vLLM 变更，在分类重采样中跳过完全掩码的词表块，提升 MRV2/Triton 性能。
* **#25726 Triton 算子重构**：将 Qwen4Exp / Qwen3.8-Next 的 QSA RMSNorm+MRoPE 和 group compression 重构为持久化 1D-DMA 内核，实现跨 Atlas A2/A5 芯片的通用优化。
* **#25725 KV Pool 优化**：预计算逐层 GVA（Grouped Visual Attention）偏移量，避免每层重复计算缓存字节偏移及组装调试参数，减少开销。

**🐞 Bug 修复**
* **#25723 内核严重错误修复**：修复 `AddRmsNormBias` tiling 中的多处严重缺陷，包括 192 KiB 统一缓冲区（UB）OOM 崩溃、全局 `SocVersion` 数据竞争以及 host 侧 tiling 验证错误。
* **#25721 / #25720 HiSparse 索引器修复**：修复因合并共享存储的 K/scale 视图导致的问题，保持 HiSparse 索引器 K/scale 描述符拆分（同时合入主线与 v0.34.0 分支）。
* **#25719 动态路由修复**：修复开启动态分桶时，代理请求错误使用 JSON 序列化大小估算长度的问题，改为正确统计 token ID 数量。

**♻️ 重构**
* **#25722 上下文并行重构**：将 TP/PCP/DCP 拓扑验证和 DCP interleave 检查逻辑提取到独立模块中。
* **#25724 代码重构**：重构拉取 block ids 的逻辑。

### 🚀 Release 摘要
* 近期暂无正式 Release 发布动态。（注：Issue 中提及了 0.34.0rc1 版本，当前主要针对该版本的稳定性进行修复与优化）。

---

## 🐛 Issues

### #25728 — [[Installation]: vLLM Ascend 0.34.0rc1 fails to build ArcticInference with a separate Python 3.12 on ARM64](https://github.com/vllm-project/vllm-ascend/issues/25728)
- **作者**: konka0812  **时间**: 2026-12-11 23:10 CST
- **摘要**: ## Your current environment  | Component | Version | | --- | --- | | OS and architecture | Ubuntu 22.04, Linux aarch64 | | NPU | Ascend 910B4 (Atlas A2) | | CANN Toolkit | 9.2.2 | | Python launching pip | 3.12.16, installed separately from system Python | | System Python | 3.10.12 | | vLLM | 0.34.0,…

## 🔀 Pull Requests

### #25729 — [[Performance][MRV2][Triton] Skip fully masked vocabulary blocks in categorical resampling](https://github.com/vllm-project/vllm-ascend/pull/25729)
- **作者**: nickhuuu  **时间**: 2026-12-11 23:36 CST
- **标签**: documentation, module:tests, module:ops
- **摘要**: ### What this PR does / why we need it?  #### Motivation Upstream vLLM [#65100](https://github.com/vllm-project/vllm/pull/65100) introduced `may_mask_logits` tracking on the sampler and passes `skip_masked_vocab_blocks=bool(np.any(self.sampler.may_mask_logits[idx_mapping_np]))` into `rejection_sampl…

### #25727 — [[Feature] Use upstream KV cache planning for DeepSeek V4.1 FlashMLA on A5](https://github.com/vllm-project/vllm-ascend/pull/25727)
- **作者**: Angazenn  **时间**: 2026-12-11 23:01 CST
- **标签**: documentation, module:tests
- **摘要**: ### What this PR does / why we need it?  DeepSeek V4.1 FlashMLA on Ascend 950 uses vLLM’s block-outermost KV cache planner for grouping, allocation and placement. With `--attention-backend FLASHMLA_MEGA_ATTN_DSV41 --block-size 128`, main KV and indexer pages retain 128 tokens. Target and DSpark slid…

### #25726 — [[Performance][Triton] Refactor QSA RMSNorm+MRoPE and group compression to persistent 1D-DMA kernels](https://github.com/vllm-project/vllm-ascend/pull/25726)
- **作者**: Liuchenbing-2026  **时间**: 2026-12-11 22:11 CST
- **标签**: documentation, module:tests, module:ops
- **摘要**: ### What this PR does / why we need it  Refactors both Qwen4Exp / Qwen3.8-Next QSA Triton hot-path kernels to **1D persistent physical-AIV-core contiguous DMA loops** (chip-agnostic across **Atlas A2 / A3 / A5** via `get_vectorcore_num()`), eliminating launch overhead, non-affine/strided vector inde…

### #25725 — [[Performance][KV Pool] Precompute layerwise GVA offsets](https://github.com/vllm-project/vllm-ascend/pull/25725)
- **作者**: bowgneo  **时间**: 2026-12-11 21:37 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Layerwise GVA transfers rebuild the same cache-entry byte offsets for each layer and assemble debug-only arguments even at INFO level.  Compute the offsets once per layer-batch builder and guard invalid-GVA counting and debug formatting with the logger level.…

### #25724 — [Refactor pull block ids](https://github.com/vllm-project/vllm-ascend/pull/25724)
- **作者**: jiangyinzuo  **时间**: 2026-12-11 21:32 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  ### Does this PR introduce _any_ user-facing change?  ### How was this patch tested?  ---  ### Checklist  #### Testing  - [ ] **Boundary / edge-case coverage**: I reviewed whether this change involves   boundary conditions (e.g. empty input, single/zero eleme…

### #25723 — [[BugFix][Kernel] Fix UB OOM, global SocVersion race, and validation bugs in AddRmsNormBias tiling](https://github.com/vllm-project/vllm-ascend/pull/25723)
- **作者**: Yunpenggao-hub  **时间**: 2026-12-11 21:02 CST
- **标签**: module:tests, ci-run
- **摘要**: ### What this PR does / why we need it?  Fixes two 192 KiB Unified Buffer (UB) out-of-bounds crashes, a file-scope mutable global data race, and multiple host-tiling validation / error-propagation bugs in the legacy Ascend A2/A3 `AddRmsNormBias` host tiling (`csrc/moe/add_rms_norm_bias/op_host/add_r…

### #25722 — [[Refactor][CP] Extract DCP topology and interleave validation](https://github.com/vllm-project/vllm-ascend/pull/25722)
- **作者**: cn-sys  **时间**: 2026-12-11 20:38 CST
- **标签**: module:tests, module:core
- **摘要**: ### What this PR does / why we need it?  Move TP/PCP/DCP topology validation for the SFA replicated indexer and DCP interleave checks for KV transfer into `vllm_ascend/attention/context_parallel/topology.py`. The platform resolves the active path and delegates the checks to helpers that take the res…

### #25721 — [[BugFix][HiSparse] Keep HiSparse indexer K/scale descriptors split](https://github.com/vllm-project/vllm-ascend/pull/25721)
- **作者**: LifeOfCoffee  **时间**: 2026-12-11 20:33 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Since #22582 (`28f3077e9`), `_get_shared_page_metadata` merges K/scale views that share a backing storage and page stride even when the page has trailing alignment padding.  On HiSparse Decode with quantized SFA indexer caches (`indexer_kv_dtype=fp8` or `int8…

### #25720 — [[BugFix][HiSparse][v0.34.0] Keep HiSparse indexer K/scale descriptors split](https://github.com/vllm-project/vllm-ascend/pull/25720)
- **作者**: LifeOfCoffee  **时间**: 2026-12-11 20:33 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Since #22582 (`28f3077e9`), `_get_shared_page_metadata` merges K/scale views that share a backing storage and page stride even when the page has trailing alignment padding.  On HiSparse Decode with quantized SFA indexer caches (`indexer_kv_dtype=fp8` or `int8…

### #25719 — [[BugFix] Count token IDs when routing dynamic bucket proxy requests](https://github.com/vllm-project/vllm-ascend/pull/25719)
- **作者**: czstar82  **时间**: 2026-12-11 20:16 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  With dynamic bucketing enabled, the example proxy estimates the length of every completions request from its serialized JSON size. A flat array of token IDs already gives the exact input length. The vLLM Rust benchmark can send these arrays with `--prompt-tok…
