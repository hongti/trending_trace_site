# verl-project/verl — 动态追踪

> 生成时间: 2026-12-11 23:37 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl** 近期动态的中文摘要。

### 📦 Release
近期暂无版本发布记录。

### 🛠️ Pull Request (PR)
近期 PR 主要集中在**核心算法与训练逻辑修复**、**硬件适配优化**以及**昇腾 架构的 CI/测试覆盖**三个方面：

**1. 核心算法与训练修复**
*   **同步训练 DAPO 修复** (#9192)：修复了 V1 同步训练中，当 prompt 组内的部分 rollout 会话失败时，Worker 会无限等待的问题。增加了对零方差和单例部分失败组的过滤。
*   **序列级损失计算修复** (#9184)：修复了在 `seq-mean-token-*` 损失聚合模式下，全零行被排除在分子之外但未在分母中正确减少有效序列计数的问题。

**2. 硬件适配与启动器修复**
*   **NPU/GPU 物理拓扑解析** (#9185)：修复了 P2P NIC 亲和性中的 Bug。针对隔离的 worker（如 Ray actors 或容器），现在通过 CANN ACL 和 NVML 正确解析物理 NPU/GPU ID。
*   **Qwen3.5 NPU 启动配置修复** (#9182, #9183)：修复了 Qwen3.5 27B/35B FSDP 启动器的多个配置问题，包括 NPU 分支下错误覆盖 `NDEVICES_PER_NODE` 和 `FSDP_SIZE` 的问题，以及未能正确将 `CKPTS_DIR` 传递给训练器的问题。

**3. 昇腾 架构 CI/测试与模型集成**
*   **Kimi K31 集成** (#9188)：新增了针对 Kimi K31 大模型的 28 节点集成测试。
*   **扩展昇腾硬件测试覆盖** (#9186, #9189, #9190)：在八卡昇腾设备上增加了大量测试，包括 Qwen3.5-2B 多模态 GRPO 测试、Megatron + SGLang 夜间测试、TP=4 rollout 测试等。
*   **CI Baseline 修复** (#9187)：修复了昇腾夜间作业的 A3 baselines 读取配置，使 PPO/GSPO Qwen3-8B 等检查点指向正确的 A3 recipe。

### ❓ Issue
近期暂无公开的 Issue 动态记录。

---

## 🔀 Pull Requests

### #9192 — [[trainer] fix: filter zero-variance and singleton partial failure groups in sync DAPO](https://github.com/verl-project/verl/pull/9192)
- **作者**: HOWILLMAKEIT  **时间**: 2026-12-11 22:29 CST
- **摘要**: ### What does this PR do?  In V1 sync training (`trainer.v1.trainer_mode=sync`), when some rollout sessions in a prompt group fail while others succeed, `AgentLoopWorkerTQ._run_prompt` waits for all sibling sessions to settle and marks the prompt as `PROMPT_FAILURE` ([agent_loop_tq.py](https://githu…

### #9190 — [[ci, sglang] test: cover multimodal and TP4 agent loops on Ascend](https://github.com/verl-project/verl/pull/9190)
- **作者**: fangweii1  **时间**: 2026-12-11 18:56 CST
- **摘要**: ### What does this PR do?  Run the two Qwen3.5-2B multimodal agent loop tests and the standalone TP=4 rollout in the eight-NPU SGLang workflow. Changes to the agent loop tests now trigger the workflow. The job requests the `linux-aarch64-a3-8` PR runner. The two pytest steps use the existing Ascend …

### #9189 — [[ci, megatron, sglang] test: add Qwen3.5-2B and restore Ascend SGLang nightly tests](https://github.com/verl-project/verl/pull/9189)
- **作者**: fangweii1  **时间**: 2026-12-11 15:31 CST
- **摘要**: ### What does this PR do?  Run one Qwen3.5-2B GRPO optimizer step on GSM8K in the existing eight-NPU Megatron + SGLang nightly job. The job runs the 2B case before Qwen3-0.6B at its existing 18:00 UTC schedule. A 2B training failure is reported and the 0.6B case can still run.  The standalone script…

### #9188 — [kimi k31 28node integration](https://github.com/verl-project/verl/pull/9188)
- **作者**: yang131  **时间**: 2026-12-11 15:29 CST
- **摘要**: ### What does this PR do?  > Add **concise** overview of what this PR aims to achieve or accomplish. Reference related GitHub issues and PRs that help with the review.  ### Checklist Before Starting  - [ ] Search for similar PRs. Paste at least one query link here: ... - [ ] Format the PR title as `…

### #9187 — [[ci] fix: read A3 baselines for Ascend nightly jobs](https://github.com/verl-project/verl/pull/9187)
- **作者**: jackon-creator  **时间**: 2026-12-11 14:36 CST
- **摘要**: ### What does this PR do?  Point the PPO Qwen3-8B, GSPO Qwen3-8B, and GRPO Qwen3-VL-8B nightly checks at their A3 recipe baselines. All three jobs use the A3 16-device runner. Update the commented DAPO Moonlight URL as well so it matches its A3 8-device runner if the job is re-enabled.  **Merge afte…

### #9186 — [[ci, sglang] test: cover multimodal GRPO on Ascend](https://github.com/verl-project/verl/pull/9186)
- **作者**: fangweii1  **时间**: 2026-12-11 14:33 CST
- **摘要**: ### What does this PR do?  Run the existing Qwen3.5-2B Geometry3K GRPO case with FSDP and SGLang on the eight-device Ascend PR runner (`linux-aarch64-a3-8`). The workflow uses the same data preprocessor and training script as the L20 GPU job. It uses four rollouts per prompt, TP=2 and one optimizer …

### #9185 — [[hardware] fix: resolve physical NPU/GPU IDs via CANN ACL and NVML for P2P NIC affinity](https://github.com/verl-project/verl/pull/9185)
- **作者**: jianjunzhong  **时间**: 2026-12-11 12:20 CST
- **摘要**: ### What does this PR do?  Fixes a NIC-affinity bug introduced in #8940 (`verl/plugin/platform/p2p`) where isolated workers (such as Ray `@ray.remote(num_gpus=1)` actors or containers with `ASCEND_RT_VISIBLE_DEVICES` / `ASCEND_VISIBLE_DEVICES` / UUID `CUDA_VISIBLE_DEVICES`) report logical device ord…

### #9184 — [[algo, worker] fix: reduce valid sequence count across DP ranks for seq-mean loss](https://github.com/verl-project/verl/pull/9184)
- **作者**: HOWILLMAKEIT  **时间**: 2026-12-11 11:38 CST
- **摘要**: ### What does this PR do?  In `seq-mean-token-*` loss aggregation modes (`seq-mean-token-mean`, `seq-mean-token-sum`, `seq-mean-token-sum-norm`), `agg_loss` excludes all-zero rows from the numerator via `seq_mask = (torch.sum(loss_mask, dim=-1) > 0).float()` ([core_algos.py](https://github.com/verl-…

### #9183 — [[ckpt, fsdp] fix: honor CKPTS_DIR in Qwen3.5 launchers](https://github.com/verl-project/verl/pull/9183)
- **作者**: archted  **时间**: 2026-12-11 09:07 CST
- **摘要**: ### What does this PR do?  The Qwen3.5 27B and 35B FSDP standard and turbo launchers accept `CKPTS_DIR` but never pass it to the trainer. Their hardcoded `resume_from_path=checkpoints/` is ignored in the default `auto` mode.  When `CKPTS_DIR` is non-empty, pass it as `trainer.default_local_dir` for …

### #9182 — [[fsdp, hardware] fix: honor Qwen3.5 NPU launch overrides](https://github.com/verl-project/verl/pull/9182)
- **作者**: archted  **时间**: 2026-12-11 09:07 CST
- **摘要**: ### What does this PR do?  The Qwen3.5 27B and 35B FSDP launchers expose `NDEVICES_PER_NODE` and `FSDP_SIZE`. In the NPU branch, all four standard and turbo launchers overwrite both values with 16.  Honor each explicit override independently. When the variables are unset or empty, the NPU defaults a…
