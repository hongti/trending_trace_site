# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-12-24 14:37 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm-ascend** 近期动态的中文摘要：

### 🐛 Issue
* **配置项在 Dense 模型上静默失效 (#28181)**
  用户反馈 `additional_config={"enable_fused_mc2": 1}` 配置仅对包含 MoE 层的模型生效（融合 HCCL MC2 的 dispatch/combine）。在纯 Dense 模型上使用时没有任何效果，且系统不会报错（静默忽略），可能导致用户误解配置已生效。

### 🚀 Pull Request
近期 PR 主要集中在**性能优化**、**新特性支持**及**底层重构**：

* **性能优化**
  * **KV Offload 加速 (#28185)**：为 `NPUOffloadingWorker` 引入专用的加载处理器处理加速传输，避免阻塞当前执行步骤。
  * **注意力机制复用 (#28177)**：当批次输入未改变时，复用 FA3 调度器元数据和 tiling，避免重复计算。
  * **QSA 压缩缓存大幅提速 (#28176)**：通过 2D 4-tap burst 优化 QSA 压缩缓存内核，BF16 下提速 5.06 倍，FP8 E4M3 下提速 5.30 倍。
  * **算子级优化 (#28175)**：通过 2D gate load 和直接半旋转优化 `split_qkv_rmsnorm_mrope_kernel`（适配 Qwen3-VL/Qwen4 等模型），在降低开销的同时提升性能。
  * **GDN 模型批处理优化 (#28183)**：在 GDN 模型（如带 MTP 的 Qwen4）的混合推测解码与分块预填充批次中，避免使用 GatherV2 和 IndexPutV2 算子以提升效率。

* **新特性与文档**
  * **多源 HCCL 权重广播 (#28184)**：跟随上游 vLLM 脚步，支持多源 HCCL 权重广播，允许多个 trainer ranks 发送参数。
  * **GPT-OSS-120B BF16 部署指南 (#28182)**：新增 Ascend 单节点 GPT-OSS-120B BF16 预设方案，并补充了离线加载 Harmony encodings 的文档。

* **Bug 修复**
  * **NUMA 迁移异常修复 (#28178)**：修复了 KV Offload 中，对可分页共享 offload mmaps 错误执行进程级 `migratepages`（NUMA 迁移）的问题。

* **重构与测试**
  * **清理过期 CPP 逻辑 (#28180)**：移除混合 Mamba PCP 路径中已失效的动态 chunk size CPP 相关检查。
  * **测试架构分离 (#28179)**：将 E2E runners 和模型评估器从 pytest 发现机制中分离，避免 pytest 误收集内部/外部 DP 实现。

### 📦 Release
* 本期动态内无新版本发布。

---

## 🐛 Issues

### #28181 — [[Config] additional_config.enable_fused_mc2 is silently ignored on dense models](https://github.com/vllm-project/vllm-ascend/issues/28181)
- **作者**: gaorongchun  **时间**: 2026-12-24 14:24 CST
- **摘要**: ### Describe the bug  `additional_config={"enable_fused_mc2": 1}` only fuses MoE dispatch/combine (HCCL MC2). When it is set on a **dense** model without MoE layers, it has no effect and is **silently ignored** — startup completes without any message, so users cannot tell that the switch is a no-op.…

## 🔀 Pull Requests

### #28185 — [[Performance][KV Offload] Use a dedicated load handler for expedited transfers in `NPUOffloadingWorker`](https://github.com/vllm-project/vllm-ascend/pull/28185)
- **作者**: HF-001  **时间**: 2026-12-24 14:35 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it? Upstream vLLM's OffloadingConnectorWorker submits step-synchronous KV loads with expedited=True and blocks the current step until they complete (worker.wait(sync_job_ids)), while CPUOffloadingWorker isolates these loads on a dedicated handler/stream so they do…

### #28184 — [[Feature][WeightTransfer] Support multi-source HCCL weight broadcast](https://github.com/vllm-project/vllm-ascend/pull/28184)
- **作者**: YuhanBai  **时间**: 2026-12-24 14:29 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Upstream vLLM introduced multi-source NCCL weight broadcast (PR #62557) and unified parameter ownership metadata (PR #63256), allowing multiple trainer ranks that own disjoint parameter shards to broadcast directly to inference workers without gathering all w…

### #28183 — [[Performance][GDN] Avoid GatherV2 and IndexPutV2 for contiguous mixed spec/non-spec batches](https://github.com/vllm-project/vllm-ascend/pull/28183)
- **作者**: pbhfcycssjlmm  **时间**: 2026-12-24 14:27 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it  In mixed speculative-decode + chunked-prefill batches for Gated Delta Net (`GDN`) models (e.g., Qwen4 / Qwen3.5 with MTP), the scheduler typically groups speculative decode requests and non-speculative prefill requests into two contiguous spans (prefix or suff…

### #28182 — [[Doc] Add GPT-OSS-120B BF16 recipe for Ascend](https://github.com/vllm-project/vllm-ascend/pull/28182)
- **作者**: duanzhaol  **时间**: 2026-12-24 14:25 CST
- **标签**: recipe
- **摘要**: ### What this PR does / why we need it?  Add single-node Ascend presets for GPT-OSS-120B BF16 and document how to load Harmony encodings offline.  ### Does this PR introduce _any_ user-facing change?  No. This change updates recipe documentation only.  ### How was this patch tested?  Both presets pa…

### #28180 — [[Refactor][Core] Remove stale references to dynamic chunk size CPP](https://github.com/vllm-project/vllm-ascend/pull/28180)
- **作者**: li1how  **时间**: 2026-12-24 14:22 CST
- **标签**: documentation, module:tests, module:core
- **摘要**: ### What this PR does / why we need it?  #21310 removed dynamic chunk size Chunked Pipeline Parallelism (CPP). The hybrid Mamba PCP path still checks `is_cpp_profile`, although no input batch sets it. The scheduler documentation also still advertises CPP as compatible with ShortRequestFirst.  - Drop…

### #28179 — [[Refactor][Test] Separate E2E runners and model evaluators from pytest discovery](https://github.com/vllm-project/vllm-ascend/pull/28179)
- **作者**: zhangxinyuehfad  **时间**: 2026-12-24 14:21 CST
- **标签**: documentation, ci/build, module:tests, ai-review
- **摘要**: ### What this PR does / why we need it?  Keep the shared multi-node pytest entry point and move the internal and external DP implementations into runner modules. This prevents pytest from collecting the implementations as separate tests.  Run LM/VLM, ASR and reward model evaluations by explicit file…

### #28178 — [[BugFix][KV Offload] Skip NUMA migration for pageable shared offload mmaps](https://github.com/vllm-project/vllm-ascend/pull/28178)
- **作者**: haoyuzhang123  **时间**: 2026-12-24 14:18 CST
- **标签**: module:tests, module:core
- **摘要**: # [BugFix][KV Offload] Skip NUMA migration for pageable shared offload mmaps  ## What this PR does / why we need it  `CpuAlloc.bind_memory()` runs a process-wide `migratepages` after worker warmup whenever `enable_cpu_binding=true` (the default). The guard added in #24160 only skips this migration f…

### #28177 — [[Perf][Attention] Reuse FA3 scheduler metadata and tiling for unchanged batch inputs](https://github.com/vllm-project/vllm-ascend/pull/28177)
- **作者**: JhihJian  **时间**: 2026-12-24 14:00 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  In `vllm_ascend/attention/flash_attention_v3.py`, `get_scheduler_metadata` (`ComputeFAMetadataV3`) is executed repeatedly when multiple attention metadata builds share identical batch geometry and unchanged `query_start_loc` / `seq_lens` tensors (for example …

### #28176 — [[Performance] Persist QSA compressed cache kernel with 2D 4-tap burst (up to 5.3x)](https://github.com/vllm-project/vllm-ascend/pull/28176)
- **作者**: pbhfcycssjlmm  **时间**: 2026-12-24 13:59 CST
- **标签**: module:ops
- **摘要**: ### What this PR does  Optimizes `_compress_qsa_groups_norm_mrope_store_segments_kernel` in `vllm_ascend/ops/triton/qwen4_exp/qsa_compressed_cache.py` for **up to 5.06x (BF16) / 5.30x (FP8 E4M3)** pure device speedup on Ascend 950DT with **0 bit diffs (`rtol=0, atol=0`)** and no new environment flag…

### #28175 — [[Performance] Optimize split_qkv_rmsnorm_mrope_kernel via 2D gate load and direct half-rotary](https://github.com/vllm-project/vllm-ascend/pull/28175)
- **作者**: pbhfcycssjlmm  **时间**: 2026-12-24 13:49 CST
- **标签**: module:ops
- **摘要**: ### What this PR does  Optimizes `split_qkv_rmsnorm_mrope_kernel` in `vllm_ascend/ops/triton/linearnorm/split_qkv_rmsnorm_mrope.py` (shared across Qwen3-VL, Qwen3.5, and Qwen4Exp QSA) while **reducing net kernel code by 123 lines** (`+119 / -242`) with **0.0000 bit-exact parity** and no new environm…
