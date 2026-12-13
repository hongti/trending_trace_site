# verl-project/verl — 动态追踪

> 生成时间: 2026-12-13 21:46 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl** 近期动态的中文摘要。

由于本次提供的数据仅包含 Pull Request (PR) 活动，没有 Issue 和 Release 的相关信息，因此以下重点归纳近期的 PR 动态。

### 🛠️ Pull Requests (代码合并请求)
本批次 PR 主要集中在修复多框架兼容性、并行训练边界条件、算子精度以及资源泄漏等问题。可按模块归类如下：

**1. Rollout 与推理引擎兼容性修复**
*   **#9217 [sglang]**：修复 `TokenOutput` 丢失 SGLang 前缀缓存命中次数的问题，恢复相关计数信息的上报。
*   **#9215 [teacher rollout]**：修复 `MultiTeacherModelManager` 错误地将教师模型（Teacher）的 `LLMServerClient` 绑定到学生配置上的问题，改为正确使用教师 rollout 配置。
*   **#9208 [vLLM]**：使 `batch_invariant` 对数概率计算与 vLLM 0.34+ 版本采样器的底层公式保持一致，确保计算结果匹配。

**2. 分布式并行与权重同步修复**
*   **#9210 [megatron, ckpt]**：修复 Megatron（开启 mbridge 且多维并行 TP×CP×PP×DP×EP×ETP）配合 vLLM 在使用 `delta_export` / `sharded_nixl` 时的三个端到端 Bug，支持分组导出 MoE 及 ETP>1。
*   **#9209 [ckpt, vLLM]**：修复 VeOmni 训练器（SP×EP×FSDP/HSDP）与 vLLM rollout 之间进行 `sharded_nixl` 权重同步时的两个并行兼容性 Bug。

**3. 硬件层与底层算子修复**
*   **#9214 [hardware]**：修复 `NixlEngine` 在执行 `quiesce()` 并发运行时的句柄生命周期 Bug，防止出现双重释放和错误被吞没的问题。
*   **#9212 [worker]**：在 NVFP4 Triton 量化 kernel 中使用 64 位（`int64`）行和块索引，防止指针偏移过大导致的溢出问题。
*   **#9213 [fsdp]**：修复 FSDP1 在单卡等未分片场景下，进行 offload/load 时未正确重新指向 `flat_param` 视图的问题。

**4. 训练器逻辑与奖励机制修复**
*   **#9211 [trainer]**：修复 SFT trainer 中 `train_time` 初始化后未累加的问题，确保运行结束时打印的训练总耗时正确。
*   **#9216 [reward]**：修复超大奖励请求在休眠期间被取消时，预扣 token 未退回导致的泄漏问题。

---

### ⚠️ Issues (问题讨论)
*   本次更新数据中未包含近期 Issue 动态。

### 🚀 Releases (版本发布)
*   本次更新数据中未包含近期 Release 动态。

---

## 🔀 Pull Requests

### #9217 — [[rollout, sglang] fix: surface prefix-cache hit counts in TokenOutput](https://github.com/verl-project/verl/pull/9217)
- **作者**: Lei9Yang  **时间**: 2026-12-13 21:05 CST
- **摘要**: ### What does this PR do?  SGLang reports how many prompt tokens each request served from its prefix cache, but verl drops that count when building `TokenOutput`. The cache versioning test currently patches the tokenizer manager inside the Ray actor to read it.  Forward `meta_info["cached_tokens"]` …

### #9216 — [[reward] fix: refund tokens when an oversized acquire is cancelled](https://github.com/verl-project/verl/pull/9216)
- **作者**: Lei9Yang  **时间**: 2026-12-13 20:06 CST
- **摘要**: ### What does this PR do?  Addresses V48 in #9052. An oversized reward request reserves its tokens before sleeping. If the caller cancels during that sleep, the reward callback never runs, but the reservation still delays later requests. For example, cancelling a 10-token request on a full 5-token b…

### #9215 — [[rollout, trainer] fix: use teacher rollout config instead of student config in teacher LLMServerClient](https://github.com/verl-project/verl/pull/9215)
- **作者**: shangrilar  **时间**: 2026-12-13 19:46 CST
- **摘要**: ### What does this PR do?  Fixes `MultiTeacherModelManager.get_client()` binding every teacher `LLMServerClient` to the student rollout config (`config.actor_rollout_ref.rollout`) instead of each teacher's own `teacher_model_config.inference` (`RolloutConfig`).  Currently, `LLMServerClient.generate(…

### #9214 — [[hardware] fix: prevent double-release and error swallowing on NixlEngine quiesce](https://github.com/verl-project/verl/pull/9214)
- **作者**: shangrilar  **时间**: 2026-12-13 19:46 CST
- **摘要**: ### What does this PR do?  Follow-up to #8940 (`cc @jianjunzhong @wuxibin89`). Fixes two handle-lifecycle bugs in `NixlEngine` (`verl/plugin/platform/p2p/backends/nixl.py`) when `quiesce()` runs concurrently with active transfers, bringing `NixlEngine` to parity with `HixlEngine`:  1. **Prevent nati…

### #9213 — [[fsdp] fix: re-point unsharded flat_param views on FSDP1 offload/load](https://github.com/verl-project/verl/pull/9213)
- **作者**: wanglei875  **时间**: 2026-12-13 17:47 CST
- **摘要**: ### What does this PR do?  Fixes #9178.  When FSDP1 runs with `use_orig_params=False` and an unsharded `FlatParameter` (e.g. single-rank FSDP1), `FlatParamHandle.flat_param_to(...)` moves `flat_param.data` to the target device but only re-points module views when `self._use_orig_params` is `True`. A…

### #9212 — [[worker] fix: use int64 offsets in NVFP4 Triton kernels](https://github.com/verl-project/verl/pull/9212)
- **作者**: wanglei875  **时间**: 2026-12-13 17:45 CST
- **摘要**: ### What does this PR do?  Fixes #8990.  Use 64-bit (`tl.int64`) row and block indices in `_quantize_nvfp4_kernel` and `_fake_quantize_nvfp4_kernel` (`verl/workers/qat/kernel/nvfp4.py`) so pointer offset arithmetic (`rows * stride_xm`, `rows * (N // 2)`, `rows * (N // 16)`) does not overflow signed …

### #9211 — [[trainer] fix: accumulate train step time in SFT trainers](https://github.com/verl-project/verl/pull/9211)
- **作者**: cyin-git  **时间**: 2026-12-13 16:04 CST
- **摘要**: ### What does this PR do?  Fixes the end-of-run summary in both SFT trainers: `fit()` initializes `train_time = 0` and never accumulates into it, so the final line always prints  ```text Total time for train steps: 0.00s ```  no matter how long training actually ran (verified on a real run: 4 real t…

### #9210 — [[megatron, ckpt] fix: support grouped-export MoE and ETP>1 in delta_export and sharded_nixl](https://github.com/verl-project/verl/pull/9210)
- **作者**: jianjunzhong  **时间**: 2026-12-13 13:58 CST
- **摘要**: Supersedes #8812.  ## Summary  Fixes three end-to-end bugs uncovered when running Megatron (`use_mbridge=True`, `TP x CP x PP x DP x EP x ETP`) + vLLM with `delta_export` / `sharded_nixl` across non-grouped MoE (`Qwen3-30B-A3B`) and grouped-export 3D MoE (`Qwen3.5-35B-A3B`):  ### 1. Grouped-export M…

### #9209 — [[ckpt, rollout, vllm] fix: support multi-dim VeOmni ep_fsdp shards and aggregate vLLM DP collective_rpc](https://github.com/verl-project/verl/pull/9209)
- **作者**: jianjunzhong  **时间**: 2026-12-13 10:08 CST
- **摘要**: ### What does this PR do?  Fixes two parallelism-compatibility bugs encountered in disaggregated `sharded_nixl` weight synchronization between VeOmni trainers (`SP × EP × FSDP/HSDP`) and vLLM rollouts (`TP × DP × EP`):  1. **Multi-dimensional `BlockPlacement` shards for VeOmni `ep_fsdp > 1`** (`verl…

### #9208 — [[fsdp, training_utils, doc, tests] fix: batch_invariant log-probs match the vLLM 0.34+ sampler](https://github.com/verl-project/verl/pull/9208)
- **作者**: cr-gao  **时间**: 2026-12-13 09:44 CST
- **摘要**: ### What does this PR do?  Follow-up to #8026. `logprobs_from_logits(batch_invariant=True)` computes fp32 logits / temperature, fp32 `log_softmax`, gather. That is the formula of `vllm/v1/sample/sampler.py`, which vLLM 0.34.0 removed. The sampler left (`vllm/v1/worker/gpu/sample/`) is not bitwise eq…
