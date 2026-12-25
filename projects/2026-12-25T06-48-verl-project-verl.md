# verl-project/verl — 动态追踪

> 生成时间: 2026-12-25 14:48 CST

## AI 总结

以下是 **verl-project/verl** 仓库最近动态的中文摘要：

### 📋 Issue 摘要
- **配置兼容性问题 (#9506)**：报告了 Hydra 拒绝对现有的“分块 Top-K 蒸馏”选项进行常规配置覆盖的问题，影响了长上下文记忆优化的参数调整。

### 🔧 Pull Request 摘要
**新特性与性能优化**
- **DeepSeek-V4.1 权重同步与对齐 (#9513)**：实现了 VeOmni 到 vLLM-Ascend 的端到端“训练至推理”权重同步，并支持 R3 路由重放的 log-prob 对齐（针对 Ascend 950 环境）。
- **Megatron 性能优化 (#9505, #9504, #9508)**：
  - 为 Megatron 的 THD 路径新增可选的稀疏 LM-Head 投影模式（`response_only_logits`）。
  - 新增按步优化器状态卸载功能（`optimizer_offload_step`），以节省显存。
  - 在融合 LCE 中支持跳过被忽略的 token（如 prompt token 和 loss_mask==0 的 token），提升计算效率。

**重要修复**
- **配置修复 (#9507)**：修复了上述 Issue #9506 的问题，正确暴露了分块 Top-K 蒸馏的配置选项。
- **Checkpoint 与多进程修复 (#9512, #9510, #9509)**：
  - 修复了单个 rollout worker 下 NIXL checkpoint 初始化时的拓扑构建错误。
  - 在 FSDPCheckpointManager 中持久化和恢复 FP16 混合精度下的 GradScaler 状态。
  - 修复了 `extract_pg_from_exist` 中未正确过滤 `src_role_names` 导致的 placement groups 获取错误。
- **引擎与多模态修复 (#9511, #9503)**：
  - 修复 `TorchTitanEngine` 在开启 `CPUOffloadPolicy` 时手动 offload 移动的冲突问题。
  - 修复了视觉语言模型 (VLM) 在 `trust_remote_code=True` 下动态 3D M-RoPE 和 `mm_token_type_ids` 的获取失败问题。

### 🚀 Release 摘要
近期无新的 Release 版本发布。

---

## 🐛 Issues

### #9506 — [[Config] Hydra rejects ordinary overrides for existing chunked top-k distillation options](https://github.com/verl-project/verl/issues/9506)
- **作者**: huapingzhang  **时间**: 2026-12-24 21:07 CST
- **摘要**: ## Background  The FSDP top-k distillation path already implements a long-context memory optimization in `_chunked_topk_log_probs`: it avoids materializing the full `[batch, sequence, vocab]` student log-softmax tensor by computing log-sum-exp and gathering only the required student log probabilitie…

## 🔀 Pull Requests

### #9513 — [[veomni, vllm, hardware] feat: support DeepSeek-V4.1 VeOmni to vLLM-Ascend weight sync and R3 alignment](https://github.com/verl-project/verl/pull/9513)
- **作者**: wuxibin89  **时间**: 2026-12-25 12:53 CST
- **摘要**: ### What does this PR do?  Enables end-to-end training-to-inference weight synchronization and R3 router-replay log-prob alignment between VeOmni and vLLM-Ascend for `DeepSeek-V4.1-Flash` on Ascend 950DT NPUs (companion VeOmni draft PR: [ByteDance-Seed/VeOmni#1705](https://github.com/ByteDance-Seed/…

### #9512 — [[ckpt] fix: build valid NIXL topology for a single rollout worker](https://github.com/verl-project/verl/pull/9512)
- **作者**: AdaAibaby  **时间**: 2026-12-25 12:00 CST
- **摘要**: ### What does this PR do?  Fix NIXL checkpoint initialization with a single rollout worker. For one receiver, `metadata[-rollout_world_size + 1:]` starts at `0` and includes **all** trainers and rollouts. `CheckpointEngineManager.build_process_group` rejects the successor list before weight transfer…

### #9511 — [[worker] fix: skip manual offload moves under CPUOffloadPolicy in TorchTitanEngine](https://github.com/verl-project/verl/pull/9511)
- **作者**: PatrickYang2007  **时间**: 2026-12-25 10:39 CST
- **摘要**: ### What does this PR do?  Addresses **`V35`** in #9052.  When `TorchTitanEngine` runs with `engine_config.offload_policy=True` or `engine_config.forward_only=True`, it enables PyTorch FSDP2 `CPUOffloadPolicy` via `TrainingConfig(enable_cpu_offload=True)`. Under `CPUOffloadPolicy`, sharded parameter…

### #9510 — [[fsdp, ckpt] fix: persist and restore GradScaler state in FSDPCheckpointManager](https://github.com/verl-project/verl/pull/9510)
- **作者**: PatrickYang2007  **时间**: 2026-12-25 00:10 CST
- **摘要**: ### What does this PR do?  Addresses **`VB4`** in #9052.  When FP16 mixed precision is enabled (`param_dtype == torch.float16`), `FSDPEngine._build_model_optimizer()` creates `self.scaler = ShardedGradScaler(growth_interval=400)` and uses it during backward and optimizer steps. However, `FSDPEngine.…

### #9509 — [[single_controller] fix: filter src_role_names before calling get_placement_groups in extract_pg_from_exist](https://github.com/verl-project/verl/pull/9509)
- **作者**: PatrickYang2007  **时间**: 2026-12-24 23:50 CST
- **摘要**: ### What does this PR do?  Addresses **`VA8`** in #9052.  In `verl/single_controller/ray/base.py`, `extract_pg_from_exist(resource_pools, src_role_names, resource_pool)` filters `role_name in src_role_names` **after** iterating `for pg in resource_pool.get_placement_groups()`. Because `RayResourcePo…

### #9508 — [[perf, worker, megatron, fsdp] feat: skip ignored tokens in fused LCE](https://github.com/verl-project/verl/pull/9508)
- **作者**: David553  **时间**: 2026-12-24 23:07 CST
- **摘要**: ### What does this PR do?  Supports skipping ignored target positions (`ignore_index=-100` by default — covering prompt tokens, multi-turn tool-observation tokens where `loss_mask == 0`, sample-end wrap positions, and static/SP/CP sequence-padding tokens) in the fused `linear_cross_entropy` (LCE) ke…

### #9507 — [fix(config): expose chunked top-k distillation options](https://github.com/verl-project/verl/pull/9507)
- **作者**: huapingzhang  **时间**: 2026-12-24 21:10 CST
- **摘要**: ## Summary  The FSDP top-k distillation implementation already supports long-context chunked student log-softmax through `DistillationLossConfig.use_chunked_topk` and `DistillationLossConfig.chunked_topk_chunk_size`, and CPU tests already cover the chunked path. However, `verl/trainer/config/distill…

### #9505 — [[megatron, perf, cfg, doc] feat: sparse response-only THD logits](https://github.com/verl-project/verl/pull/9505)
- **作者**: David553  **时间**: 2026-12-24 20:26 CST
- **摘要**: ### What does this PR do?  Adds an opt-in sparse LM-head projection mode (`response_only_logits: bool = False`) to `McoreEngineConfig` for Megatron's default unfused THD path (`use_fused_kernels=False`).  In long-context or multi-turn agentic RL (e.g., 32K–64K total context with 1K–4K assistant resp…

### #9504 — [[megatron, perf, cfg, doc] feat: per-step optimizer state offload](https://github.com/verl-project/verl/pull/9504)
- **作者**: David553  **时间**: 2026-12-24 20:26 CST
- **摘要**: ### What does this PR do?  Adds opt-in per-update optimizer state offloading (`optimizer_offload_step: bool = False`) to `McoreEngineConfig` / `MegatronEngine` so Megatron optimizer states (FP32 master weights and Adam `exp_avg` / `exp_avg_sq`) stay on CPU during forward and backward micro-batches a…

### #9503 — [[rollout, model] fix: support dynamic VLM RoPE and mm_token_type_ids](https://github.com/verl-project/verl/pull/9503)
- **作者**: David553  **时间**: 2026-12-24 20:26 CST
- **摘要**: ### What does this PR do?  Fixes two multimodal `get_rope_index` / 3D M-RoPE failures for Vision-Language Models (especially `trust_remote_code=True` checkpoints using custom `auto_map` processors and VLM processors whose `get_rope_index` requires `mm_token_type_ids`):  1. **Dynamic-module VLM `get_…
