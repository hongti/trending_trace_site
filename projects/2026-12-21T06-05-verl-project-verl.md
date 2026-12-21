# verl-project/verl — 动态追踪

> 生成时间: 2026-12-21 14:05 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl** 近期动态的中文摘要：

### 📋 Issue 活动
- **#9384 [RFC] Sandbox recover on restart**
  提交了一份关于“重启时沙箱恢复”的 RFC（请求评论），作为容错（FT）主 RFC #8380 的子项。主要探讨了系统在重启后如何恢复沙箱环境的状态，以增强系统的鲁棒性。

### 🚀 Pull Request 活动
本次 PR 活动主要围绕**性能优化、新硬件/模型集成、CI 流程改进及 Bug 修复**展开。

**✨ 重要新特性与优化**
- **权重同步与检查点优化**：
  - #9383：对 `ShardedP2PCheckpointEngine` 进行性能深度优化，包括 `rank_local_bake`、事件循环重叠（event-loop overlap）和 UCX PIX 绑定。
  - #9382：将 Colocate `ShardedP2P` 权重同步直接集成至 vLLM WorkerProc 中，提升同步效率。
- **多模态 MoE 模型支持**：
  - #9387：新增 Step5 多模态 MoE (`Step5-VL`) 训练集成，支持 `fsdp_turbo` actor 后端与 vLLM-Ascend rollout 协同工作。
- **奖励模型容错机制**：
  - #9389：新增可选的 V1 采样策略，当外部奖励计算失败时，支持自动过滤并丢弃对应的 prompt 组。

**🛠️ 重要修复**
- #9392：修复了 `train_mini_batch` 中因每个数据并行 rank 仅报告单个标量而引发的 `TypeError`。
- #9391：修复了 Ascend 硬件 CI 运行中的两个失败问题：vLLM workers 未被正确清理，以及 Ascend 权重传输超时。
- #9390：通过使用原生 Qwen3.5 工具格式，修复了多模态工具 Agent 测试在 SGLang 中不稳定的问题。
- #9386：修复了独立 rollout 启动时的端口竞争问题，该问题曾阻碍 `CheckpointEngineWorker` 加入 Gloo 组。

**⚙️ CI 流程改进**
- #9385, #9388：为 Ascend 平台的 SGLang 和 Megatron 夜间 CI 任务添加了路径范围的 PR 触发器，方便开发者一步触发相关测试。

### 📦 Release 活动
- 本次提供的动态数据中**无 Release 发布**。

---

## 🐛 Issues

### #9384 — [[RFC] Sandbox recover on restart (sub-RFC of #8380, item 3.3)](https://github.com/verl-project/verl/issues/9384)
- **作者**: Shr3yash  **时间**: 2026-12-21 04:32 CST
- **摘要**: # RFC: [FT] Sandbox recover on restart (sub-RFC of #8380, item 3.3)  > Community anchors: FT master RFC #8380 (this document covers its sandbox-side item 3.3) · 26Q4 roadmap #8186 · rollout-side sub-RFC #8691 · rollout FT implementation #8856 · tool retry PR #8761  ## 1. Background and Goals  ### 1.…

## 🔀 Pull Requests

### #9392 — [[worker] fix: preserve gathered scalar metrics in train_mini_batch](https://github.com/verl-project/verl/pull/9392)
- **作者**: AdaAibaby  **时间**: 2026-12-21 11:49 CST
- **摘要**: ### What does this PR do?  Fix a `TypeError: 'float' object is not iterable` in `TrainingWorker.train_mini_batch` when an engine reports one scalar per data-parallel rank. `_postprocess_output` accepts both singletons and per-micro-batch lists. `allgather_dict_into_dict` wraps each in a rank list, b…

### #9391 — [[ci, hardware] fix: clean up vLLM workers and handle Ascend weight transfer timeouts](https://github.com/verl-project/verl/pull/9391)
- **作者**: renjunying2  **时间**: 2026-12-21 11:44 CST
- **摘要**: ### What does this PR do?  Address two failures in scheduled Ascend coverage runs.  - In the [LLM E2E job](https://github.com/verl-project/verl/actions/runs/50502855253/job/155829830052), vLLM started the MindSpeed workload with only 2.5–2.9 GiB free per device and needed about 36.8 GiB. Ray reporte…

### #9390 — [[ci, rollout] fix: make multimodal tool agent test deterministic with native Qwen3.5 tool format](https://github.com/verl-project/verl/pull/9390)
- **作者**: wuxibin89  **时间**: 2026-12-21 11:32 CST
- **摘要**: ### What does this PR do?  Fixes the flaky `tests/experimental/agent_loop/test_multi_modal.py::test_multimodal_tool_agent` CI failures observed across both SGLang ([run 50319601174 / job 155218960749](https://github.com/verl-project/verl/actions/runs/50319601174/job/155218960749)) and vLLM ([run 503…

### #9389 — [[trainer, reward] feat: filter prompt groups after external reward failures](https://github.com/verl-project/verl/pull/9389)
- **作者**: AdaAibaby  **时间**: 2026-12-21 11:27 CST
- **摘要**: ### What does this PR do?  Refs #4417 ([reproduction and scope](https://github.com/verl-project/verl/issues/4417#issuecomment-7900486707)). Add an opt-in V1 sampling policy that discards a prompt group when `rate_limited` had to return a fallback score for any response. A valid score of zero still c…

### #9388 — [[ci, sglang, megatron] feat: add 1-step PR trigger for Qwen3-30B Megatron SGLang Ascend nightly CI](https://github.com/verl-project/verl/pull/9388)
- **作者**: fangweii1  **时间**: 2026-12-21 10:43 CST
- **摘要**: ### What does this PR do?  Add a path-scoped `pull_request` trigger to `nightlyCI_grpo-qwen3-30b-megatron-sglang_ascend` in `.github/workflows/nightly_ascend.yml` so changes to this workflow or `tests/special_npu/nightly_ci_ascend/run_grpo_qwen3_30b_megatron_sglang_npu.sh` can be smoke-tested in 1 t…

### #9387 — [[fsdp, model, worker, doc] feat: add Step5 multimodal MoE FSDPTurbo integration](https://github.com/verl-project/verl/pull/9387)
- **作者**: SelfDLer  **时间**: 2026-12-21 10:33 CST
- **摘要**: ### What does this PR do?  Adds Step5 multimodal MoE (`Step5-VL`) training integration for the `fsdp_turbo` actor backend with colocated vLLM-Ascend rollout:  1. **Step5 `HFModelConfig` subclass** (`verl/workers/engine/fsdp/models/step5.py`): registers FSDPTurbo's `Step5VLConfig` / `Step5Processor` …

### #9386 — [[rollout, ray] fix: reuse the rank-zero TCPStore without blocking standalone rollout startup](https://github.com/verl-project/verl/pull/9386)
- **作者**: Rain6ow  **时间**: 2026-12-21 10:31 CST
- **摘要**: ### What does this PR do?  Fixes a port race in standalone rollout startup that can prevent `CheckpointEngineWorker` from joining its Gloo group. The [reward-model CI job](https://github.com/verl-project/verl/actions/runs/50084281289/job/154412986213) failed with `EADDRINUSE` during initialization. …

### #9385 — [[ci, sglang] feat: add 1-step PR trigger for Ascend SGLang nightly CI jobs](https://github.com/verl-project/verl/pull/9385)
- **作者**: fangweii1  **时间**: 2026-12-21 10:26 CST
- **摘要**: ### What does this PR do?  Add a path-scoped `pull_request` trigger to the 3 Ascend SGLang nightly CI jobs in `.github/workflows/nightly_ascend.yml` so changes to this workflow or their test scripts can be smoke-tested in 1 training step on PRs, while scheduled nightly runs remain completely unchang…

### #9383 — [[ckpt, rollout, hardware, perf] feat: optimize sharded_p2p rank_local_bake, event-loop overlap, and UCX PIX binding](https://github.com/verl-project/verl/pull/9383)
- **作者**: jianjunzhong  **时间**: 2026-12-20 22:16 CST
- **摘要**: ### What does this PR do?  Follow-up performance optimizations for `ShardedP2PCheckpointEngine` (building on [#9140](https://github.com/verl-project/verl/pull/9140) and [#8939](https://github.com/verl-project/verl/pull/8939)), eliminating cold-start `rank_local_bake` bottlenecks on large MoE checkpo…

### #9382 — [[ckpt, rollout] feat: direct Colocate ShardedP2P weight sync into vLLM WorkerProc](https://github.com/verl-project/verl/pull/9382)
- **作者**: jianjunzhong  **时间**: 2026-12-20 16:23 CST
- **摘要**: ### What does this PR do?  Part 2 of 2 for direct Colocate `ShardedP2P` weight sync — **stacked on [#9381](https://github.com/verl-project/verl/pull/9381)** (building on [#9140](https://github.com/verl-project/verl/pull/9140); will rebase onto `main` once #9381 merges).  Enables **direct one-sided P…
