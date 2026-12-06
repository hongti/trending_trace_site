# verl-project/verl — 动态追踪

> 生成时间: 2026-12-06 16:00 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl** 近期动态的中文摘要：

### 📋 Issue
*   **#9052 [追踪] verl 控制平面与生命周期 Bug 审计 (v0.9.1 -> main)**
    *   **核心内容：** 开发者在使用轻量级模块化形式化验证工具审查 RL 控制平面时，对状态转换、资源回滚和 Checkpoint 处理进行了系统审计，成功复现了从 v0.9.1 到 main 分支的 27 个问题。这是一项旨在全面排查和提升系统底层稳定性的重要跟踪任务。

### 🔨 Pull Requests (PR)
近期 PR 主要集中在**新模型适配、性能优化**以及**多处关键逻辑/系统 Bug 修复**：

**✨ 新特性**
*   **#9050：支持 Mistral Small 4 静态 FP8 检查点**
    *   扩展了 verl 现有的 FP8 rollout 框架，支持直接使用官方 `Mistral-Small-4-119B-2603` 静态 FP8 权重进行文本 GRPO 训练，FSDP2 可直接加载。

**🚀 性能优化**
*   **#9053：优化 TorchTitan log-probs 计算**
    *   避免在计算 log-probs 时在每个 TP rank 上实例化完整词表，保持 DTensor 分片状态，显著节省内存和通信开销。
*   **#9049：重构动态输出打包顺序**
    *   优化动态批处理中的 `postprocess_batch_func()`，在打包前恢复动态输出顺序，减少中间不规则张量的拆解与重排开销。
*   **#9048：加速验证阶段的 CPU 指标聚合**
    *   在多响应验证中，批量处理 bootstrap 极值缩减操作，显著加速 best/worst 等指标的 CPU 聚合速度。

**🐛 重要修复**
*   **模型与训练**
    *   **#9058 [FSDP]：** 修复 FSDP2 下，当线性层 `out_features` 小于 FSDP 网格大小时（如 Qwen3.5 的 `mlp.shared_expert_gate`）LoRA 合并失败的问题。
    *   **#9051 [Trainer]：** 修复 `maj@N` 验证中，失败的会话被错误忽略导致准确率虚高的问题（现统一计为错误）。
    *   **#9055 [Trainer/Reward]：** 修复在 colocate 模式下同时使用自定义奖励函数时，V1 trainer 在首次训练或验证步骤崩溃的问题。
*   **奖励系统**
    *   **#9056：** 修复奖励模型拒绝请求（如 HTTP 400）导致奖励评分卡顿长达 6 分钟的问题，现在会直接透传 HTTP 错误状态。
    *   **#9054：** 修复 `math_dapo` Minerva 评分模块无法正确读取 `**Final Answer:**` 标签导致正确答案被误判为 -1 的问题。
*   **系统与可靠性**
    *   **#9057 [Misc]：** 修复 `timeout_limit` 多进程路径中的三个严重资源耗尽 Bug：管道缓冲区死锁、进程泄漏和文件描述符 (FD) 泄漏。

### 🚀 Release
*   近期仓库无新的 Release 发布记录。

---

## 🐛 Issues

### #9052 — [[Tracking] Control-Plane and Lifecycle Bug Audit on verl (v0.9.1 -> main, 27 Reproduced Issues)](https://github.com/verl-project/verl/issues/9052)
- **作者**: yufoo1  **时间**: 2026-12-06 05:37 CST
- **摘要**: Hi `verl` maintainers,  While developing a lightweight modular formal verification tool for RL control planes, we systematically audited control-plane state transitions, resource rollback, checkpoint persistence, and worker lifecycle invariants across `verl` (`v0.9.1 @ 1876b06d` through recent `main…

## 🔀 Pull Requests

### #9058 — [[fsdp] fix: LoRA merge for FSDP2 linear layers with out_features < FSDP size](https://github.com/verl-project/verl/pull/9058)
- **作者**: 1tex  **时间**: 2026-12-06 12:58 CST
- **摘要**: ### What does this PR do?  Under FSDP2, merging LoRA into a linear layer whose `out_features` is smaller than the FSDP mesh size fails. For example, `mlp.shared_expert_gate` (`[1, 2048]`) in Qwen3.5-35B-A3B, with `target_modules=all-linear` on 4 GPUs:  ```text RuntimeError: aten.add_.Tensor: in-plac…

### #9057 — [[misc] fix: prevent pipe deadlock, process leaks, and FD leaks in timeout_limit](https://github.com/verl-project/verl/pull/9057)
- **作者**: aadityabuilds  **时间**: 2026-12-06 07:26 CST
- **摘要**: ### What does this PR do?  Fixes three reliability/resource-exhaustion bugs in the multiprocessing path (`use_signals=False`) of `timeout_limit` in `verl/utils/misc/py_functional.py`:  1. **Pipe-buffer deadlock on large return values (>64 KB):** `wrapper_mp` previously called `process.join(timeout=s…

### #9056 — [[reward] fix: pass reward-model HTTP error status through the reward router](https://github.com/verl-project/verl/pull/9056)
- **作者**: xinxuxin  **时间**: 2026-12-06 06:31 CST
- **摘要**: ### What does this PR do?  A reward model that rejects a request with HTTP 400 (for example a prompt over its max length) stalls reward scoring for about six minutes per request. The reward router calls `raise_for_status()` on the reward-model server's response, so every upstream error reaches the c…

### #9055 — [[trainer, reward] fix: pass per-sample reward inputs to custom reward functions in colocate mode](https://github.com/verl-project/verl/pull/9055)
- **作者**: xinxuxin  **时间**: 2026-12-06 06:31 CST
- **摘要**: ### What does this PR do?  With a colocated reward model and a custom reward function (the GenRM / rule + GenRM setup in `docs/advance/reward_loop.rst`), the V1 trainer fails on its first training or validation step with `KeyError: 'data_source'`.  Root cause: `_compute_reward_colocate` reads only `…

### #9054 — [[reward] fix: read **Final Answer:** labels in math_dapo Minerva scoring](https://github.com/verl-project/verl/pull/9054)
- **作者**: xinxuxin  **时间**: 2026-12-06 06:31 CST
- **摘要**: ### What does this PR do?  `math_dapo` scores `**Final Answer:** 16` as -1 against ground truth 16 (prediction `**16`); the same happens with `**Final Answer:** \boxed{16}`.  Root cause: #8653 added a bold-label alternative to `is_correct_minerva`'s `answer_pattern`, but it only starts with `**Answe…

### #9053 — [[worker, perf] refactor: avoid vocabulary gathers for TorchTitan log-probs](https://github.com/verl-project/verl/pull/9053)
- **作者**: Hang-get  **时间**: 2026-12-06 05:42 CST
- **摘要**: ### What does this PR do?  Avoid materializing the full vocabulary on every TorchTitan TP rank when a packed batch needs sampled-token log-probabilities without entropy. Keep the DTensor sharded and use FlashAttention's existing tensor-parallel cross-entropy API for CUDA tensors with evenly divided …

### #9051 — [[trainer] fix: count failed validation sessions as incorrect in maj@N](https://github.com/verl-project/verl/pull/9051)
- **作者**: xinxuxin  **时间**: 2026-12-06 04:24 CST
- **摘要**: ### What does this PR do?  A failed validation session inflates `val-core/<source>/acc/maj@N/mean`. Two prompts, n=4: prompt A answers right 3 times out of 4; prompt B answers wrong 3 times and one session fails. `acc/mean@4` is 0.375 as expected, but `acc/maj@4/mean` is **0.862**. If B's fourth ses…

### #9050 — [[fsdp, vllm, model] feat: support Mistral Small 4 static FP8 checkpoints](https://github.com/verl-project/verl/pull/9050)
- **作者**: diqiuzhuanzhuan  **时间**: 2026-12-06 02:20 CST
- **摘要**: ### What does this PR do?  Extend verl's existing FP8 rollout framework to support text GRPO training directly from the official mistralai/Mistral-Small-4-119B-2603 static FP8 checkpoint.  FSDP2 loads dequantized weights for BF16 training, while vLLM retains the checkpoint's native static FP8 config…

### #9049 — [[worker, perf] refactor: restore dynamic output order before packing](https://github.com/verl-project/verl/pull/9049)
- **作者**: Frank1E666  **时间**: 2026-12-06 00:11 CST
- **摘要**: ### What does this PR do?  With dynamic batching, `postprocess_batch_func()` packs micro-batch output rows into an intermediate jagged NestedTensor, then calls `restore_dynamic_batch()` to unpack, reorder, and pack the entire output again.  Restore sample order using the original row views before pa…

### #9048 — [[trainer, perf] refactor: batch bootstrap extrema reductions](https://github.com/verl-project/verl/pull/9048)
- **作者**: Frank1E666  **时间**: 2026-12-05 23:15 CST
- **摘要**: ### What does this PR do?  Speeds up CPU best/worst metric aggregation during multi-response validation. `process_validation_metrics()` calls `bootstrap_metric()` with 1,000 resamples for each sample size, UID and numeric variable. The current max/min path gathers each resample twice and makes 2,000…
