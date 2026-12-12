# verl-project/verl — 动态追踪

> 生成时间: 2026-12-12 23:01 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl** 近期动态的中文摘要：

### 🐛 Issue 动态
- **GSM8K 评分器导致错误反馈 (#9205)**：有用户反馈在 v0.10.0 版本中，GSM8K 评分器使用的正则表达式会将句末的句号（如 "... is 48."）作为答案的一部分提取。由于系统进行严格的字符串比对，这导致本应正确的答案被判为 0 分，进而使得 GRPO 的优势值错误地变为负值，影响模型训练。

### 🚀 Pull Request 动态
**重要修复：**
- **奖励计算修复 (#9206)**：针对上述 #9205 问题，修复了 GSM8K 提取答案的逻辑，会自动剥离答案末尾的句号和逗号，确保正确答案能获得正常评分。
- **Megatron 权重与优化器修复 (#9204, #9203)**：修复了 Megatron v2 在 CPU offload 恢复训练时覆盖已恢复权重和重置 Adam 步骤的严重 Bug；同时修复了仅恢复模型权重时，首次更新使用初始化权重覆盖已恢复策略的问题。
- **Rollout 稳定性修复 (#9199, #9198, #9197, #9196)**：
  - 修复 `ToolAgentLoop` 跨生成轮次的指标聚合错误。
  - 修复缓存重放 TransferQueue 数据时多轨迹键丢失和 prompt 覆盖缺陷。
  - 修复 vLLM Rollout 中通过 CUDA IPC 交接前缺少设备同步的问题。
  - 修复部分 Rollout 重试时 `min/max_global_steps` 丧失单调性的边缘情况。

**新特性与兼容性：**
- **自定义优势估计器扩展 (#9201)**：V1 训练器新增 `algorithm.adv_extra_fields` 配置，允许自定义优势估计器获取奖励组件等额外批次字段。
- **VeOmni 混合模型修复 (#9200)**：修复 VeOmni R3 replay 在处理混合 dense 和 MoE 层模型时的索引错误。
- **Ascend 硬件升级 (#9202)**：将 Ascend 平台的 MindSpeed-Bridge 升级至 26.3.0_v0.5.0，解决 NPU 兼容性问题。

### 📦 Release 动态
近期无新的 Release 发布。

---

## 🐛 Issues

### #9205 — [[reward] gsm8k scorer gives 0 to correct answers that end a sentence ("... is 48.") and turns them into negative GRPO advantage](https://github.com/verl-project/verl/issues/9205)
- **作者**: Cudrix-dev  **时间**: 2026-12-12 19:37 CST
- **标签**: bug
- **摘要**: ### System Info  - verl v0.10.0 (`769b3e600203af5257caad7b7cdb4588b75e4e2e`); the scorer code is unchanged on `main` (`bb7ae42ac4a935d43973ac60b1470db97e08dc49`), now at `verl/experimental/reward_loop/reward_score/gsm8k.py` - Python 3.12, torch 2.14.0+cu130, vLLM 0.34.0, transformers 5.18.0 - 1x A10…

## 🔀 Pull Requests

### #9206 — [[reward] fix: strip trailing period and commas from gsm8k extracted answers](https://github.com/verl-project/verl/pull/9206)
- **作者**: four1er  **时间**: 2026-12-12 20:43 CST
- **摘要**: Fixes #9205  ## Problem  The gsm8k scorer's number regex `[0-9\.\,]+` captures a sentence-ending period as part of the answer, and `compute_score` compares strings exactly, so correct answers score 0 (negative GRPO advantage):  | case | before | after | |---|---|---| | flexible `... is 48.` (gt 48) …

### #9204 — [[megatron, ckpt] fix: preserve weights and Adam steps on offloaded resume](https://github.com/verl-project/verl/pull/9204)
- **作者**: zupengwang  **时间**: 2026-12-12 19:18 CST
- **摘要**: ### What does this PR do?  Fixes #8765  With full CPU offload and precision-aware Adam, a Megatron v2 resume can overwrite the restored weights and reset the optimizer step. In the repro, all 1,024 BF16 weights changed during load and the live Adam counter read 1 instead of 3. Both now match uninter…

### #9203 — [[megatron, ckpt] fix: refresh main parameters after model-only resume](https://github.com/verl-project/verl/pull/9203)
- **作者**: zupengwang  **时间**: 2026-12-12 18:56 CST
- **摘要**: ### What does this PR do?  Fixes #8604  When a Megatron actor restores weights without optimizer state, the first update can overwrite the restored policy with weights derived from initialization. Refresh the optimizer's local main parameters once, after the v2 model load succeeds.  ### Checklist Be…

### #9202 — [[hardware, ci, doc] chore: bump MindSpeed-Bridge to 26.3.0_v0.5.0 on Ascend](https://github.com/verl-project/verl/pull/9202)
- **作者**: lxb007981  **时间**: 2026-12-12 16:58 CST
- **摘要**: ### What does this PR do?  Backport #9085 to release/v0.10.0 to resolve compatibility issues with FLA NPU 26.10.0 introduced in #9001.  Update Ascend A2/A3/A5 Dockerfiles, the vLLM NPU installation script, and the corresponding docs.  ### Checklist Before Starting  - [x] Search for similar PRs. Past…

### #9201 — [ [trainer] feat: expose extra V1 batch fields to custom advantage estimators](https://github.com/verl-project/verl/pull/9201)
- **作者**: Mecoli1219  **时间**: 2026-12-12 16:44 CST
- **摘要**: ### What does this PR do?  V1 currently fetches a fixed set of fields for advantage computation. This PR adds `algorithm.adv_extra_fields` so custom estimators can also use reward components or other metadata already stored in TransferQueue.  The default is `[]`. Fixed-signature estimators and the d…

### #9200 — [[veomni] fix: index R3 replay by decoder layer for mixed dense and MoE models](https://github.com/verl-project/verl/pull/9200)
- **作者**: yeyeyeping  **时间**: 2026-12-12 12:55 CST
- **摘要**: ### What does this PR do?  Fixes VeOmni R3 replay for decoders that mix dense and MoE layers. R3 reads rollout targets by absolute decoder index, so dense layers leave the routing of subsequent MoE layers unchanged. For example, in a four-layer decoder with MoE at layers 1 and 3, each replay mode us…

### #9199 — [[rollout] fix: aggregate ToolAgentLoop metrics across generation turns](https://github.com/verl-project/verl/pull/9199)
- **作者**: Gavin-Meng  **时间**: 2026-12-12 11:54 CST
- **摘要**: ### What does this PR do?  Addresses V45 in #9052. If two turns use replicas with weight versions `[9, 10]` and `[4, 5]`, `ToolAgentLoop` currently records `[9, 5]`. The trainer uses these bounds to compute the version span. This change preserves the actual range, `[4, 10]`, and corrects two related…

### #9198 — [[rollout, trainer, doc] fix: preserve multi-trajectory keys and prompt coverage in rollout_tq cache replay](https://github.com/verl-project/verl/pull/9198)
- **作者**: kaitzu868  **时间**: 2026-12-12 11:35 CST
- **摘要**: ### What does this PR do?  Fixes #8651.  Fixes two defects in `RolloutTqSkip.load_dump_data` and `SkipManager.annotate_tq(phase="submit")` when replaying cached V1 TransferQueue rollout batches (`skip.rollout_tq`):  1. **Preserve multi-trajectory keys (`index > 0`) and rewrite the per-row `uid` colu…

### #9197 — [[rollout, vllm] fix: synchronize device before IPC handoff in _direct_send_large_weight](https://github.com/verl-project/verl/pull/9197)
- **作者**: HollowMan6  **时间**: 2026-12-12 05:16 CST
- **摘要**: ### What does this PR do?  Adds the missing `get_torch_device().synchronize()` in `BucketedWeightSender._direct_send_large_weight()` before exporting the CUDA IPC handle via `reduce_tensor(weight)` and sending it over ZMQ to the receiver process.  The standard bucketed path calls `get_torch_device()…

### #9196 — [[rollout] fix: preserve monotonic min/max_global_steps across partial rollout retries](https://github.com/verl-project/verl/pull/9196)
- **作者**: HollowMan6  **时间**: 2026-12-12 05:16 CST
- **摘要**: ### What does this PR do?  Fixes two edge cases in `FullyAsyncLLMServerClient.generate()` when tracking `min_global_steps` and `max_global_steps` across partial rollout retries:  1. Ignore zero-token aborted attempts (`len(output.token_ids) == 0`) so a request rejected at a replica admission gate do…
