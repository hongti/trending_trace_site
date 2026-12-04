# verl-project/verl — 动态追踪

> 生成时间: 2026-12-04 09:22 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl** 近期动态的中文摘要：

### 🐞 Issue 动态
*   **#9010 蒸馏过程中 Teacher 节点闲置问题**：用户反馈在 v1 sync OPD（同策略蒸馏）训练中，使用独立 H200 GPU 作为 Teacher 时，该 Teacher 节点约 90% 的时间处于闲置状态。同时用户疑问为何此前的 colocate（共存）模式被移除。

### 🔧 Pull Request 动态
**新特性与重构：**
*   **#9006 多教师蒸馏支持加权混合**：为多教师蒸馏算法引入了加权教师混合机制。
*   **#9009 融合内核增强**：在融合 `linear_cross_entropy` 内核中端到端支持了 `lm_head` bias、logit scaling 和 `final_logit_softcapping`。
*   **#9004 异步 RL 增量同步**：在支持 vLLM 的异步强化学习（RL）中新增了 delta sync（增量同步）功能。
*   **#9014 Liger 内核支持蒸馏**：使现有的 Liger 融合 output-head 后端支持查询给定的 per-token ID，用于蒸馏和分数中心化，无需用户选择 cuTile。
*   **#9015 变长分组支持**：重构 `rearrange_micro_batches`，支持在单个 micro-batch 中保留变长大小的分组（不再强制要求所有组大小一致）。

**Bug 修复：**
*   **#9013 修复 SFT 空批次除零错误**：当 SFT batch 中全局监督 token 数为 0 时，旧逻辑会因除以零返回 NaN 并触发带权重衰减的更新步；现改为直接拒绝此类 batch。
*   **#9012 修复 Prompt 取消时的清理遗漏**：修复 AgentLoopWorker 未捕获 `CancelledError` 导致 session 无法正常结算和发布终端状态的问题。
*   **#9011 修复权重同步失败后的显存设置复原**：修复 naive 权重同步失败时，未能重新启用 expandable segments 的问题。
*   **#9008 保留 FP32 buffers**：修复将模型转换为 `model_dtype` 时意外丢失 FP32 buffers 的问题。
*   **#9007 保持 Mask 同步**：修复 V1 trainer 中解耦拒绝采样（RS）过滤后的 `response_mask` 与 `loss_mask` 不同步的问题。

### 🚀 Release 动态
**v0.10.0 版本发布**
*   **版本亮点**：引入了低精度训练、量化感知训练（QAT）以及 trainer 端 rollout 量化的统一支持（相关 PR：#8287, #8306, #8308），重构并完善了相关量化训练流程。

---

## 🐛 Issues

### #9010 — [[distillation] Standalone teacher is idle about 90% of the step in v1 sync OPD; why was colocate mode removed (#6039)?](https://github.com/verl-project/verl/issues/9010)
- **作者**: nataliekung  **时间**: 2026-12-04 01:43 CST
- **摘要**: ### Observation  On-policy distillation on the v1 sync trainer (verl 1876b06, vLLM 0.24.0, FSDP), one H200 for the student and one H200 for a standalone teacher. Qwen3.5-0.8B student, Qwen3.5-family teacher, rollout.n=2, train_batch_size=64, mean prompt about 1,990 tokens, mean response about 45 tok…

## 🔀 Pull Requests

### #9015 — [[training_utils] refactor: support variable-size groups in rearrange_micro_batches](https://github.com/verl-project/verl/pull/9015)
- **作者**: DeeproChoudhury  **时间**: 2026-12-04 06:13 CST
- **摘要**: ### What does this PR do?  `rearrange_micro_batches` can keep a group of samples in one micro-batch, but only if every group has the same size (`force_group_size`). This PR adds `group_sizes`, so groups can have any size.  Why merge it:  - **Simpler code.** The `force_group_size > 1` and `== 1` case…

### #9014 — [[training_utils, fsdp, veomni] feat: support Liger per-token selected log probabilities](https://github.com/verl-project/verl/pull/9014)
- **作者**: yueyiming2009  **时间**: 2026-12-04 05:10 CST
- **摘要**: ### What does this PR do?  Enable the existing `liger` fused output-head backend to query supplied per-token IDs for distillation and score centering, without requiring users to select cuTile. verl translates its existing multi-label inputs into Liger's public `selected_token_ids[M,K]` API; Liger ow…

### #9013 — [[worker] fix: reject SFT batches without supervised tokens](https://github.com/verl-project/verl/pull/9013)
- **作者**: hai-meh-cs  **时间**: 2026-12-04 02:14 CST
- **摘要**: ### What does this PR do?  Reject an SFT batch when its global supervised-token count is zero. Previously, `sft_loss` divided by zero and returned NaN; an optimizer step could still apply weight decay. The new error points to loss masks and response truncation.  The guard uses the global count suppl…

### #9012 — [[trainer] fix: settle sessions and publish terminal status when a prompt is cancelled](https://github.com/verl-project/verl/pull/9012)
- **作者**: vicfei  **时间**: 2026-12-04 01:48 CST
- **摘要**: Fixes #8902  ### Summary  `AgentLoopWorkerTQ._run_prompt` and `_run_session` only caught `Exception`, so a `CancelledError` (a `BaseException` since Python 3.8) skipped the cleanup: the session tasks were never awaited and the TransferQueue keys stayed tagged `running` forever, stalling the dataload…

### #9011 — [[worker] fix: restore expandable segments when the naive weight sync fails](https://github.com/verl-project/verl/pull/9011)
- **作者**: vicfei  **时间**: 2026-12-04 01:48 CST
- **摘要**: Fixes #8913  ### Summary  The naive branch of `ActorRolloutRefWorker.update_weights` disables expandable segments up front and re-enables them only at the end of the happy path. Any failure in between — the rollout rejecting the sync, a resume error, the distributed barrier — leaves expandable segme…

### #9009 — [[fsdp, megatron, veomni, training_utils] feat: support lm_head bias, logit scaling, and softcap in fused linear_cross_entropy](https://github.com/verl-project/verl/pull/9009)
- **作者**: wuxibin89  **时间**: 2026-12-03 23:10 CST
- **摘要**: ### What does this PR do?  Add end-to-end support for `lm_head` bias, post-projection multiplicative logit scaling, and `final_logit_softcapping` in `verl`'s fused `linear_cross_entropy` kernels (TileLang and Triton on both CUDA GPUs and Ascend NPUs) and integrate them uniformly across FSDP, VeOmni,…

### #9008 — [[fsdp] fix: preserve FP32 buffers when casting the model to model_dtype](https://github.com/verl-project/verl/pull/9008)
- **作者**: li-lizhe  **时间**: 2026-12-03 21:05 CST
- **摘要**: > Reopened as a new PR: the original #8189 was auto-closed by GitHub when its head branch was force-pushed with a new base, and a closed PR whose branch moved cannot be reopened. Content is unchanged apart from the module path, which moved to `verl.utils.tensor.torch_dtypes` upstream.  ## What does …

### #9007 — [[trainer] fix: keep loss_mask in sync with rejection-sampled response_mask](https://github.com/verl-project/verl/pull/9007)
- **作者**: WentaoXu03  **时间**: 2026-12-03 20:52 CST
- **摘要**: ### What does this PR do?  Part of #9005.  In the V1 trainer, decoupled rejection sampling (RS) runs in `PPOTrainer._compute_advantage`. It writes the RS-filtered `response_mask` back to TransferQueue but leaves `loss_mask` untouched. The engines derive the token-mean denominator (`batch_num_tokens`…

### #9006 — [[algo, cfg] feat: weighted teacher mixes for multi-teacher distillation](https://github.com/verl-project/verl/pull/9006)
- **作者**: LNdrK  **时间**: 2026-12-03 19:04 CST
- **摘要**: -

### #9004 — [[hardware] feat: add delta sync in async RL support vllm](https://github.com/verl-project/verl/pull/9004)
- **作者**: wucong25  **时间**: 2026-12-03 17:52 CST
- **摘要**: ### What does this PR do?  > Add **concise** overview of what this PR aims to achieve or accomplish. Reference related GitHub issues and PRs that help with the review.  ### Checklist Before Starting  - [ ] Search for similar PRs. Paste at least one query link here: ... - [ ] Format the PR title as `…

## 🚀 Releases

### [v0.10.0](https://github.com/verl-project/verl/releases/tag/v0.10.0)
- **作者**: wuxibin89  **时间**: 2026-12-03 13:41 CST
- **摘要**: ## Highlights  ### Low-Precision Training, QAT & Quantized Rollout - **Unified QAT & trainer-side rollout quantization** (#8287, #8306, #8308): Refactored low-precision RL around a single trainer-side compressed-tensors export boundary (`FP8_BLOCK`, `MXFP8`, `MXFP4`, `NVFP4`) and a structured `rollo…
