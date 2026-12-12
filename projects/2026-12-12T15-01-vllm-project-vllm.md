# vllm-project/vllm — 动态追踪

> 生成时间: 2026-12-12 23:01 CST

## AI 总结

以下是 **vllm-project/vllm** 仓库近期动态的中文摘要：

### 🐛 Issues (问题反馈)
*   **混合模型前缀缓存复用追踪 (#73859)**：正在追踪并修复 HiSparse 和 OffloadingConnector 在混合模型上共用时的问题。目标是确保在 GPU 驱逐后，只要主机端存在相应数据，前缀缓存仍可被安全复用。
*   **KV Cache 预算计算导致 OOM (#73857)**：报告了一个严重 Bug，指出当前构建中 KV cache 预算是作为残差计算的。这会导致 profiler 在运行时悄悄缩减内存池，从而使首次宽 prefill 操作发生 OOM（内存溢出）。

### 🔧 Pull Requests (代码合并)
**新特性与模型支持**
*   **多模态设备归一化 (#73852)**：为 Skywork-R1V 模型支持 `mm_device_do_normalize`，使其能够直接在 GPU 上进行图像归一化（原本在 CPU 上进行）。

**性能优化**
*   **前端流式聊天优化 (#73855)**：在流式聊天记录重放时借用单个 tokenizer，避免了频繁从池中借出和归还，提升了重放性能。
*   **CPU 采样向量化 (#73851)**：将 `CPUSamplingMaskTensors.from_logits` 中的逐行 Python 循环替换为批处理的 Tensor 和 NumPy 操作，大幅提升 CPU 端处理效率。
*   **KV 块拷贝合并 (#73850)**：修复并优化了底层 `utils.py` 中的块拷贝合并逻辑，按内存步幅顺序合并 KV block copy runs，提升内存拷贝效率。

**关键 Bug 修复**
*   **前端 DP Rank 丢失 (#73858)**：修复了 `EngineClient.encode` 处理 pooling 请求时丢失 `X-data-parallel-rank` 头信息的问题，恢复了 DP-aware 路由功能。
*   **内核与架构兼容性 (#73849, #73848)**：
    *   将 grouped MoE top-k PDL 限制仅在 SM90+ 架构上运行，避免在 RTX 4090 等显卡上因 CUDA Graph 重放导致独立任务串行化。
    *   修复 INT4 Triton 统一注意力算子在特定模式下未能正确转发分块本地、R-SWA 和钳制 MM 掩码的问题。
*   **Docker 与工具链修复 (#73856, #73854, #73853)**：
    *   修复官方 `vllm/vllm-openai` 镜像缺少 `/usr/bin/python` 软链接的问题。
    *   修复 `vllm bench serve` 在未指定 `--model` 时因索引 `root` 报错的问题，改为回退使用模型 ID。
    *   修复 CI 检查中未追踪的 `CLAUDE.md` 文件被误删的问题。

### 🚀 Release (版本发布)
*   *近期无新版本发布动态。*

---

## 🐛 Issues

### #73859 — [[Tracking] HiSparse + KV offloading for hybrid models](https://github.com/vllm-project/vllm/issues/73859)
- **作者**: Etelis  **时间**: 2026-12-12 22:55 CST
- **摘要**: Tracking fixes and validation for prefix caching when HiSparse and OffloadingConnector are used together on hybrid models. After GPU eviction, we should be able to reuse a prefix as long as the host pools still have all the state needed to resume it.  ## Fixes in progress  - [ ] #73372 offload all d…

### #73857 — [[Bug]: KV budget is a residual, so a step transient the profiler cannot run silently shrinks the pool and OOMs the first wide prefill](https://github.com/vllm-project/vllm/issues/73857)
- **作者**: guqiong96  **时间**: 2026-12-12 22:25 CST
- **摘要**: ### Description  The KV cache budget on our builds is not a trustworthy number. It is computed as a residual,  ``` paid = resident + transient_headroom + cudagraphs      # transient_headroom = max(observed, card_peak, declared) kv   = budget - paid ```  so anything the profiling step did not execute…

## 🔀 Pull Requests

### #73858 — [[Bugfix][Frontend] Preserve DP rank in pooling requests](https://github.com/vllm-project/vllm/pull/73858)
- **作者**: dundysm  **时间**: 2026-12-12 22:43 CST
- **标签**: bug, frontend, pooling
- **摘要**: ### Motivation  `X-data-parallel-rank` is dropped for every request that goes through `EngineClient.encode`, so a router that pins requests to a DP rank (for example llm-d's DP-aware routing) loses control over:  - the pooling endpoints served by `PoolingBaseServing`: `/pooling`, `/v1/embeddings`, `…

### #73856 — [[Bugfix][Docker] Expose python in the OpenAI image](https://github.com/vllm-project/vllm/pull/73856)
- **作者**: Viror-Huang  **时间**: 2026-12-12 22:18 CST
- **标签**: bug, ci/build
- **摘要**: ### Motivation  The CUDA runtime stage registers the Deadsnakes interpreter through `/usr/bin/python3`, but it does not create `/usr/bin/python`. As a result, the published `vllm/vllm-openai` image exposes `python3` while downstream tooling that invokes `python -m pip` fails with `python: not found`…

### #73855 — [[Perf][Frontend] Borrow one tokenizer for streaming chat history replay](https://github.com/vllm-project/vllm/pull/73855)
- **作者**: Totoro-qaq  **时间**: 2026-12-12 21:53 CST
- **摘要**: ### Motivation  Streaming chat derender replays prior chunks to rebuild parser state. With a pooled Hugging Face tokenizer, each token-to-text conversion checks out a copy and returns it. On the last request of a 1,000-token Inkling 2 Mini stream, decoding the 999 earlier chunks took 3,996 pool chec…

### #73854 — [[Bugfix][Benchmark] Fall back to the model ID when root is missing](https://github.com/vllm-project/vllm/pull/73854)
- **作者**: RiverFerry  **时间**: 2026-12-12 21:53 CST
- **标签**: bug, performance
- **摘要**: ### Motivation  Without `--model`, Python `vllm bench serve` looks up the first model on `/v1/models` and indexes `root` unconditionally. The [OpenAI model list](https://developers.openai.com/api/reference/resources/models/methods/list) has no required `root`. Omitting it raises `KeyError` before th…

### #73853 — [[Bugfix][CI] Preserve untracked CLAUDE.md files in the agent check](https://github.com/vllm-project/vllm/pull/73853)
- **作者**: RiverFerry  **时间**: 2026-12-12 21:49 CST
- **标签**: bug
- **摘要**: ### Motivation  When a contributor stages a new `AGENTS.md`, the agent-file hook checks the Git index for the sibling `CLAUDE.md`. An untracked file is absent from the index even if it exists on disk. The hook then opens it for writing and replaces the contributor's notes with `@AGENTS.md`.  This is…

### #73852 — [[MM] Support mm_device_do_normalize for Skywork-R1V](https://github.com/vllm-project/vllm/pull/73852)
- **作者**: Lei9Yang  **时间**: 2026-12-12 21:48 CST
- **标签**: documentation, multi-modality
- **摘要**: ### Motivation  Part of #72871. Skywork-R1V uses the InternVL image processor but still normalizes images on the CPU. Thanks @guan404ming for the [initial Skywork implementation](https://github.com/vllm-project/vllm/commit/5b99e29810324b75974506259fe707323fea4677) in #72703 and for [handing this off…

### #73851 — [[Perf][CPU] Vectorize CPUSamplingMaskTensors.from_logits](https://github.com/vllm-project/vllm/pull/73851)
- **作者**: QRMM  **时间**: 2026-12-12 21:47 CST
- **标签**: cpu
- **摘要**: ## Summary - Replace the per-row Python loop in `CPUSamplingMaskTensors.from_logits` with batched tensor and NumPy operations (`torch.isfinite`, `np.packbits(..., bitorder="little")`, and compact `token_ids` indexing over active rows and kept columns). - Vectorize active slot indexing across `rows_p…

### #73850 — [[Bugfix][Perf] Merge KV block copy runs in memory stride order](https://github.com/vllm-project/vllm/pull/73850)
- **作者**: KeBbboy  **时间**: 2026-12-12 21:42 CST
- **标签**: bug
- **摘要**: ### Motivation  Fixes #71642 (diagnosis and minimal repro originally reported by @paulocarinhena).  In `vllm/v1/worker/utils.py`, `_block_copy_runs()` merges trailing contiguous dimensions strictly in logical view order:  ```python while shape and (shape[-1] == 1 or strides[-1] == run_len): ```  On …

### #73849 — [[Bugfix][Kernel] Gate grouped MoE top-k PDL on SM90+](https://github.com/vllm-project/vllm/pull/73849)
- **作者**: 2510291315  **时间**: 2026-12-12 21:34 CST
- **标签**: bug
- **摘要**: ### Motivation  On an RTX 4090, small `_moe_C.grouped_topk` launches can serialize otherwise independent work during CUDA Graph replay. The [grouped launcher](https://github.com/vllm-project/vllm/blob/47ef7350bbd28f5b15d2d269cf3ad5e8c94ed00b/csrc/moe/grouped_topk_kernels.cu#L1465-L1493) enables prog…

### #73848 — [[Bugfix][Kernel] Forward chunked local, R-SWA, and clamped MM masks to INT4 Triton unified attention](https://github.com/vllm-project/vllm/pull/73848)
- **作者**: KeBbboy  **时间**: 2026-12-12 21:25 CST
- **标签**: bug
- **摘要**: ### Motivation  Fixes #70419.  When `kv_quant_mode == KVQuantMode.INT4_PER_TOKEN_HEAD`, `unified_attention()` in `vllm/v1/attention/ops/triton_unified_attention.py` dispatches to `unified_attention_int4()` without forwarding four attention-mask parameters supported by the core Triton kernel:  1. `ch…
