# verl-project/verl — 动态追踪

> 生成时间: 2026-12-03 05:56 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl** 近期动态的中文摘要：

### 🐛 Issue 动态
*   **#8976 异步权重同步可能导致策略冻结 (Bug)**
    在 v0.9.1 版本中，使用 `colocate_async` 模式（Megatron 后端配合 vLLM 0.24 rollout）时，异步优化器与权重导出（`async_send_weights`）之间存在竞态条件。这会导致 rollout 策略在旧（冻结）权重上静默卡死。

### 🔧 Pull Request 动态

**1. 重大重构与依赖更新**
*   **#8978 [BREAKING] 重组内部包层级结构**：重构了 `verl` 的内部包结构，将工具函数、模型补丁、算子、量化辅助工具及共享 worker 配置等模块移至对应子系统附近，并清理了遗留模块。
*   **#8979 依赖升级**：将 `tilelang` 从 0.1.15 升级至 0.1.16。

**2. 新特性与性能优化**
*   **#8972 支持 Mistral Small 4 静态 FP8 检查点**：扩展现有 FP8 rollout 框架，支持直接从官方 `Mistral-Small-4-119B-2603` 静态 FP8 检查点进行文本 GRPO 训练。
*   **#8980 并行启动独立 rollout 副本**：优化分离式异步训练器（`PPOTrainerSeparateAsync`），使独立 rollout 副本能够与 trainer 初始化并行启动，提升启动效率。
*   **#8981 降低 FSDP 蒸馏显存占用**：在 FSDP 蒸馏路径的反向传播过程中重新计算分块 top-k 激活值，有效减少训练显存消耗。

**3. 核心 Bug 修复**
*   **#8974 修复 TP 下梯度损坏 (Bug)**：修复了在张量并行（TP）下，Triton 融合线性交叉熵反向传播中 `d_hidden` 未正确 all-reduce 导致的静默梯度损坏问题。
*   **#8982 修复集合通信不匹配 (Bug)**：修复在开启 `rollout_is_batch_normalize=True` 时，bypass-mode rollout 校正在数据并行组中发生的集合通信不匹配问题。
*   **#8977 修复 NaN 梯度 (Bug)**：修复了 PPO `score_centering` 中的 NaN 梯度和尾部互补下溢问题。
*   **#8973 过滤 FSDP 检查点内容**：在 Megatron-FSDP 读取检查点前过滤内容，严格遵循 `checkpoint.load_contents` 配置，避免直接全量写入模板张量存储。
*   **#8975 明确 PPO V1 缺失依赖**：修复并说明了 PPO V1 运行时缺失的依赖（如 `TransferQueue` 导入链路中的 `cachetools`）。

### 🚀 Release 动态
*   **近期无新版本发布**。

---

## 🐛 Issues

### #8976 — [[Bug] Colocated weight sync can transfer stale (frozen) weights: async optimizer/offload work races with weight export in async_send_weights (v0.9.1, Megatron + vLLM 0.24)](https://github.com/verl-project/verl/issues/8976)
- **作者**: bqgao  **时间**: 2026-12-02 22:12 CST
- **摘要**: ## Summary  In verl 0.9.1 with `trainer_mode=colocate_async` (Megatron backend, PP2×EP8, full param+optimizer offload, vLLM 0.24 rollout, 4 nodes × 8 GPUs), the rollout policy can silently freeze at its initial weights: training updates the Megatron module every step, but every weight sync delivers …

## 🔀 Pull Requests

### #8982 — [[algo, megatron] fix: normalize rollout IS weights in the data-parallel group](https://github.com/verl-project/verl/pull/8982)
- **作者**: Hang-get  **时间**: 2026-12-03 04:49 CST
- **摘要**: ### What does this PR do?  Fix a collective mismatch in bypass-mode rollout correction with `rollout_is_batch_normalize=True` and pipeline parallelism. Only the final pipeline stage computes the policy loss, but IS normalization currently calls `all_reduce` on WORLD. Earlier stages wait for backward…

### #8981 — [[fsdp, algo] perf: recompute chunked top-k activations during backward](https://github.com/verl-project/verl/pull/8981)
- **作者**: Hang-get  **时间**: 2026-12-03 04:49 CST
- **摘要**: ### What does this PR do?  Reduce training memory in the existing opt-in `use_chunked_topk=True` FSDP distillation path. Its forward pass avoids a full vocabulary log-softmax, but autograd retains the FP32 vocabulary casts from every chunk until backward. Non-reentrant checkpointing now recomputes t…

### #8980 — [[trainer] feat: start standalone rollout replicas in parallel with trainer init](https://github.com/verl-project/verl/pull/8980)
- **作者**: wenjung2007  **时间**: 2026-12-03 02:37 CST
- **摘要**: ### What does this PR do?  Resolves the TODO in `PPOTrainerSeparateAsync._setup` (`# TODO: make initialization parallel with super().init()`). Today the separate-async trainer initializes the trainer workers first (`super()._setup()`), and only then starts the standalone rollout replicas, so the two…

### #8979 — [build(deps): bump tilelang from 0.1.15 to 0.1.16](https://github.com/verl-project/verl/pull/8979)
- **作者**: dependabot[bot]  **时间**: 2026-12-03 01:34 CST
- **标签**: dependencies, python
- **摘要**: Bumps [tilelang](https://github.com/tile-ai/tilelang) from 0.1.15 to 0.1.16. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/tile-ai/tilelang/releases">tilelang's releases</a>.</em></p> <blockquote> <h2>v0.1.16</h2> <h2>Highlights</h2> <ul> <li><strong>Asce…

### #8978 — [[BREAKING][worker, rollout, trainer, training_utils, tool, reward] refactor: reorganize package hierarchy, domain utils, and legacy modules](https://github.com/verl-project/verl/pull/8978)
- **作者**: wuxibin89  **时间**: 2026-12-02 23:10 CST
- **摘要**: ### What does this PR do?  Reorganizes `verl`'s internal package hierarchy so utilities, model monkey patches, kernels, quantization helpers, shared worker configs, and tools live next to the subsystem that owns them instead of accumulating in top-level `verl/utils/`, `verl/models/`, `verl/tools/`, …

### #8977 — [[algo] fix: avoid score-centering NaNs and preserve tiny softmax complements](https://github.com/verl-project/verl/pull/8977)
- **作者**: Antonioxv  **时间**: 2026-12-02 22:31 CST
- **摘要**: ### What does this PR do?  Fixes NaN gradients and tail-complement underflow bugs in `verl.trainer.ppo.score_centering`.  ### Checklist Before Starting  - [x] Search for similar PRs: https://github.com/verl-project/verl/pulls?q=score_centering - [x] PR title follows `[{modules}] {type}: {description…

### #8975 — [[trainer] fix: explain missing PPO V1 runtime dependencies](https://github.com/verl-project/verl/pull/8975)
- **作者**: ChaseZhang-ai  **时间**: 2026-12-02 21:47 CST
- **摘要**: ### What does this PR do?  PPO V1 imports TransferQueue before creating its trainer. Importing the trainer also reaches the rollout router, which imports cachetools. Both packages come from the backend extras through `verl-core`. A base or incomplete installation can fail inside a Ray actor with a b…

### #8974 — [[hardware, training_utils] fix: all-reduce d_hidden in triton fused linear cross entropy backward under TP](https://github.com/verl-project/verl/pull/8974)
- **作者**: Einspanner123  **时间**: 2026-12-02 20:53 CST
- **摘要**: ## Title  ``` [hardware, training_utils] fix: all-reduce d_hidden in triton fused linear cross entropy backward under TP ```  ## Body  ### What does this PR do?  Fixes a silent gradient-corruption bug in the triton fused linear cross entropy backends (CUDA and Ascend) under tensor parallelism.  The …

### #8973 — [[megatron, ckpt] fix: filter FSDP checkpoint contents before loading](https://github.com/verl-project/verl/pull/8973)
- **作者**: Hang-get  **时间**: 2026-12-02 18:37 CST
- **摘要**: ### What does this PR do?  Honor `checkpoint.load_contents` before Megatron-FSDP reads a checkpoint. PyTorch DCP writes directly into the template's tensor storage. Building a full template and only gating the subsequent `load_state_dict()` calls is too late: a model-only restore can overwrite live …

### #8972 — [[fsdp, vllm, model] feat: support Mistral Small 4 static FP8 checkpoints](https://github.com/verl-project/verl/pull/8972)
- **作者**: diqiuzhuanzhuan  **时间**: 2026-12-02 18:14 CST
- **摘要**: ### What does this PR do?  Extend verl's existing FP8 rollout framework to support text GRPO training directly from the official mistralai/Mistral-Small-4-119B-2603 static FP8 checkpoint.  FSDP2 loads dequantized weights for BF16 training, while vLLM retains the checkpoint's native static FP8 config…
