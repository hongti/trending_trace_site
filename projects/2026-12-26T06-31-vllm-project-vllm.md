# vllm-project/vllm — 动态追踪

> 生成时间: 2026-12-26 14:31 CST

## AI 总结

以下是 **vllm-project/vllm** 仓库近期动态的中文摘要：

### 🐛 Issue 动态
近期报告了两个关键 Bug：
1. **GLM-5.3-Flash 启动失败 (#78016)**：在 NVIDIA H20 (SM90) 上使用 vLLM v0.36.0 运行 GLM-5.3-Flash（TP=8, MTP K=3）时，在 CUDA graph 捕获阶段因 `CUDA_ERROR_INVALID_CLUSTER_SIZE` 报错，导致无法正常启动。
2. **Qwen3-Next LoRA 加载异常 (#78011)**：在使用张量并行（TP）加载 Qwen3-Next GDN LoRA 时，B 行矩阵加载逻辑存在错误。

---

### 🔧 Pull Request 动态
近期 PR 主要集中在多硬件架构的 Bug 修复与功能增强：

1. **LoRA 与模型支持**：
   - **#78012**：修复 Qwen3-Next 单输出合并投影中 LoRA B 的张量并行分片问题（对应 Issue #78011）。
   - **#78009**：为 ROCm 平台的 DeepSeek-V4.1 新增跨视觉语言模型、量化激活等组件的 Dense-only LoRA (`r=32`) 原生支持，并保留了 HIP Graph 全捕获。
2. **KV Cache 及连接器修复**：
   - **#78007**：修复 Mooncake Store 区块在流水线并行（PP）不同阶段间的一致性问题。
   - **#78008**：在重置前缀缓存前增加等待机制，确保挂起的传输完成。
   - **#78013**：在权重更新 KV 缓存借用时，将非 Torch 保留和传输缓冲区纳入计算，避免内存分配越界。
   - **#78005**：在 KV 加载后，将未写入的 Drafter KV 排除出前缀缓存，防止污染。
   - **#78014**：在构建 NIXL 连接器元数据时对 `heartbeat_by_engine` 创建快照，防止意外修改。
3. **内核与解码修复**：
   - **#78015**：修复 Triton 统一注意力机制中非因果滑动窗口 V mask 的边界计算错误。
   - **#78017**：在槽位重用时重置自适应验证草稿的有效性，修复推测解码的统计错误。
4. **前端性能优化**：
   - **#78010**：将 `/v1/chat/completions/batch` 的解析和推理 Token 计数任务从事件循环中卸载，避免阻塞主线程。

---

### 🚀 Release 动态：v0.36.0
vLLM 发布了 **v0.36.0** 版本，该版本是一大里程碑更新：
- **规模亮眼**：包含了来自 427 位贡献者的 1,055 次提交（其中迎来了 107 位新贡献者）。
- **核心亮点**：带来了对新模型和多模态的广泛支持（官方摘要中特别提到了跨平台支持的 **Qwen4 MoE** 等新模型特性）。

---

## 🐛 Issues

### #78016 — [[Bug]: GLM-5.3-Flash TP8+MTP fails to start on H20 (SM90) with v0.36.0: CUDA_ERROR_INVALID_CLUSTER_SIZE during CUDA graph capture](https://github.com/vllm-project/vllm/issues/78016)
- **作者**: joeyhacker  **时间**: 2026-12-26 14:29 CST
- **标签**: glm
- **摘要**: ### Describe the bug  GLM-5.3-Flash (TP=8, MTP K=3) fails to complete startup on NVIDIA H20 (SM90, 78 SMs) with vLLM v0.36.0. The engine loads weights, engages the new Hopper specialized-decode path, then dies during CUDA graph capture with `CUDA_ERROR_INVALID_CLUSTER_SIZE` (912) from `cuGraphInstan…

### #78011 — [[Bug]: Qwen3-Next GDN LoRA loads incorrect B rows with tensor parallelism](https://github.com/vllm-project/vllm/issues/78011)
- **作者**: Lei9Yang  **时间**: 2026-12-26 13:36 CST
- **标签**: qwen
- **摘要**: ### Your current environment  - vLLM Python source at `89353a379f439ce2ea8daa0c12ed00c741290b37`, native extensions from `0.36.0rc1.dev868+g4a12e1065` - Linux, 4 × NVIDIA RTX PRO 5000 72 GB, PyTorch 2.14.0+cu130, Transformers 5.25.1, Python 3.13 - BF16, eager mode, TP 1/2/4, regular and fully sharde…

## 🔀 Pull Requests

### #78017 — [[Bugfix][Spec Decode] Reset adaptive verification draft validity on slot reuse](https://github.com/vllm-project/vllm/pull/78017)
- **作者**: tgghzyh  **时间**: 2026-12-26 14:29 CST
- **标签**: bug, speculative-decoding, mrv2
- **摘要**: ### Motivation  Run the same 65-token prompt twice with adaptive verification enabled. The second request hits 64 cached tokens. On its first step, the estimator counts go from `[3, 3]` to `[4, 3]` even though the request hasn't proposed a draft yet.  The scheduler pads that step with placeholder dr…

### #78015 — [[Bugfix][Kernel] Use qpos_hi for non-causal sliding-window V mask in Triton unified attention](https://github.com/vllm-project/vllm/pull/78015)
- **作者**: zono-Zelin  **时间**: 2026-12-26 14:23 CST
- **标签**: bug
- **摘要**: ### Motivation  Fixes #77994.  In `kernel_unified_attention`, the `SLIDING_WINDOW and not MASK_V_IN_LOAD` V-mask block evaluated both the left and right sliding-window bounds using `qpos_lo = q_block_local_idx * BLOCK_Q`. When `BLOCK_Q > 1` and attention is non-causal (`USE_CAUSAL=False` or `per_seq…

### #78014 — [[Bugfix][KV Connector][NIXL] Snapshot heartbeat_by_engine in build_connector_meta](https://github.com/vllm-project/vllm/pull/78014)
- **作者**: kaitzu868  **时间**: 2026-12-26 14:16 CST
- **标签**: bug, kv-connector, nixl
- **摘要**: ## Summary  In `NixlBaseConnectorScheduler.build_connector_meta()`, the full-round heartbeat branch assigned `meta.heartbeat_by_engine = self._heartbeat_by_engine` directly. Unlike `_reqs_need_send`, `_reqs_in_batch`, and `_reqs_not_processed` (which are rebound to fresh containers at the end of `bu…

### #78013 — [[Core][KV Cache] Account for non-torch reserve and transfer buffers in weight-update KV cache loan](https://github.com/vllm-project/vllm/pull/78013)
- **作者**: hlin99  **时间**: 2026-12-26 13:41 CST
- **摘要**: ### Motivation  When `ExtensibleKVCache` is enabled, `measure_kv_cache_blocks` commits nearly all free device memory to the KV cache and caps PyTorch's caching allocator (`torch_memory_limit`) so `KV_CACHE_NON_TORCH_RESERVE_BYTES` (512 MiB) remains free for allocations outside PyTorch (NCCL/RCCL com…

### #78012 — [[Bugfix][LoRA] Fix TP sharding of LoRA B for single-output merged projections](https://github.com/vllm-project/vllm/pull/78012)
- **作者**: Lei9Yang  **时间**: 2026-12-26 13:39 CST
- **标签**: bug
- **摘要**: ### Motivation  Fixes #78011.  Qwen3-Next keeps each of `in_proj_qkvz` and `in_proj_ba` in a single output partition to preserve the interleaved GDN layout. The base loader takes contiguous rows on each TP rank, but `ColumnParallelLinearWithLoRA` always took rows from both halves of a merged project…

### #78010 — [[Bugfix][Frontend] Offload batch chat parsing from the event loop](https://github.com/vllm-project/vllm/pull/78010)
- **作者**: howardjaw  **时间**: 2026-12-26 13:29 CST
- **标签**: bug, frontend
- **摘要**: ### Motivation  `/v1/chat/completions/batch` waits for all conversations to finish, then runs `parser.parse()` and `parser.count_reasoning_tokens()` for each one directly on the event loop. Nothing in that loop yields, so the pause is the sum over the whole batch. Until it ends, the API server answe…

### #78009 — [[ROCm][DSv4.1][LoRA] Add dense-only LoRA support across VL model, QuantizedActivation, DecoderReplay, and amd_kernels](https://github.com/vllm-project/vllm/pull/78009)
- **作者**: aoshen02  **时间**: 2026-12-26 13:27 CST
- **标签**: rocm, deepseek, quantization
- **摘要**: ## Summary Adds native Dense-7 LoRA (`r=32`) support for DeepSeek-V4.1 on ROCm (`amd_kernels` + `aiter_mega_moe` + `DSpark` MTP), keeping all `amd_kernels` routes and FULL HIP Graph capture enabled without silent LoRA bypass or slow-path fallback.  ## Changes - **LoRA layer & config plumbing (`vllm/…

### #78008 — [[Bugfix][HiSparse] Wait for pending transfers before resetting prefix cache](https://github.com/vllm-project/vllm/pull/78008)
- **作者**: AdamAlhousiki  **时间**: 2026-12-26 13:27 CST
- **标签**: bug, scheduler, kv-cache-manager, hisparse
- **摘要**: Fixes #77975.  ## Summary - Guard `Scheduler.reset_prefix_cache` (`vllm/v1/core/sched/scheduler.py`) with an optional `kv_cache_manager.has_pending_block_leases` hook (`vllm/v1/core/kv_cache_manager.py`, wired to `coordinator.has_pending_work` in `vllm/v1/hisparse/coordinator.py`). Return `False` wi…

### #78007 — [[Bugfix][KV Connector] Keep Mooncake Store chunks consistent across PP stages](https://github.com/vllm-project/vllm/pull/78007)
- **作者**: KaisennHu  **时间**: 2026-12-26 13:24 CST
- **标签**: bug, documentation, kv-connector, mooncake
- **摘要**: ### Motivation  Fixes #78006. When a PP stage has no layers for a hybrid cache group, it falls back to rank-local storage for every group. Other stages can still use Store TP. Lookup then applies the owner's chunk boundaries to all stage prefixes, which can either hide a complete page or count a pag…

### #78005 — [[Bugfix][Core] Keep unwritten drafter KV out of the prefix cache after a KV load](https://github.com/vllm-project/vllm/pull/78005)
- **作者**: hallerite  **时间**: 2026-12-26 13:21 CST
- **标签**: bug, kv-cache-manager
- **摘要**: ### Motivation  With a DFlash/DSpark drafter and a KV connector (e.g. CPU offloading), the drafter can read KV that nobody wrote. The target model's KV is not affected.  The drafter reads KV only in the window before the *request's* end, so a connector's hit may lack drafter blocks before that windo…

## 🚀 Releases

### [v0.36.0](https://github.com/vllm-project/vllm/releases/tag/v0.36.0)
- **作者**: khluu  **时间**: 2026-12-25 18:21 CST
- **摘要**: # v0.36.0  ## Highlights  This release features 1,055 commits from 427 contributors (107 new)!  * **New models & multimodal support**: Qwen4 MoE across NVIDIA, AMD ROCm, and Intel XPU with RedHat NVFP4 and DGX Spark recipes (#71659, #71866, #60650, #74366); Amazon-FMR Ergo on NVIDIA and AMD MI350X/M…
