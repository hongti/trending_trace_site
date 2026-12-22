# vllm-project/vllm — 动态追踪

> 生成时间: 2026-12-22 14:59 CST

## AI 总结

# vLLM 仓库近期动态摘要

## 🐛 Issue 动态

- **#76736（Bug）**：在使用 Hy_v4 工具解析器并启用 `--enable-auto-tool-choice` 时，`POST /v1/responses` 接口在带函数工具的请求下于生成前直接返回 HTTP 500。
- **#76734（Bug）**：Kimi-K3 的 `_causal_block_merge` 与 `_dcp_causal_block_merge` 在 padded CUDA graphs 中存在**负偏移越界全局读取**，位于 `kv_cache` 之前，影响 `causal_folded_decode`。
- **#76730（Feature）**：讨论为何 `/health_generate` 以 EngineCore probe 形式实现，建议考虑请求层设计方案。

## 🔀 Pull Request 动态

### Bug 修复
- **#76735（ROCm）**：在 ShardQ 配置下，修正 MTP drafter 在 split prefill 后首轮 draft 丢失后续位置的问题，保持 top-k 行的 token 顺序。
- **#76733（KV Offload）**：对自定义 head-slot 布局在 canonical mapping 中采用 fail-closed 策略，修复 #76725。
- **#76727（Mooncake EC）**：针对大尺寸多模态嵌入（如 Qwen3-VL-8B 单图约 201 MB）瞬时撑满 1GB 接收缓冲的问题，新增有界池满重试与 fail-fast 事件。
- **#76721（Attention）**：修复单秩 DCP 合并时仅返回输出张量导致 Python 解包 LSE 出错的问题，保留 batch 与 LSE。

### 新特性 / 性能
- **#76732（Phi-3.5-Vision）**：为 vision tower 添加 CUDA graph 支持（`SupportsEncoderCudaGraph`），仅作用于视觉塔本身。
- **#76731（CLIP）**：为独立 `CLIPEmbeddingModel` 添加 encoder CUDA graph 支持，优化图像嵌入路径。
- **#76729（KV Offload 性能）**：在混合大小的 CPU→GPU load 批次中，将小拷贝路由到 Triton，避免单一大页触发整批 DMA，提升效率。
- **#76726（Isaac）**：支持 `mm_device_do_normalize`，将缩放与归一化从 CPU 移至 GPU（eager 与编译路径）。

### 基础设施 / 文档
- **#76728（Rust Frontend）**：在 `deny.toml` 中禁止 OpenSSL 之外的加密原语，确保遵循系统 OpenSSL 的 provider 策略（如 FIPS）。
- **#76723（Docs）**：修复专家并行部署示例中 `vllm serve` 命令的 Bash 行连续错误。

## 🚀 Release 动态
近期无新版本发布。

---

## 🐛 Issues

### #76736 — [[Bug]: Hy4 tool parser returns HTTP 500 for /v1/responses with function tools](https://github.com/vllm-project/vllm/issues/76736)
- **作者**: hjedwardkim  **时间**: 2026-12-22 14:49 CST
- **摘要**: ### What happened  With the Python frontend and `--enable-auto-tool-choice --tool-call-parser hy_v4`, `POST /v1/responses` returns HTTP 500 before generation when the request includes a function tool. This happens even with `tool_choice="none"`. Responses requests without tools and Chat Completions …

### #76734 — [[Bug]: Negative-offset OOB global read before kv_cache in Kimi-K3 _causal_block_merge and _dcp_causal_block_merge on padded CUDA graphs](https://github.com/vllm-project/vllm/issues/76734)
- **作者**: SquidwardTentacles5  **时间**: 2026-12-22 14:44 CST
- **摘要**: ### Your current environment  <details> <summary>The output of <code>python collect_env.py</code></summary>  ```text OS                           : Ubuntu 22.04.5 LTS (x86_64) GCC version                  : (Ubuntu 11.4.0-1ubuntu1~22.04.2) 11.4.0 PyTorch version              : 2.13.0+cu129 CUDA used…

### #76730 — [[Feature]: Why not implement /health_generate at the request layer?](https://github.com/vllm-project/vllm/issues/76730)
- **作者**: lbr711  **时间**: 2026-12-22 14:35 CST
- **摘要**: ### 🚀 The feature, motivation and pitch  Why does vLLM implement `/health_generate` as an EngineCore probe? Was a request-level design considered in #60505, where the frontend submits a small internal generation request through the normal scheduler?  This matters for idle MoE deployments with DP > 1…

## 🔀 Pull Requests

### #76735 — [[Bugfix][ROCm] Keep MTP draft top-k rows in token order under ShardQ](https://github.com/vllm-project/vllm/pull/76735)
- **作者**: AMD-yanfeiwang  **时间**: 2026-12-22 14:48 CST
- **标签**: bug, rocm, deepseek
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  On ROCm with sparse-MLA ShardQ (#70230) and an MTP drafter, the first draft round after a split prefill step loses its later positions. With an `fp8_e4m3` KV cache, ShardQ is switched on by `VLLM_ROCM_USE_AITER_TRITON_SPARSE_MLA=1` (gfx950, fewer than 1…

### #76733 — [[Bugfix][KV Offload] Fail closed on custom head-slot layouts in canonical mapping](https://github.com/vllm-project/vllm/pull/76733)
- **作者**: zjq6  **时间**: 2026-12-22 14:40 CST
- **标签**: bug, kv-connector
- **摘要**: Fixes #76725  ### Motivation  Neither `_layer_mapping` (`vllm/distributed/kv_transfer/kv_connector/v1/offloading/canonical_mapping.py`) nor `spec_certifiable` (`vllm/distributed/kv_transfer/kv_connector/v1/offloading/config.py`) checks `spec.num_head_slots is not None` or `spec.state_content_bytes i…

### #76732 — [[MM][CG] Add vision tower CUDA graph support for Phi-3.5-Vision](https://github.com/vllm-project/vllm/pull/76732)
- **作者**: devinhuang2001  **时间**: 2026-12-22 14:38 CST
- **标签**: documentation, multi-modality, nvidia
- **摘要**: ## Vision tower CUDA graph support for Phi-3.5-Vision  ### What does this PR do?  Adds `SupportsEncoderCudaGraph` to `Phi3VForCausalLM`. This is a **vision tower CUDA graph**, not a graph of the whole image path: the fixed-size CLIP crops are encoded inside the graph, while the per-image HD feature …

### #76731 — [[MM][CG] Add encoder CUDA graph support for CLIPEmbeddingModel](https://github.com/vllm-project/vllm/pull/76731)
- **作者**: devinhuang2001  **时间**: 2026-12-22 14:38 CST
- **标签**: documentation, multi-modality, nvidia, pooling
- **摘要**: ## Encoder CUDA graph support for standalone CLIP embedding models  ### What does this PR do?  Adds `SupportsEncoderCudaGraph` to `CLIPEmbeddingModel` so the standalone image embedding path (e.g. `openai/clip-vit-base-patch32` with `runner="pooling"`) can capture and replay its fixed-size vision tow…

### #76729 — [[Perf][KV Offload] Route small copies to Triton within mixed-size canonical load batches](https://github.com/vllm-project/vllm/pull/76729)
- **作者**: espace1  **时间**: 2026-12-22 14:34 CST
- **标签**: nvidia, nixl
- **摘要**: ### Motivation  A single canonical CPU-to-GPU load batch can contain hundreds of small copies alongside a few large ones. On `bd5a6a751a11`, one large page sends the entire batch to DMA. This PR compares two ways of submitting the same batch — all DMA, or Triton for eligible small copies and DMA for…

### #76728 — [[Rust Frontend] Ban crypto primitives outside OpenSSL in `deny.toml`](https://github.com/vllm-project/vllm/pull/76728)
- **作者**: BugenZhao  **时间**: 2026-12-22 14:34 CST
- **标签**: rust
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  The Rust frontend uses OpenSSL for crypto, so that builds linked against a system OpenSSL follow its provider policy (e.g. FIPS). `rust/deny.toml` only enforces this for TLS providers such as `rustls` and `ring` (#46696). Hashes and MACs were left out t…

### #76727 — [[Bugfix][EC] Add bounded pool-full retry and fail-fast events for Mooncake EC](https://github.com/vllm-project/vllm/pull/76727)
- **作者**: CAICAIIs  **时间**: 2026-12-22 14:31 CST
- **标签**: bug, mooncake
- **摘要**: ## Motivation  On `ECMooncakeConnector`, large multimodal embeddings (e.g. ~201 MB per 6159-token image on Qwen3-VL-8B) can transiently fill the consumer's default 1 GB receive buffer (`EC consumer buffer pool is full`). Currently:  - Rejected reservations and abandoned pushes (`cancel(..., abandon=…

### #76726 — [[MM] Support mm_device_do_normalize for Isaac](https://github.com/vllm-project/vllm/pull/76726)
- **作者**: Sh-Gao  **时间**: 2026-12-22 14:31 CST
- **标签**: documentation, multi-modality
- **摘要**: ### Motivation  Part of #72871 ([Isaac claim](https://github.com/vllm-project/vllm/issues/72871#issuecomment-7885226965)). Isaac always rescales and normalizes resized images on the CPU. Its eager and CUDA graph paths also cast patches to the projection dtype before they reach the vision tower.  ###…

### #76723 — [[Docs] Fix Bash line continuations in expert parallel deployment examples](https://github.com/vllm-project/vllm/pull/76723)
- **作者**: kim-hangyeol  **时间**: 2026-12-22 14:30 CST
- **标签**: documentation
- **摘要**: ### Motivation  Copying four `vllm serve` commands from the [expert parallel deployment guide](https://github.com/vllm-project/vllm/blob/1c9ba07d4af3e942d3c953aa6a18a75b90fd6b8d/docs/serving/expert_parallel_deployment.md#L111-L117) into Bash produces errors such as `--data-parallel-size: command not…

### #76721 — [[Bugfix][Attention] Preserve the batch and LSE in single-rank DCP combines](https://github.com/vllm-project/vllm/pull/76721)
- **作者**: hello-peter-tang  **时间**: 2026-12-22 14:28 CST
- **标签**: bug
- **摘要**: ### Motivation  Both `cp_lse_ag_out_rs` and `cp_lse_ag_out_ar` unpack the result of `_cp_lse_common` as an output and an LSE. The single-rank fast path returns only the output tensor. Python then unpacks its batch dimension. A batch of one raises a ValueError. With two rows it silently drops the bat…
