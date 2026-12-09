# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-12-09 19:54 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm-ascend** 最近的动态摘要：

### 🐛 Issue 动态
*   **#25364 每日测试失败告警**：自动化机器人报告 2026-12-09 的每日例行测试（v0.34.0 版本，a3-2 卡）出现失败，提示需要团队介入检查。

### 🔀 Pull Request (PR) 动态

**1. 新特性与性能优化**
*   **#25373 跨 shape 和 worker 批量静态内核编译**：优化图编译流程，避免为每个 capture shape 和 worker 重复编译静态内核，减少编译耗时。
*   **#25365 适配上游 vLLM**：将 vllm-ascend 代码适配至 vLLM main 分支 12 月 8 日的最新提交，保持与上游同步。

**2. Bug 修复与精度提升**
*   **#25363 修复 RMSNorm 溢出问题**：在 `triton_rms_kernel` 中将方差累加改用 FP32 计算，以防止 FP16 精度下发生溢出。
*   **#25372 修复 MC2 偏移量溢出**：将 AscendC MC2 `dispatch_ffn_combine` 系列算子的 workspace 偏移量扩展至 64 位，解决大偏移导致的寻址问题。
*   **#25367 修复采样逻辑**：支持紧凑采样 ID 生成，并对 top-k/top-p 输入进行归一化处理。
*   **#25366 修复 CPU 测试失败**：修复了因上游 vLLM 不再导出 `FullAttention` 导致的优先级抢占测试报错问题。

**3. 版本维护与反向移植 (针对 `releases/v0.34.0`)**
*   **#25368**：移植 HiSparse 性能优化，通过协作波加速 A3 驻留解析。
*   **#25370**：在 NPU worker 预热结束后冻结 Python GC 堆，防止自动垃圾回收带来的性能抖动。
*   **#25371**：强制要求显式配置 AscendStore KV pool 独立参数，增强配置规范。

**4. 文档更新**
*   **#25369**：自动修复并更新了 8 个 AIDD 相关的用户指南和配置文档。

### 🚀 Release 动态
*   本次提供的数据中暂无新的 Release 版本发布信息。

---

## 🐛 Issues

### #25364 — [Daily test failure on 2026-12-09 17:00 - run 48266234665 - please check](https://github.com/vllm-project/vllm-ascend/issues/25364)
- **作者**: github-actions[bot]  **时间**: 2026-12-09 19:03 CST
- **摘要**: <!-- vllm-ascend-daily:48266234665 -->  ## Schedule Daily Tests  [Run #48266234665](https://github.com/vllm-project/vllm-ascend/actions/runs/48266234665)  ## UT  <!-- daily-failure:566d942dd092ea94f14d7ba6cd0e9efabe1350d6e658dff40a2e3e49b4fb59f5 --> - [run-all-tests (v0.34.0) / a3-2 card-(part 4-5)]…

## 🔀 Pull Requests

### #25373 — [[Feature][Graph] Batch static kernel compilation across shapes and workers](https://github.com/vllm-project/vllm-ascend/pull/25373)
- **作者**: Leetrytry  **时间**: 2026-12-09 19:54 CST
- **摘要**: ### What this PR does / why we need it?  Resubmission of #24324, rebased onto current main. Static kernel preparation currently repeats compilation for each capture shape and worker. This adds opt-in batching across capture descriptors and single-node TP/DP workers: collect operator dumps, deduplica…

### #25372 — [[BugFix][Ops] Widen MC2 dispatch_ffn_combine workspace offsets to 64-bit](https://github.com/vllm-project/vllm-ascend/pull/25372)
- **作者**: qhy991  **时间**: 2026-12-09 19:47 CST
- **摘要**: ### What this PR does / why we need it  Across all three AscendC MC2 `dispatch_ffn_combine` variants (`dispatch_ffn_combine`, `dispatch_ffn_combine_bf16`, and `dispatch_ffn_combine_w4_a8`), workspace size calculation in host tiling (`cocWorkspace`) and workspace sub-buffer pointer calculation in dev…

### #25371 — [[Backport][v0.34] Require explicit standalone KV pool configuration](https://github.com/vllm-project/vllm-ascend/pull/25371)
- **作者**: weijinqian0  **时间**: 2026-12-09 19:39 CST
- **标签**: documentation, module:tests
- **摘要**: ### What this PR does / why we need it?  Backport the explicit AscendStore KV pool standalone configuration check from [main PR #25292](https://github.com/vllm-project/vllm-ascend/pull/25292) to `releases/v0.34.0`.  When the MemCache or Mooncake backend is selected, startup now requires `kv_connecto…

### #25370 — [[Cherry-pick][releases/v0.34.0][BugFix][Worker] Freeze the Python GC heap after NPU warmup (from #25358)](https://github.com/vllm-project/vllm-ascend/pull/25370)
- **作者**: Eric-dot  **时间**: 2026-12-09 19:38 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Backport #25358 to `releases/v0.34.0`. Call vLLM's `freeze_gc_heap()` at the end of NPU worker warmup, after resetting the random seed. Automatic cyclic GC stays enabled and can skip objects already tracked at the end of startup. The pinned vLLM `v0.34.0` pro…

### #25369 — [[Doc][AIDD] Automaticallye modify AIDD issues（12.9）](https://github.com/vllm-project/vllm-ascend/pull/25369)
- **作者**: ella1107  **时间**: 2026-12-09 19:30 CST
- **标签**: documentation
- **摘要**: ## AIDD Documentation Fixes  This PR includes changes to **8** files:  - `docs/source/user_guide/configuration/unified_output_directory.md` - `docs/source/user_guide/configuration/additional_config.md` - `docs/source/user_guide/support_matrix/structured_decisions_models.md` - `docs/source/user_guide…

### #25368 — [[Cherry-pick][releases/v0.34.0][Performance][BugFix][HiSparse] Accelerate A3 residency resolution with cooperative waves (from #25101)](https://github.com/vllm-project/vllm-ascend/pull/25368)
- **作者**: weiguihua2  **时间**: 2026-12-09 19:30 CST
- **标签**: module:tests, ready-precise
- **摘要**: ### What this PR does / why we need it?  Backport of #25101 to `releases/v0.34.0` (with PR review comments addressed and the private-Host PD mirror overlap change split out into a separate PR).  Following #24657 (which fitted MTP5/MTP7 into Ascend A3's 176 KiB UB budget on a single AIV per request g…

### #25367 — [fix: support compact sampling IDs and normalize top-k/top-p inputs](https://github.com/vllm-project/vllm-ascend/pull/25367)
- **作者**: AngWang7001  **时间**: 2026-12-09 19:27 CST
- **标签**: module:ops
- **摘要**: Related to #24822 Related to #20218  ### What this PR does / why we need it?  This PR is intentionally limited to two production files:  1. `vllm_ascend/ops/triton/sample/sampling_mask.py`    - Generate ascending compact token IDs using int32 cumulative offsets.    - Bound compact width by `max_num_…

### #25366 — [[BugFix][Test] Fix priority preemption CPU tests on verified vLLM main](https://github.com/vllm-project/vllm-ascend/pull/25366)
- **作者**: zhao-stack  **时间**: 2026-12-09 19:17 CST
- **标签**: module:tests, ready-precise
- **摘要**: ### What this PR does / why we need it?  The priority preemption regression tests added in #22718 fail during collection on verified vLLM main (`025fef082`) because upstream no longer exports `FullAttentionSpec` and `KVCacheGroupSpec`. See the [failed CPU job](https://github.com/vllm-project/vllm-as…

### #25365 — [[Misc]feat: adapt to vLLM main (5799338f)](https://github.com/vllm-project/vllm-ascend/pull/25365)
- **作者**: submitter-dev  **时间**: 2026-12-09 19:07 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Adapt vllm-ascend to vLLM main commits up to December 08.  ### Changes  | Files | Upstream vLLM change | vllm-ascend adaptation | |-------|---------------------|------------------------| | `tests/ut/model_executor/warmup/helpers.py`<br>`tests/ut/models/test_g…

### #25363 — [[BugFix][Ops] Accumulate variance in FP32 in triton_rms_kernel to prevent FP16 overflow](https://github.com/vllm-project/vllm-ascend/pull/25363)
- **作者**: qhy991  **时间**: 2026-12-09 18:31 CST
- **标签**: module:tests, module:ops
- **摘要**: ### What this PR does / why we need it  In `vllm_ascend/ops/triton/rms_norm.py`, `triton_rms_kernel` (invoked by `triton_q_rms`, which supports `float16`, `bfloat16`, and `float32` inputs up to `dim <= 2048`) previously computed `x * x`, `tl.sum(x * x, axis=-1) / DIM`, and `x * tl.rsqrt(...)` direct…
