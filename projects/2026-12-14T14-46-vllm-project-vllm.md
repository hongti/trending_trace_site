# vllm-project/vllm — 动态追踪

> 生成时间: 2026-12-14 22:46 CST

## AI 总结

以下是 **vllm-project/vllm** 仓库近期动态的中文简洁摘要：

### 📋 Issue 动态
*   **前缀缓存查找机制探讨 (#74304)**
    提出一项 RFC（意见征集）：当前前缀缓存的 KV block 查找在遇到第一个缺失的 block 时就会停止，作者探讨了这一机制的潜在问题与改进动机。

### 🔧 Pull Request 动态
**1. 性能优化与底层核心**
*   **[Spec Decode] 减少冗余 H2D 拷贝 (#74305)**：优化自适应验证过程，跳过冗余的 Host-to-Device 数据拷贝，提升投机解码效率。
*   **[Perf][GPU] 维护持久化 GPU 缓冲区 (#74301)**：在 GPU 上持久化维护 `cu_num_logits` 缓冲区并增量更新，避免每步都从头重新计算，显著优化 v1 GPU worker 性能。
*   **[Core][KVConnector] 预估优化 (#74302)**：在等待队列的 prefill 预估时间计算中，计入 admission 之前已知的 KV Connector 命中情况，提升调度估算准确性。

**2. 新模型与算法特性支持**
*   **[RL] Qwen4 张量并行推理对齐方案 (#74303)**：针对 Qwen4-35B-A3B 强化学习场景，提供 vLLM 的 rollout 对齐 recipe，解决不同归约顺序或 token 布局导致同一 token 的 log probability 不一致问题。
*   **[Model] Nemotron Shortcut 支持 LoRA (#74298)**：为 Nemotron Shortcut 模型添加 LoRA 支持（处理了 BF16 专家的兼容问题）。
*   **[Mamba][KV Offload] 支持 ReplaySSM 搭配 CPU Offload (#74300)**：解除限制，允许 `--use-replayssm` 与 `SimpleCPUOffloadConnector` 结合使用。

**3. 重构、修复与 CI 维护**
*   **[Refactor] 清理死代码 (#74297)**：移除多个模型中遗留的无用代码。
*   **[Core][Doc] 注册环境变量 (#74299)**：将 `VLLM_SNAPSHOT_TIMEOUT_S` 规范化注册到 `envs.py` 中，避免直接读取系统环境变量。
*   **[Chore] 修复 Override 诊断 (#74296)**：修复第一阶段遗留的关键字、方法和属性覆盖诊断问题。
*   **[CI][KV Offload] 修复测试用例 (#74295)**：修复 #73187 合并后导致的 FS/obj 驱逐和跨 TP 重启提升测试失败的问题。

### 🚀 Release 动态
*   **本期暂无新版本发布**。

---

## 🐛 Issues

### #74304 — [[RFC]: cache lookup stops at the first missing block](https://github.com/vllm-project/vllm/issues/74304)
- **作者**: TheWor1d877  **时间**: 2026-12-14 22:30 CST
- **标签**: RFC
- **摘要**: ### Motivation.  ### Problem  A prefix cache stores KV per block. A block hash is computed from the parent hash and the tokens inside the block, and the lookup walks from block 0 until it meets a missing block. The comment on `find_longest_cache_hit` (`vllm/v1/core/kv_cache_utils.py`) states the rul…

## 🔀 Pull Requests

### #74305 — [[Spec Decode] Skip redundant H2D copies during adaptive verification](https://github.com/vllm-project/vllm/pull/74305)
- **作者**: kirillbilchenko  **时间**: 2026-12-14 22:41 CST
- **标签**: speculative-decoding, mrv2
- **摘要**: ### Motivation  Before either upload is read, `reallocate_drafts` returns its own `cu_num_logits` and overwrites all of `query_start_loc`, including the padded tail. The GPU runner currently uploads both arrays on those steps.  Related work on [live cost estimation](https://github.com/vllm-project/v…

### #74303 — [[RL] Add a Qwen4 rollout alignment recipe for tensor-parallel inference](https://github.com/vllm-project/vllm/pull/74303)
- **作者**: wangx700  **时间**: 2026-12-14 22:18 CST
- **标签**: qwen
- **摘要**: ### Motivation  For Qwen4-35B-A3B reinforcement learning, different reduction orders or token layouts can change the log probability assigned to the same response token. This draft contributes the vLLM rollout part of the four-repository align6645 recipe.  ### Modifications  The rollout scheduler an…

### #74302 — [[Core][KVConnector] Count connector hits known before admission in the waiting prefill estimate](https://github.com/vllm-project/vllm/pull/74302)
- **作者**: sohom-cs  **时间**: 2026-12-14 22:14 CST
- **标签**: documentation, needs-rebase, kv-connector, scheduler, mooncake, nixl
- **摘要**: <!-- markdownlint-disable -->  Stacked on #72397 (itself on #72396): review only the last commit.  ### Motivation  Follow-up to #70906, as [agreed there](https://github.com/vllm-project/vllm/pull/70906#issuecomment-7569740679). `WaitingPrefillEstimator`, which the PP microbatch cap and the DP prefil…

### #74301 — [[Perf][GPU] Maintain persistent cu_num_logits on GPU](https://github.com/vllm-project/vllm/pull/74301)
- **作者**: QRMM  **时间**: 2026-12-14 22:08 CST
- **标签**: mrv2
- **摘要**: ### Purpose Maintain a persistent `cu_num_logits` buffer on GPU and update it incrementally across batch state changes instead of recomputing it from scratch on every step in the v1 GPU worker, reducing host/device overhead during decode/sampling.  ### Changes - Maintain and incrementally update per…

### #74300 — [[Mamba][KV Offload] Allow ReplaySSM with SimpleCPUOffloadConnector](https://github.com/vllm-project/vllm/pull/74300)
- **作者**: arpera  **时间**: 2026-12-14 22:08 CST
- **摘要**: ## Motivation  `--use-replayssm` cannot be combined with any KV connector today. `VllmConfig.validate_mamba_cached_kernel` rejects every `kv_transfer_config`, except for KDA RecoverSSM:  ``` --use-replayssm is incompatible with KV connectors (P/D disaggregation, KV cache offload) ```  This blocks se…

### #74299 — [[Core][Doc] Register VLLM_SNAPSHOT_TIMEOUT_S in envs.py](https://github.com/vllm-project/vllm/pull/74299)
- **作者**: hrithickcodesai  **时间**: 2026-12-14 22:00 CST
- **摘要**: **What**  `VLLM_SNAPSHOT_TIMEOUT_S` is read directly from `os.environ` in `LocalSnapshotTools.__init__` (vllm/snapshot/runtime.py) and is also hand-excluded from the snapshot environment-identity hash next to `VLLM_API_KEY` in the same file. Both places treat it as a user-facing knob, but it was nev…

### #74298 — [[Model] Nemotron Shortcut: support LoRA with BF16 experts (language model only)](https://github.com/vllm-project/vllm/pull/74298)
- **作者**: danisereb  **时间**: 2026-12-14 21:59 CST
- **标签**: needs-rebase, nemotron-shortcut
- **摘要**: ### Motivation  Nemotron Shortcut does not support LoRA: the model does not implement `SupportsLoRA`. Adding it is not enough on its own, for three reasons: - its routed experts use the model's own clamped ReLU² kernels, which do not apply MoE LoRA; - the GDP `in_proj` shards its rows in a custom or…

### #74297 — [[Refactor] Remove multiple dead code in models](https://github.com/vllm-project/vllm/pull/74297)
- **作者**: yewentao256  **时间**: 2026-12-14 21:46 CST
- **标签**: ready, mistral, kimi, minimax
- **摘要**: Remove multiple dead code in models

### #74296 — [[Chore] Fix remaining Phase 1 override diagnostics](https://github.com/vllm-project/vllm/pull/74296)
- **作者**: yashb98  **时间**: 2026-12-14 21:41 CST
- **标签**: performance, rocm, structured-output, intel-gpu, speculative-decoding, torch.compile, ci/build, multi-modality, qwen, deepseek, cpu, kv-connector, nvidia, quantization, mistral, dflash, kimi, kv-cache-manager, glm, minimax, cohere, pooling, nixl
- **摘要**: ### Motivation  This addresses the remaining keyword, method, property and attribute overrides in my Phase 1 PR 3 scope for #72417. Some implementations reject keywords accepted by their base interfaces. For example, `MultiConnector.request_finished(..., block_ids=...)` passed the base contract but …

### #74295 — [[CI][KV Offload] Fix the FS/obj eviction and restart promotion tests after #73187](https://github.com/vllm-project/vllm/pull/74295)
- **作者**: sssqqeer  **时间**: 2026-12-14 21:39 CST
- **标签**: ready, nixl
- **摘要**: ### Motivation  `test_fs_tier.py::test_canonical_fs_eviction_and_cross_tp_restart_promotion` and `test_obj_tier.py::test_obj_tier_eviction_and_cross_tp_restart_promotion` fail on `main` with `AssertionError: Timed out promoting keys [...]`. Both were added in #74190, which merged about 40 minutes af…
