# vllm-project/vllm — 动态追踪

> 生成时间: 2026-12-13 21:47 CST

## AI 总结

以下是 **vllm-project/vllm** 仓库近期动态的中文摘要：

### 🚀 Pull Request
近期 PR 主要集中在性能优化、核心 Bug 修复以及对新硬件/新模型的支持：

**1. 新特性与功能**
* **Qwen4 批不变性支持**（#74025）：为 Qwen4 模型引入了批不变性（Batch invariance）支持，涵盖了 PLE 短卷积、QSA 注意力机制和索引器。
* **KV Offload 优化**（#74021）：新增了“仅用于抢占（Preemption-only）”的可选 CPU 卸载机制，进一步优化了 KV 缓存的内存管理策略。

**2. 性能优化**
* **GDN 预填充性能提升**（#74026, #74023）：Triton/FLA GDN prefill 现支持在状态缓存上就地运行，避免了不必要的内存拷贝；同时优化了前缀缓存下的元数据暂存过程，将所有 GDN 组的状态索引合并到单次启动中，提升了执行效率。

**3. 重要 Bug 修复**
* **解析器**（#74029）：修复了在 `include_reasoning=false` 时 Beam 模板语法被错误丢弃的问题。
* **量化**（#74027）：修复了 ModelOpt NVFP4 在处理融合投影（如 qkv_proj）时全局缩放比例使用错误的问题。
* **硬件平台**（#74024）：修复了 ROCm 在混合 GPU 主机上错误描述可见 GPU（忽略了环境变量）的问题。
* **计算算子**（#74022）：修复了 `cutlass_w4a8_mm` 在接收到非连续或未对齐操作数时静默计算出错误结果的问题，现改为直接拒绝。
* **模型适配**（#74020）：移除了 Inkling 2 中 tile-8 TRT-LLM-gen 专家 GEMM，修复了导致的 CI 失败。

**4. 测试**
* **混合模型测试**（#74028）：增加了对混合模型（如 Nemotron Shortcut、Kimi-K3.1）自定义 KV 缓存块大小 Hook 的测试覆盖。

### 🐛 Issue
* 本次提供的数据中未包含近期的 Issue 动态。

### 🏷️ Release
* 本次提供的数据中未包含近期的 Release 动态。

---

## 🔀 Pull Requests

### #74029 — [[Bugfix][Parser] Keep the Beam template grammar when include_reasoning=false](https://github.com/vllm-project/vllm/pull/74029)
- **作者**: dundysm  **时间**: 2026-12-13 21:33 CST
- **标签**: bug, tool-calling, beam
- **摘要**: ### Motivation  With `--reasoning-parser beam --tool-call-parser beam`, a chat request whose prompt leaves the reasoning channel open (the generation prompt ends inside `<|channel|>analysis<|message|>`) fails when it also sets `include_reasoning: false`:  - `tool_choice="required"` or a named tool c…

### #74028 — [[Test] Check that hybrid models' packed block size hook is used](https://github.com/vllm-project/vllm/pull/74028)
- **作者**: roigarnettNvidia  **时间**: 2026-12-13 21:21 CST
- **标签**: ready
- **摘要**: ### Motivation  Nemotron Shortcut (#71062) and Kimi-K3.1 size their KV cache blocks themselves with the model-class hook `get_packed_hybrid_block_size`. At startup, `Platform.update_block_size_for_backend` calls it through `_align_hybrid_block_size`. If that call is removed, these models still start…

### #74027 — [[Bugfix][Quantization] ModelOpt NVFP4: use each fused projection's own global scale](https://github.com/vllm-project/vllm/pull/74027)
- **作者**: netanel-haber  **时间**: 2026-12-13 21:06 CST
- **标签**: bug, quantization
- **摘要**: ### Motivation  ModelOpt NVFP4 checkpoints store a global weight scale per projection, but the NVFP4 GEMM takes one per layer. For a layer that fuses projections, such as q, k and v into `qkv_proj`, vLLM uses the largest and only warns, so each projection with a smaller scale gives outputs (largest …

### #74026 — [[Perf][GDN] Run Triton/FLA GDN prefill on the state cache in place](https://github.com/vllm-project/vllm/pull/74026)
- **作者**: wangsh2002  **时间**: 2026-12-13 21:05 CST
- **标签**: qwen
- **摘要**: ### Motivation  #72950 enabled in-place SSM state cache access for the FlashInfer GDN prefill backend, but the Triton/FLA GDN prefill path still copies states out and back on every prefill step. This path is used on GPUs without FlashInfer GDN prefill (e.g. SM86, ROCm), under `VLLM_BATCH_INVARIANT=1…

### #74025 — [[Feature] Batch invariance for Qwen4 (PLE short conv, QSA attention and indexer)](https://github.com/vllm-project/vllm/pull/74025)
- **作者**: bfoing  **时间**: 2026-12-13 20:54 CST
- **标签**: qwen, batch-invariance
- **摘要**: ## Overview  With `VLLM_BATCH_INVARIANT=1`, a Qwen4 engine (#71659) refused to start: at the PLE short conv, then at the QSA indexer and attention (`RuntimeError: VLLM batch_invariant mode is not supported for QWEN4_EXP_QSA_INDEXER.`). This PR makes those paths batch invariant on CUDA. With the GDN …

### #74024 — [[Bugfix][ROCm] Describe the visible GPU, not an amdsmi index, on mixed-GPU hosts](https://github.com/vllm-project/vllm/pull/74024)
- **作者**: klin-amd  **时间**: 2026-12-13 20:50 CST
- **标签**: bug, rocm, ci/build
- **摘要**: ### Motivation  amdsmi lists every GPU of the host in its own order and ignores `ROCR_VISIBLE_DEVICES`, `HIP_VISIBLE_DEVICES` and `CUDA_VISIBLE_DEVICES`. `vllm/platforms/rocm.py` indexes that list as if it were the list of visible devices:  | value | read from | | --- | --- | | `_GCN_ARCH` (selects …

### #74023 — [[Perf][GDN] Stage every GDN group's FULL-graph state indices in one launch](https://github.com/vllm-project/vllm/pull/74023)
- **作者**: terafin  **时间**: 2026-12-13 20:47 CST
- **摘要**: ### Motivation  Under prefix caching, MRV2 derives each later GDN KV cache group's metadata via `update_block_table()`, which stages that group's state indices with its own `copy_` + `fill_`. With HiSparse on Qwen4-35B-A3B there are 56 groups: ~100 small launches per decode step, and 16.6% of the TP…

### #74022 — [fix: reject non-contiguous and unaligned operands in cutlass_w4a8_mm](https://github.com/vllm-project/vllm/pull/74022)
- **作者**: abd1rahmane  **时间**: 2026-12-13 20:43 CST
- **标签**: nvidia
- **摘要**: cutlass_w4a8_mm forwarded a, b_q and b_group_scales to CUTLASS with packed strides derived only from the problem shape, so a non-dense view silently computed a GEMM over the wrong memory and a contiguous slice with an unaligned base address failed TMA descriptor initialization after the kernel had a…

### #74021 — [[KV Offload] Add opt-in preemption-only CPU offloading](https://github.com/vllm-project/vllm/pull/74021)
- **作者**: baichui2  **时间**: 2026-12-13 20:40 CST
- **标签**: documentation, kv-connector, nixl
- **摘要**: ### Motivation  Part of #33689, following the discussion with @orozery and the earlier proposal in #32398.  The current offloading connector stores KV chunks eagerly as they are computed (`StoreTrigger.ON_COMPUTE`), even for requests that are never preempted.  This PR introduces an opt-in mode (`"pr…

### #74020 — [[Bugfix][Model] Inkling 2: drop the tile-8 TRT-LLM-gen expert GEMMs](https://github.com/vllm-project/vllm/pull/74020)
- **作者**: hlin99  **时间**: 2026-12-13 19:51 CST
- **标签**: bug, nvidia, inkling
- **摘要**: ## Purpose  Fixes the nightly CI failure `:nvidia: (B200) Inkling Shard 1/3` (`tests/models/inkling2/test_moe.py::test_bmm_matches_dequantized_matmul`): https://buildkite.com/vllm/ci/builds/110403  The tile-8 NVFP4 TRT-LLM-gen expert GEMM (`t128x8x512_s5_..._c1x1x1`, the only NVFP4 config without 2-…
