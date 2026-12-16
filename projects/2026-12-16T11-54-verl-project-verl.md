# verl-project/verl — 动态追踪

> 生成时间: 2026-12-16 19:54 CST

## AI 总结

以下是根据提供的近期动态生成的 **verl-project/verl** 仓库摘要：

### 🛠️ Pull Requests (PR)
本次更新主要涵盖新模型/硬件集成、关键 Bug 修复以及配置优化：

**1. 重要新特性与集成**
*   **Ascend 平台集成 Kimi K3.1 (#9291)**：引入了 Kimi K3.1 模型在昇腾平台的支持，修复了 recurrent KDA 布局问题，并确保 rollout 与 Actor 间的概率一致性。
*   **奖励函数支持保留特殊 Token (#9297)**：新增 `reward.skip_special_tokens` 配置项（默认为 `True`），允许自定义奖励函数在解码时保留新添加的词汇 Token。

**2. 重要 Bug 修复**
*   **SGLang LoRA 权重同步修复 (#9300)**：修复了在 `ServerAdapter` 中更新和包装 LoRA 权重时的三个 Bug，包括在所有 rank 上清理 LoRA 权重以及在 IPC 前同步设备。
*   **TRT-LLM CPU Mesh 初始化修复 (#9296)**：解决了 standalone 模式下，TRT-LLM 的 CPU device mesh 仅在主节点构建，导致 follower 节点出错的问题。
*   **SFT Loss 边界泄漏修复 (#9294)**：修复了在无填充（`NO_PADDING`）模式下，`torch.roll` 导致 loss mask 在样本边界处发生循环泄漏的问题，改为在样本边界处将 loss mask 尾部置零。
*   **拒绝采样阈值计算修复 (#9292)**：修正了 K1 拒绝采样选项中 `rollout_rs_threshold`（比例边界）在应用到 `-log_ratio` 时计算错误的问题。
*   **权重同步后显存设置恢复修复 (#9290)**：修复了权重同步后 `expandable_segments` 被硬编码恢复为 `True` 的问题，改为正确恢复同步前的原始设置。

**3. 文档与配置维护**
*   **多轮对话行为澄清 (#9298)**：在文档中明确说明，对于推理模型，当前的 agent 循环记录的是仅追加、token-in-token-out 的轨迹。
*   **GSM8K 指标说明 (#9295)**：澄清了默认 GSM8K 流水线是对格式敏感的（要求答案在 `####` 之后）。
*   **废弃无用配置 (#9293)**：标记并废弃了未在代码中实际使用的 `actor_rollout_ref.rollout.multi_turn.use_inference_chat_template` 配置项。

---

### 📝 Issue
*当前提供的动态数据中未包含近期的 Issue 活动。*

---

### 🚀 Release
*当前提供的动态数据中未包含近期的 Release 信息。*

---

## 🔀 Pull Requests

### #9300 — [[rollout, sglang] fix: drain LoRA weights on all ranks and sync device before IPC](https://github.com/verl-project/verl/pull/9300)
- **作者**: Kev-id  **时间**: 2026-12-16 19:10 CST
- **摘要**: ### What does this PR do?  Fixes three bugs on the SGLang LoRA weight-sync path in `ServerAdapter.update_weights` and `ServerAdapter.wrap_lora_params` (`verl/workers/rollout/sglang/sglang_rollout.py`):  1. **Collective deadlock / async-iterator `TypeError` on non-leader ranks**: When `peft_config` a…

### #9298 — [[doc] chore: clarify append-only reasoning history in multi-turn rollout](https://github.com/verl-project/verl/pull/9298)
- **作者**: yhj-carson  **时间**: 2026-12-16 17:07 CST
- **摘要**: ### What does this PR do?  Clarifies the current multi-turn agent-loop behavior for reasoning models in the documentation.  The active agent loop records an append-only, token-in-token-out trajectory: previous assistant reasoning tokens are preserved and included in the training sample. If the servi…

### #9297 — [[reward, cfg, doc] feat: allow preserving special tokens in reward decoding](https://github.com/verl-project/verl/pull/9297)
- **作者**: yhj-carson  **时间**: 2026-12-16 16:56 CST
- **摘要**: ### What does this PR do?  Adds a scoped `reward.skip_special_tokens` option (default `True`) so custom reward functions can receive newly added vocabulary tokens in `solution_str`.  The flag is read by `RewardManagerBase` and used by all built-in reward managers when decoding responses. The default…

### #9296 — [[rollout, trtllm] fix: initialize the standalone CPU mesh on all ranks](https://github.com/verl-project/verl/pull/9296)
- **作者**: Salieri2077  **时间**: 2026-12-16 16:43 CST
- **摘要**: ### What does this PR do?  Addresses **V42** in #9052 (part of #9052). In standalone mode, TRT-LLM `ServerAdapter.update_weights()` only built the CPU device mesh on the replica leader, so follower ranks crashed while the leader hung in the collective.  `ServerAdapter._init_server_adapter()` created…

### #9295 — [[reward, data, doc] chore: clarify GSM8K format-sensitive metric](https://github.com/verl-project/verl/pull/9295)
- **作者**: yhj-carson  **时间**: 2026-12-16 16:39 CST
- **摘要**: ### What does this PR do?  The default GSM8K pipeline is intentionally format-sensitive: the preprocessing prompt asks for answers after `####`, and the built-in reward calls `compute_score(..., method="strict")`. This is intentional to test format learning, but the behavior was not clearly document…

### #9294 — [fix(sft): zero the loss-mask tail at sample boundaries instead of wrapping](https://github.com/verl-project/verl/pull/9294)
- **作者**: simon-147258  **时间**: 2026-12-16 16:38 CST
- **摘要**: ## Problem  In `sft_loss()` with `pad_mode=NO_PADDING`, the flattened loss mask is aligned to `log_prob` with `torch.roll(shifts=-1)`. `roll` is circular, so the shift leaks across sample boundaries inside the flattened batch.  ## Root cause  ```python loss_mask_flatten = loss_mask.values() loss_mas…

### #9293 — [[rollout, cfg, doc] chore: deprecate unused use_inference_chat_template](https://github.com/verl-project/verl/pull/9293)
- **作者**: yhj-carson  **时间**: 2026-12-16 15:41 CST
- **摘要**: ### What does this PR do?  `actor_rollout_ref.rollout.multi_turn.use_inference_chat_template` is exposed in the config and documented, but the active agent-loop rollout path never reads it. Setting it to `True` currently has no effect and produces no warning.  This PR takes the deprecation path requ…

### #9292 — [fix(rollout): apply K1 rejection threshold band to -log_ratio correctly](https://github.com/verl-project/verl/pull/9292)
- **作者**: simon-147258  **时间**: 2026-12-16 15:21 CST
- **摘要**: ## Problem  For `*k1` rejection-sampling options, `rollout_rs_threshold` is documented as **lower/upper ratio bounds** (e.g. `"0.1_1.2"` keeps `ratio` in `[0.1, 1.2]`, see `docs/algo/rollout_corr.md` and the docstring of `compute_rollout_rejection_mask`). In practice the band is inverted.  ## Root c…

### #9291 — [[Ascend] Kimi K3.1 integration with recurrent KDA layout fix](https://github.com/verl-project/verl/pull/9291)
- **作者**: wangbo-hw  **时间**: 2026-12-16 14:44 CST
- **摘要**: ## Scope  This draft brings the Kimi K3.1 Ascend integration from #9188 to `main` together with a follow-up for rollout/Actor probability parity. The first five commits are from #9188. The final commit is the follow-up reviewed in [yang131/verl#3](https://github.com/yang131/verl/pull/3).  The Kimi A…

### #9290 — [[worker] fix: restore the previous expandable_segments setting after weight sync](https://github.com/verl-project/verl/pull/9290)
- **作者**: njh1205  **时间**: 2026-12-16 14:31 CST
- **摘要**: ### What does this PR do?  `ActorRolloutRefWorker.update_weights()` sets `set_expandable_segments(False)` during weight sync and then restores it with a hard-coded `set_expandable_segments(True)` — both in the colocated checkpoint-engine path (`finally:` block) and at the end of the naive path. A wo…
