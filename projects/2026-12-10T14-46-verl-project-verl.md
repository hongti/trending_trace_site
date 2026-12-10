# verl-project/verl — 动态追踪

> 生成时间: 2026-12-10 22:46 CST

## AI 总结

# verl-project/verl 仓库近期动态摘要

## 📋 Issue

- **#9163 [bug] 多节点 SGLang DP Attention 启动失败**
  多节点 SGLang rollout 的端口分配存在问题：当前仅预留了 rendezvous 端口，导致其他节点启动时可能端口冲突/失败。（由 Seren-hao 报告，随后由 PR #9164 修复）

## 🔧 Pull Request

### 新特性
- **#9168 [data, rollout] 支持 DeepSeek V4 Vision token 处理**
  为 DeepSeek V4 Vision 检查点增加视觉 token 处理能力（与文本模型共享 `model_type=deepseek_v4`），扩展多模态支持。
- **#9160 [rollout, vllm] 长运行请求在生成中途迁移至空闲副本**
  在同步 rollout 中，少数繁忙副本在步骤末尾仍在处理请求而其他副本已空闲；本 PR 支持将长运行请求从拥挤副本迁移到空闲副本，提高整体吞吐。（目前为草案 PR，待 A/B 与训练验证）

### 重要修复
- **#9164 [sglang] 多节点启动端口块统一预留**
  修复 #9163：在所有节点统一预留公共 TCP 端口块，避免多节点 SGLang 启动失败。
- **#9170 [rollout, worker] 导出权重前同步设备**
  修复 #8976：在 colocated sync 导出/消费懒生成的模型参数前，加入显式设备同步屏障，避免权重导出不一致。
- **#9165 [training_utils] 保留 BF16 fused-head 反向残差**
  默认 Triton split-vocabulary 反向会将 FP32 logit 导数提前四舍五入为 BF16，丢失抵消效应；本 PR 修复以保留 BF16 fused-head 反向残差，提升数值稳定性。
- **#9167 [training_utils, trainer, doc] FileLogger JSONL 历史跨断点续训保留**
  修复 `FileLogger` 使用 `"wb"` 截断已有指标的问题，checkpoint resume 后不再丢失历史日志。
- **#9171 [trainer] 校验 SFT validation 配置避免运行中崩溃**
  在 `SFTTrainer.fit()` 中提前校验 validation/checkpoint 步骤配置，防止训练中途崩溃。
- **#9169 [ci] 在 Ascend nightly 脚本中正确传递 trainer 退出状态**
  修复 `run_grpo_qwen3_30b_veomni_fsdp.sh` 因缺少 `pipefail` 导致 trainer 失败被 tee 状态掩盖的问题。

### CI / 文档 / 维护
- **#9172 [ci] 抽取 Ascend 多节点 nightly 辅助函数**
  将 RayJob 提交与日志流式传输迁移至独立 runner 脚本，复用 Ray head 节点的仓库设置。
- **#9166 [recipe, doc] 在 Score Centering AIME 32K 轨迹中补充 Step 0 基线点**
  作为 #8644 的后续，补充 Qwen3-30B-A3B-Base 的经验性 Step 0 基线数据。

## 🚀 Release

本时段内未发布新版本。

---

## 🐛 Issues

### #9163 — [[bug] Multi-node SGLang DP Attention startup can fail because only the rendezvous port is reserved](https://github.com/verl-project/verl/issues/9163)
- **作者**: Seren-hao  **时间**: 2026-12-10 16:31 CST
- **摘要**: ### System Info  This report concerns the multi-node SGLang rollout port-allocation path. The current upstream source still allocates a single rendezvous port with `get_free_port(..., with_alive_sock=True)`:  https://github.com/verl-project/verl/blob/main/verl/workers/rollout/sglang/async_sglang_ser…

## 🔀 Pull Requests

### #9172 — [[ci] refactor: extract Ascend multinode nightly helpers](https://github.com/verl-project/verl/pull/9172)
- **作者**: lxb007981  **时间**: 2026-12-10 21:20 CST
- **标签**: Ascend
- **摘要**: ### What does this PR do?  Move RayJob submission and log streaming into a checked-in runner script. Launch the multinode wrapper from the staged checkout and share repository setup between the Ray head and workers.  ### Checklist Before Starting  - [x] Search for similar PRs. Paste at least one que…

### #9171 — [[trainer] fix: validate SFT validation configs to avoid mid-run crashes](https://github.com/verl-project/verl/pull/9171)
- **作者**: cyin-git  **时间**: 2026-12-10 20:15 CST
- **摘要**: Problem: SFTTrainer.fit() (identical code in sft_trainer_ray.py) schedules validation and checkpointing with:      is_valid_step = global_step % self.test_freq == 0     is_save_step = global_step % self.save_freq == 0      # early exit or validation step     if is_last_step and self.val_dataloader i…

### #9170 — [[rollout, worker] fix: synchronize device before exporting weights in colocated sync](https://github.com/verl-project/verl/pull/9170)
- **作者**: CarrotSwordsman  **时间**: 2026-12-10 19:33 CST
- **摘要**: ### What does this PR do?  Fixes #8976 by adding explicit device synchronization barriers (`get_torch_device().synchronize()`) **before** exporting/consuming lazily generated model parameters during weight synchronization, and before sending a direct large-weight CUDA IPC handle to the receiver proc…

### #9169 — [[ci] fix: propagate the trainer exit status in the VeOmni Ascend nightly script](https://github.com/verl-project/verl/pull/9169)
- **作者**: lxb007981  **时间**: 2026-12-10 19:12 CST
- **摘要**: ### What does this PR do?  run_grpo_qwen3_30b_veomni_fsdp.sh pipes the trainer into tee without pipefail, so the script exits with tee's status. When the trainer dies, nightlyCI_grpo-qwen3-30b-veomni-fsdp_ascend is still reported as success: the job has been green on GitHub while crashing at its fir…

### #9168 — [[data, rollout] feat: support DeepSeek V4 Vision token processing](https://github.com/verl-project/verl/pull/9168)
- **作者**: ke-working  **时间**: 2026-12-10 17:51 CST
- **摘要**: Title: [data, rollout] feat: support DeepSeek V4 Vision token processing  ### What does this PR do?  DeepSeek V4 Vision checkpoints share the root `model_type=deepseek_v4` with text checkpoints. With an image processor, the current Continuous Token factory selects the text builder and rejects the pr…

### #9167 — [[training_utils, trainer, doc] fix: preserve FileLogger JSONL history across checkpoint resumes](https://github.com/verl-project/verl/pull/9167)
- **作者**: tongyx361  **时间**: 2026-12-10 17:27 CST
- **摘要**: ### What does this PR do?  `FileLogger` (`trainer.logger=['console','file']`) previously opened its target JSONL file with `"wb"`, unconditionally truncating existing metrics on initialization. When a training run crashed or was preempted and resumed from an earlier checkpoint (`trainer.resume_mode=…

### #9166 — [[recipe, doc] chore: add Step 0 baseline points to Score Centering AIME 32K trajectory](https://github.com/verl-project/verl/pull/9166)
- **作者**: tongyx361  **时间**: 2026-12-10 17:11 CST
- **摘要**: ### What does this PR do?  Follow-up to [#8644](https://github.com/verl-project/verl/pull/8644): adds the empirically evaluated `Step 0` (`Qwen/Qwen3-30B-A3B-Base`) baseline data points to all three panels (`Mean@32`, `Maj@32`, and `Pass@32`) of the 32K Score Centering AIME 2024–2026 trajectory figu…

### #9165 — [[training_utils] fix: preserve BF16 fused-head backward residuals](https://github.com/verl-project/verl/pull/9165)
- **作者**: hai-meh-cs  **时间**: 2026-12-10 17:00 CST
- **摘要**: ### What does this PR do?  The default Triton split-vocabulary backward rounds FP32 logit derivatives to BF16 before computing hidden and weight gradients. This loses cancellation: identical head rows can produce a nonzero hidden gradient.  Keep three BF16 residual planes and accumulate their CUDA m…

### #9164 — [[sglang] fix: reserve common multi-node startup port blocks](https://github.com/verl-project/verl/pull/9164)
- **作者**: Seren-hao  **时间**: 2026-12-10 16:53 CST
- **摘要**: ### What does this PR do?  Fixes #9163.  Reserve a common TCP port block on all nodes of a multi-node SGLang rollout replica before starting engines. Previously, reserving only the rendezvous port could select a base whose derived metrics or other DP Attention port was already occupied.  ### Checkli…

### #9160 — [[rollout, vllm] feat: migrate long-running requests off crowded replicas mid-generation](https://github.com/verl-project/verl/pull/9160)
- **作者**: jiacao-amd  **时间**: 2026-12-10 16:20 CST
- **摘要**: ### What does this PR do?  Draft for feedback on the approach; the public-model A/B and a training run are pending (see Test).  In a synchronous rollout step most replicas drain near the end while a few still decode many requests, and a request's per-step decode time grows with the number of request…
