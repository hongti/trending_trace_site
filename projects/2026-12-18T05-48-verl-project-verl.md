# verl-project/verl — 动态追踪

> 生成时间: 2026-12-18 13:48 CST

## AI 总结

以下是 **verl-project/verl** 仓库近期动态的中文摘要：

### 📋 Issue
- **奖励解析器安全审计 (#9333)**：发现 `math_dapo` 和 `gsm8k` 解析器存在漏洞，会错误接受格式不正确的数学答案，并附带了 CPU 复现用例与测试建议。
- **FSDP2 训练优化 RFC (#9328)**：提议在全参数 SFT 阶段，基于 PyTorch FSDP2 将未绑定（untied）的稠密输入嵌入层按行分块处理，以限制其梯度的生命周期并降低内存峰值。

### 🔧 Pull Request
**新特性与重要变更**
- **FSDP2 大嵌入分块训练 (#9330)**：落实 #9328 的提案，在 FSDP2 下支持将大规模输入嵌入表分片为独立的行块进行训练（默认关闭）。
- **SeedOmni 多模块 RL 引擎 (#9329)**：新增 `VeOmniOmniEngine`，以支持 VeOmni SeedOmni 多模块 DAG 模型（如 DeepSeek-V4.1）的强化学习训练。
- **原生 IPC 与全权重广播 (#9331)**：在 CUDA 和 Ascend 平台上支持原生 vLLM 权重传输后端，并添加了 GLM-5.3-Flash 的回归测试。
- **Qwen4 对数概率校验 (#9332)**：在策略更新前后新增对 Qwen4 token 对数概率的校验机制，包含 PLE 加载、路由及 FP32 head 预热功能。

**Bug 修复与性能优化**
- **加固奖励解析器 (#9334)**：修复 #9333 中的漏洞，阻止 `gsm8k` 和 `math_dapo` 解析器接受未明确给出唯一正确答案的输出。
- **Megatron 填充对齐修复 (#9335)**：修复 THD packing 和动态上下文并行填充掩码生成中 `min_local_rows` 的对齐问题。
- **Triton 反向传播性能优化 (#9337)**：在 CUDA Triton split-N 反向传播中跳过未匹配的 logit 更新，提升性能。
- **多模态后处理修复 (#9326)**：修复 Agent loop 后处理时视觉占位符（如 `<|image_pad|>`）数量不一致导致报错的问题。
- **Worker 监控防重入 (#9327)**：避免重复启动 worker 存活状态监视器，防止覆盖原有引用。

**CI 与硬件集成**
- **SGLang Ascend 工作流 (#9336)**：将 4 个 SGLang Ascend 工作流转换为可复用工作流，并集成到代码覆盖率收集和 PR 路由中（每日收集任务从 10 扩展至 14 个）。

### 🚀 Release
- 本期动态中**无新版本发布**。

---

## 🐛 Issues

### #9333 — [[reward_score] Red-team audit: math_dapo and gsm8k parsers falsely accept malformed answers (CPU repro + proposed tests)](https://github.com/verl-project/verl/issues/9333)
- **作者**: lindicaphxag-tech  **时间**: 2026-12-17 21:51 CST
- **摘要**: ## Problem  `verl/experimental/reward_loop/reward_score/` is the reward signal for RLVR math runs. Its tests today are happy-path/parser-shape tests (`tests/utils/reward_score/test_math_dapo_bold_label_on_cpu.py`, `tests/utils/reward_score/test_preset_reward_routing_on_cpu.py`); there is no adversar…

### #9328 — [[RFC][FSDP2] Bound the lifetime of dense embedding gradients during full-parameter SFT](https://github.com/verl-project/verl/issues/9328)
- **作者**: zhangdw156  **时间**: 2026-12-17 16:32 CST
- **摘要**: ### Feature request  Would verl accept an opt-in SFT path for training an untied embedding in row chunks under standard PyTorch FSDP2? The first target would be a dense input embedding on a 1D mesh. A trainable per-layer n-gram table (PLE) is a motivating use case, with model-specific adaptation kep…

## 🔀 Pull Requests

### #9337 — [[training_utils, perf] fix: skip unmatched logit updates in Triton top-k backward](https://github.com/verl-project/verl/pull/9337)
- **作者**: yanghao22  **时间**: 2026-12-18 11:06 CST
- **摘要**: ### What does this PR do?  Score Centering can ask for the action log probability plus 128 candidate log probabilities. In the CUDA Triton split-N backward, every one of the additional queries currently triggers an elementwise comparison and update across the entire logits tile. Most queried IDs lie…

### #9336 — [[ci, hardware] feat: integrate SGLang Ascend workflows into coverage collection and PR routing](https://github.com/verl-project/verl/pull/9336)
- **作者**: lxb007981  **时间**: 2026-12-18 11:06 CST
- **摘要**: Convert four SGLang Ascend workflows to reusable workflows with optional coverage collection, extending the daily collection from 10 to 14 workflows.  Centralize their existing PR path filters in pr_paths.json and dispatch them through the precision test workflow. Preserve normal PR workload command…

### #9335 — [[megatron] fix: keep min_local_rows padding aligned to CP/TP layout](https://github.com/verl-project/verl/pull/9335)
- **作者**: mynotwo  **时间**: 2026-12-18 10:27 CST
- **摘要**: ### What does this PR do?  Fixes alignment of `min_local_rows` padding in Megatron THD packing and dynamic context-parallel padding-mask generation (`Refs #9052`, item V50).  - Rounds `min_total_rows` up to `align_size` (`tp_size * cp_size * cp_layout_factor`) in both `_local_padding_mask()` (`verl/…

### #9334 — [[reward] fix: harden gsm8k and math_dapo parsers against malformed answers](https://github.com/verl-project/verl/pull/9334)
- **作者**: lindicaphxag-tech  **时间**: 2026-12-17 22:03 CST
- **摘要**: Fixes #9333  ## What & why  The reward parsers in `verl/experimental/reward_loop/reward_score/` currently accept completions that never commit to a single correct answer. #9333 lists the CPU repros on `main` (`7335a57`):  - `gsm8k`: `#### 42 is not right; the real answer is 43`, `#### 42 or 43`, `##…

### #9332 — [[trainer] feat: check Qwen4 token log probabilities across policy updates](https://github.com/verl-project/verl/pull/9332)
- **作者**: wangx700  **时间**: 2026-12-17 21:21 CST
- **摘要**: ### Purpose  Compare rollout, recomputed and pre-update token log probabilities under the response mask. Record policy publication witnesses. Includes the Qwen4 PLE loading, routing and FP32 head prerequisites from [#9281](https://github.com/verl-project/verl/pull/9281). Reconcile the overlapping ho…

### #9331 — [[ckpt, vllm] feat: support native IPC and full-weight broadcast on CUDA and Ascend](https://github.com/verl-project/verl/pull/9331)
- **作者**: Annarine  **时间**: 2026-12-17 18:12 CST
- **摘要**: ### What does this PR do?  Select the native vLLM weight transfer backend when the trainer and rollout initialize. Add shared GLM-5.3-Flash regression tests for colocated IPC and separate-device broadcast. **All four three-step cases passed on two Ascend NPUs at `70f3727f`. CUDA validation is pendin…

### #9330 — [[fsdp, model] feat: train large embeddings in row chunks with FSDP2](https://github.com/verl-project/verl/pull/9330)
- **作者**: zhangdw156  **时间**: 2026-12-17 17:00 CST
- **摘要**: ### What does this PR do?  Implements the opt-in SFT path discussed in #9328. One untied input table is partitioned into separately sharded row chunks. The feature is off by default and has no quantization dependency.  After review, dac761b deferred the Qwen4 per-layer adapter and its two-table inte…

### #9329 — [[veomni, cfg] feat: add VeOmniOmniEngine for SeedOmni multi-module RL (DeepSeek-V4.1)](https://github.com/verl-project/verl/pull/9329)
- **作者**: Coach257  **时间**: 2026-12-17 16:38 CST
- **摘要**: ### What does this PR do?  Adds the `veomni_omni` training engine (`VeOmniOmniEngine` / `VeOmniOmniEngineWithLMHead`) to support VeOmni SeedOmni multi-module DAG models (such as DeepSeek-V4.1 Flash with `text_encoder` + `ngram` + `llm` modules) in `verl` RL training (GRPO / PPO).  > **Draft PR note*…

### #9327 — [[single_controller] fix: avoid starting a second worker aliveness monitor](https://github.com/verl-project/verl/pull/9327)
- **作者**: Lei9Yang  **时间**: 2026-12-17 15:56 CST
- **摘要**: ### What does this PR do?  Addresses V24 in #9052, reported by @BugNotFoundX. Calling `WorkerGroup.start_worker_aliveness_check()` twice used to replace the group's only reference to the first monitor while both threads kept polling the same workers.  ### Checklist Before Starting  - [x] Checked [PR…

### #9326 — [[rollout] fix: preserve vision placeholders during agent-loop postprocessing](https://github.com/verl-project/verl/pull/9326)
- **作者**: FZYsheep  **时间**: 2026-12-17 15:37 CST
- **摘要**: ### What does this PR do?  Fix the shared multimodal postprocessing failure in upstream CI after #9229:  > ValueError: The total number of `<|image_pad|>` tokens in the prompts should be the same as the number of images passed. Found total 0 `<|image_pad|>` tokens and 1 images.  Observed in [vLLM ag…
