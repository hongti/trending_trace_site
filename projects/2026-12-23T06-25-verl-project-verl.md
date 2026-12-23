# verl-project/verl — 动态追踪

> 生成时间: 2026-12-23 14:25 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl** 近期动态的中文摘要：

### 🛠️ Pull Requests (PR)
本次更新主要围绕**硬件适配（特别是 Ascend）**、**训练稳定性与精度修复**以及**推理性能优化**展开：

*   **新特性与增强**
    *   **SGLang 推理优化：** 为独立的 SGLang 1.0 全权重副本新增了权重更新期间保留在途请求和 KV Cache 的功能，减少更新带来的请求中断。（#9447）
    *   **Ascend 硬件支持：** 支持 VeOmni 在 Ascend 上按家族配置 QAT 操作；CI 新增每日自动发布 Ascend 镜像（vLLM 和 SGLang，支持 A2/A3/A5）并保留 60 天。（#9450, #9448）

*   **重要修复**
    *   **精度修复：** 修复了 `logprobs_from_logits_v2` 在处理 bf16 且 temperature=1 时的后备路径，现在强制使用 float32 计算 log-softmax，避免了潜在的精度丢失。（#9445）
    *   **稳定性修复：** 修复了 `WorkerGroup` 在等待已死亡的 worker 时会一直阻塞的问题，现在会快速失败以防系统挂起。（#9449）
    *   **检查点修复：** 统一了 `DeltaShardedCheckpointEngine` 中差分权重同步和 flush 操作的数据类型。（#9444）
    *   **测试与 Docker 修复：** 修复了 main 分支上 CPU mini-batch 追踪测试失败的问题；修复了 Ascend vLLM 构建的基础镜像问题（切换至可用的 CANN 9.3.0）。（#9451, #9446）

*   **文档与生态**
    *   将开源平台 **Oumi** 和多教师同策略蒸馏基准 **MOPD-Bench** 添加到“基于 verl 构建的精选项目”文档中。（#9443, #9452）

### 📝 Issue
*   *本次提供的数据中未包含 Issue 动态。*

### 🚀 Release
*   *本次提供的数据中未包含新版本发布信息。*

---

## 🔀 Pull Requests

### #9452 — [[Doc] Add MOPD-Bench to Awesome Projects Built with verl](https://github.com/verl-project/verl/pull/9452)
- **作者**: zhongzero  **时间**: 2026-12-23 13:53 CST
- **摘要**: ### What does this PR do?  Registers **[MOPD-Bench](https://github.com/aim-uofa/MOPD-Bench)** (*Benchmarking Multi-Teacher On-Policy Distillation for Practical Capability Consolidation*, [arXiv:2612.36522](https://arxiv.org/abs/2612.36522)) under `## Awesome Projects Built with verl` in `README.md`.…

### #9451 — [[worker] test: fix the mini-batch trace tests on main](https://github.com/verl-project/verl/pull/9451)
- **作者**: XiaoyuanWang111  **时间**: 2026-12-23 13:53 CST
- **摘要**: ### What does this PR do?  Since #8201, `cpu_unit_tests` fails on `main` in `test_engine_workers_mini_batch_trace_on_cpu.py` ([run](https://github.com/verl-project/verl/actions/runs/51237241230)), and with `-x` the tests after it no longer run. This PR adjusts two lines of that test file:  - The tes…

### #9450 — [[veomni, cfg] feat: support per-family QAT ops config for VeOmni on Ascend](https://github.com/verl-project/verl/pull/9450)
- **作者**: wuxibin89  **时间**: 2026-12-23 13:17 CST
- **摘要**: ### What does this PR do?  > **Stacked PR:** This PR is stacked on top of [#9323](https://github.com/verl-project/verl/pull/9323) (`wuxibin/dsv41_veomni`) and should be rebased/merged after #9323 lands. The new commits on top of #9323 are `3850e938` and `6ab073b3`. Companion VeOmni Ascend QAT PR: [B…

### #9449 — [[single_controller] fix: fail fast when waiting on a dead worker in WorkerGroup](https://github.com/verl-project/verl/pull/9449)
- **作者**: PatrickYang2007  **时间**: 2026-12-23 11:58 CST
- **摘要**: ### What does this PR do?  Addresses `VA5` in #9052 (reported by @BugNotFoundX).  Previously, `WorkerGroup._block_until_all_workers_alive()` only checked `_is_worker_alive(worker)` (`state == "ALIVE"`), treating a Ray actor in terminal `"DEAD"` state identically to `"PENDING_CREATION"` and polling i…

### #9448 — [[ci, hardware] feat: publish daily Ascend images with 60-day retention](https://github.com/verl-project/verl/pull/9448)
- **作者**: lxb007981  **时间**: 2026-12-23 11:10 CST
- **摘要**: ### What does this PR do?  - Publish dated nightly tags alongside existing latest and release tags for vLLM and SGLang on A2, A3, and A5. - Centralize multi-architecture image publishing in a shared script.  ### Checklist Before Starting  - [x] Search for similar PRs. Paste at least one query link h…

### #9447 — [[sglang, rollout, ckpt] feat: preserve in-flight requests and KV across weight updates](https://github.com/verl-project/verl/pull/9447)
- **作者**: donghyq  **时间**: 2026-12-23 10:50 CST
- **摘要**: ### What does this PR do?  Adds opt-in `rollout.preserve_kv_cache` support for standalone SGLang 1.0 full-weight replicas, allowing in-flight requests and their KV cache to remain resident across weight updates without aborting or re-prefilling history.  Implements the SGLang side of the token-level…

### #9446 — [[docker, hardware] fix: use available CANN 9.3.0 base images for Ascend vLLM builds](https://github.com/verl-project/verl/pull/9446)
- **作者**: renjunying2  **时间**: 2026-12-23 10:31 CST
- **摘要**: ### What does this PR do?  use available CANN 9.3.0 base images for Ascend vLLM builds  ### Checklist Before Starting  - [ ] Search for similar PRs. Paste at least one query link here: ... - [ ] Format the PR title as `[{modules}] {type}: {description}` (This will be checked by the CI)   - `{modules…

### #9445 — [[training_utils] fix: compute bf16 fallback log-probs in float32](https://github.com/verl-project/verl/pull/9445)
- **作者**: SakshamKapoor2911  **时间**: 2026-12-23 05:57 CST
- **摘要**: ### What does this PR do?  Fixes #9278. When `logprobs_from_logits_v2` takes the `temperature=1` fallback path on `torch.bfloat16` logits, it now passes `dtype=torch.float32` to `F.log_softmax` so the output matches the `fp32` reference and `batch_invariant=True` path instead of silently truncating …

### #9444 — [[ckpt] fix: keep delta weight sync gathers and flushes uniform in dtype](https://github.com/verl-project/verl/pull/9444)
- **作者**: LingYi-Liang  **时间**: 2026-12-23 02:37 CST
- **摘要**: ### What does this PR do?  Keep sparse/full-seed delta weight sync flushes and gather batches uniform in value dtype in `DeltaShardedCheckpointEngine` (also shared by `vllm_sparse_nccl` via `_GatherQueue`).  Currently: - `_FlushBucket.add` mixes pieces with different `dtype_str` in one flush. In `_s…

### #9443 — [docs: add Oumi to Awesome Projects Built with verl](https://github.com/verl-project/verl/pull/9443)
- **作者**: damon-wild-oumi  **时间**: 2026-12-22 22:53 CST
- **摘要**: Hi maintainers, adding [Oumi](https://github.com/oumi-ai/oumi) to "Awesome Projects Built with verl." Oumi is an Apache-2.0 platform that integrates `verl` via `verl_grpo_trainer` and `verl_agentic` for RLVR and reinforcement fine-tuning of production agents, with runnable examples including `grpo_v…
