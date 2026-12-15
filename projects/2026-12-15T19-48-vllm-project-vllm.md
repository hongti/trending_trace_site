# vllm-project/vllm — 动态追踪

> 生成时间: 2026-12-16 03:48 CST

## AI 总结

以下是 **vllm-project/vllm** 仓库近期动态的中文摘要：

### 🐛 Issue (问题与 Bug 报告)
*   **流水线并行与推测解码冲突 (#74711)**：在 H200 GPU 上使用 4 路流水线并行（PP=4）+ NCCL 传输 + ngram 推测解码时，引擎会停止生成 token，并最终触发 `take_draft_token_ids` 的 RPC 调用超时。
*   **Qwen4Exp 显存持续增长 (#74709)**：由于 split-K QSA workspace 的大小是按 batch 动态分配的，导致预留的 GPU 显存不断增长，引发内存溢出风险（在 vLLM 0.34/0.35 及 Blackwell 架构上复现）。

### 🔧 Pull Request (拉取请求与代码更新)
**1. 性能与内核优化**
*   **FP8 RMSNorm 向量化 (#74708)**：对静态 FP8 RMSNorm 内核的输出存储进行向量化处理，提升计算效率。
*   **消除寄存器溢出 (#74710)**：优化 `minimax_reduce_rms` 的 Lamport 内核，通过优化动态索引消除了寄存器溢出问题。

**2. 核心调度与内存管理**
*   **NIXL 混合 KV cache 打包 (#74713)**：优化 NIXL prefiller 的 KV cache 布局，按请求打包混合 KV cache 组，以最小化每请求的内存占用。
*   **缓存感知调度老化机制 (#74705)**：为 `--cache-aware-admission`（缓存感知准入）引入可选的“老化”机制，优化长尾请求的调度。
*   **多模态解码器显存预留 (#74714)**：针对 PyNvVideoCodec 3.0 更新解码器显存预留策略，确保保留的帧批次有足够 GPU 显存。

**3. 模型支持与量化**
*   **支持 HiSparse + NVFP4 QSA (#74707)**：使 HiSparse 能够支持使用 NVFP4 QSA KV cache 的 Qwen4Exp 层，修复了 Hopper/Blackwell 架构下 Qwen4-35B-A3B 默认配置的兼容性问题。
*   **动态激活量化开关 (#74706)**：新增 `--allow-dynamic-activation-quantization` 启动参数，允许用户显式开启动态激活量化。

**4. 前端 API 与监控**
*   **Responses API 内联触发器 (#74716)**：支持在 Responses API 中内联 `compaction_trigger`，适配 Codex remote compaction v2 的请求格式。
*   **CUDA graph 覆盖率监控 (#74715)**：新增按日志间隔汇总 CUDA graph 覆盖率的指标，帮助快速诊断“为何服务步骤未重放 CUDA graphs”的性能瓶颈。

**5. 文档**
*   **NIXL 文档补充 (#74712)**：在 NIXL 租约配置表中补充了 `engine_ttl`（空闲远程引擎状态超时时间）的说明。

### 🚀 Release (版本发布)
*   *本期提供的数据中暂无新的 Release 发布记录。* (注：从 Issue 提及可知，当前主线正围绕 `0.35.0rc1` 进行开发和除错)。

---

## 🐛 Issues

### #74711 — [[Bug]: PP=4 + `VLLM_PP_TRANSPORT=nccl` + ngram speculative decoding: engine stops producing tokens, then `RPC call to take_draft_token_ids timed out`](https://github.com/vllm-project/vllm/issues/74711)
- **作者**: YiboZh  **时间**: 2026-12-16 03:07 CST
- **标签**: speculative-decoding
- **摘要**: ### Your current environment  - 1 node, NVIDIA H200 (SM90), NVLink, 4 GPUs per server - vLLM main at `46d586a3f` (`0.35.0rc1.dev844+g46d586a3f`), and again at `98a38a32a` (`0.35.0rc1.dev983+g98a38a32a`). torch `2.14.0+cu132`. - Model: `Qwen/Qwen3.6-35B-A3B` (bf16), Model Runner V2, FLASH_ATTN, defau…

### #74709 — [[Bug]: Qwen4Exp split-K QSA workspace is sized by the batch, so reserved GPU memory keeps growing](https://github.com/vllm-project/vllm/issues/74709)
- **作者**: tongping  **时间**: 2026-12-16 03:04 CST
- **标签**: qwen
- **摘要**: ### Your current environment  - vLLM 0.35.0 (also seen on 0.34.0), torch 2.14.0+cu130, Python 3.12.8 - 1x NVIDIA RTX PRO 4500 Blackwell (32 GB), driver 595.112.07  ### 🐛 Describe the bug  Found while reproducing #73586. With Qwen4Exp (Qwen3.8-Flash-Next-FP8), reserved GPU memory keeps growing under …

## 🔀 Pull Requests

### #74716 — [[Feature][Frontend] Support inline compaction_trigger in the Responses API](https://github.com/vllm-project/vllm/pull/74716)
- **作者**: YuqiGuo105  **时间**: 2026-12-16 03:45 CST
- **标签**: documentation, frontend
- **摘要**: ### Motivation  Fixes #74250. Codex remote compaction v2 appends `{"type":"compaction_trigger"}` to a regular `POST /v1/responses` request. The Python frontend passes the marker to message conversion, which rejects it with HTTP 400. Skipping the marker leaves the client without a summary to carry in…

### #74715 — [[Metrics] Summarize CUDA graph coverage per logging interval](https://github.com/vllm-project/vllm/pull/74715)
- **作者**: mgoin  **时间**: 2026-12-16 03:29 CST
- **标签**: documentation, torch.compile, nvidia, mrv2, agents
- **摘要**: ### Motivation  `--cudagraph-metrics` should answer one question quickly: did the serving steps replay CUDA graphs, and if not, why? An eager step is host-bound and can take several times longer than a graph replay, so this is often the first thing to check when throughput stops scaling. The current…

### #74714 — [[Multimodal] Reserve PyNvVideoCodec decoder memory for its retained frame batches](https://github.com/vllm-project/vllm/pull/74714)
- **作者**: brandonpelfrey  **时间**: 2026-12-16 03:21 CST
- **标签**: documentation, multi-modality
- **摘要**: ### Motivation  The current engine reserves GPU memory for each API server's PyNvVideoCodec decoders. Today it reserves 128 MiB per decoder slot. With PyNvVideoCodec 3.0, a 1080p HEVC decoder slot holds about 305 MiB: its NV12 decode surfaces, plus the last 32-frame RGB batch it returned.Each decode…

### #74713 — [[Core][NIXL] Pack hybrid KV cache groups for the least memory per request](https://github.com/vllm-project/vllm/pull/74713)
- **作者**: MatthewBonanni  **时间**: 2026-12-16 03:21 CST
- **标签**: kv-connector, kv-cache-manager, nixl
- **摘要**: ## Purpose  Draft, stacked on #69008 (its commits are included here; review the last two). An alternative to having a NIXL prefiller plan a HiSparse decoder's KV cache layout.  **Planner (`vllm/v1/core/kv_cache_planning.py`).** For block-outermost hybrids, `_get_packed_kv_cache_groups` kept a balanc…

### #74712 — [[Docs] Document engine_ttl in the NIXL lease configuration](https://github.com/vllm-project/vllm/pull/74712)
- **作者**: dongjh8421  **时间**: 2026-12-16 03:14 CST
- **标签**: documentation, kv-connector, nixl
- **摘要**: ### Motivation  Closes #74704. The NIXL configuration table explains KV block lifetimes but omits the separate timeout for idle remote engine state.  ### Modifications  Add a row for `engine_ttl` with its 3600-second default and the effect of non-positive values.  ### Result  Verified the [default](…

### #74710 — [[Perf][Kernel] Eliminate register spills in minimax_reduce_rms Lamport kernels](https://github.com/vllm-project/vllm/pull/74710)
- **作者**: djsaunde  **时间**: 2026-12-16 03:04 CST
- **标签**: minimax
- **摘要**: ## Summary  In `csrc/minimax_reduce_rms_kernel.cu`, `LamportComm<NRanks>` stores `uint8_t* data_bufs[NRanks]` as a per-thread local array (128 B for `NRanks = 16`). Dynamic indexing (`comm.data_bufs[params.rank]`, `comm.data_bufs[tid]`, `comm.data_bufs[k_thread_idx]`) under `__launch_bounds__(1024)`…

### #74708 — [[Perf][Kernel] Vectorize FP8 output stores in static FP8 RMSNorm kernels](https://github.com/vllm-project/vllm/pull/74708)
- **作者**: djsaunde  **时间**: 2026-12-16 03:03 CST
- **摘要**: ## Summary  In `csrc/layernorm_quant_kernels.cu`, both `rms_norm_static_fp8_quant_kernel` and `fused_add_rms_norm_static_fp8_quant_kernel` already load `input`/`residual`/`weight` with 16-byte vector loads (`VEC_SIZE = 8` for BF16/FP16), but store quantized FP8 outputs one byte at a time (`out[...] …

### #74707 — [[HiSparse][Qwen4Exp] Support HiSparse with the NVFP4 QSA KV cache](https://github.com/vllm-project/vllm/pull/74707)
- **作者**: MatthewBonanni  **时间**: 2026-12-16 03:02 CST
- **标签**: qwen, hisparse, recipe
- **摘要**: ## Purpose  HiSparse rejects Qwen4Exp QSA layers that use an NVFP4 main KV cache: `QSA NVFP4 does not support HiSparse`. That is the default KV cache in the Qwen4-35B-A3B recipe on Hopper and Blackwell.  With this change, HiSparse NVFP4 layers run attention through the Triton NVFP4 split-K kernel, w…

### #74706 — [[Quantization] Add an opt-in for dynamic activation quantization](https://github.com/vllm-project/vllm/pull/74706)
- **作者**: askliar  **时间**: 2026-12-16 02:54 CST
- **标签**: speculative-decoding, quantization, mrv2
- **摘要**: ## Summary Add `--allow-dynamic-activation-quantization` and the matching Python option. Both default to false. Existing quantization options select a format but do not grant permission to vary activation precision by batch.  Warn when users opt in or when a model provider requests the option in `qu…

### #74705 — [[Core][Scheduler] Add opt-in aging to cache-aware admission](https://github.com/vllm-project/vllm/pull/74705)
- **作者**: htang7415  **时间**: 2026-12-16 02:52 CST
- **标签**: scheduler
- **摘要**: _Requested by **Hao** · [project thread](https://claude.ai/code/project/chan_01Pc8ReXTQKwdDGqLCagsjKP?thread=cmsg_01Pc8ReXTQKwdDGqLCagsjKP8z2mAdNo2JWwDDvhrCnhLp)_  ### Motivation  `--cache-aware-admission-window` (#54625) lets waiting requests with a cached prefix go ahead of requests that must comp…
