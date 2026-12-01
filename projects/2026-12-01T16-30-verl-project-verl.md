# verl-project/verl — 动态追踪

> 生成时间: 2026-12-02 00:30 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl** 最近动态的中文摘要：

### 📋 Issue
* **#8945 [RFC] 移除 BSHD 及非融合内核代码路径**
  * 作者: wuxibin89
  * **摘要**: 提出废弃并移除 BSHD 和非融合内核的代码路径。这是对之前 PR #8926 和 #8944 的后续跟进，旨在精简底层代码结构。

### 🔧 Pull Request (PR)
#### 🚀 重要变更与新特性
* **#8944 [BREAKING] 默认启用 `use_remove_padding` 和 `use_dynamic_bsz`**
  * **重大变更**：为 `actor`、`ref` 和 `critic` 默认启用移除填充和动态批次大小功能，提升训练效率。
* **#8951 增加 Step5-VL Ascend GRPO 训练支持**
  * **新特性**：结合 FSDPTurbo 和 vLLM-Ascend，在 Ascend NPU 上实现了端到端的 Step5 多模态 GRPO 训练支持。
* **#8942 为 `compute_policy_loss_vanilla` 添加 `metrics_as_tensors` 选项**
  * **算法增强**：在 PPO 核心算法中新增选项，开启后可将相关指标以张量格式返回计算。

#### ⚡ 性能优化
* **#8952 消除 `TransferQueue` 中冗余的控制器 RPC 调用**
  * 优化 `tqbridge` 逻辑，去除了多余的元数据 RPC 调用和跨线程事件循环跳转，提升传输性能。
* **#8946 避免 V1 bypass 模式下 `old_log_probs` 的冗余拷贝**
  * 在 V1 PPO trainer 的 bypass 模式中，消除了 `rollout_log_probs` 到 `old_log_probs` 的冗余获取-重命名-放置往返过程。

#### 🏗️ CI 与文档维护
* **#8948 & #8947 Ascend CI 流程优化**：在 Ascend 镜像中预装 `torchaudio` CPU 版并增加音调变换冒烟测试；同时基于夜间测试覆盖率为 Ascend PR 智能推荐运行工作流。
* **#8950 & #8943 文档更新**：更新 RL-Insight 0.4.0 集成指南（包含硬件监视器说明）；修正 Checkpoint 基准测试文档中的 Ascend 硬件产品名称（Atlas A3）。
* **#8949**：V4 a5 相关更新（无详细描述）。

### 📦 Release
* 近期暂无 Release 发布。

---

## 🐛 Issues

### #8945 — [[RFC] Drop BSHD and non fused kernel code path](https://github.com/verl-project/verl/issues/8945)
- **作者**: wuxibin89  **时间**: 2026-12-01 15:41 CST
- **摘要**: Follow-up https://github.com/verl-project/verl/pull/8926 and https://github.com/verl-project/verl/pull/8944

## 🔀 Pull Requests

### #8952 — [[utils, tests] perf: deduplicate TransferQueue controller RPCs in tqbridge](https://github.com/verl-project/verl/pull/8952)
- **作者**: VikingDeng  **时间**: 2026-12-01 22:11 CST
- **摘要**: ### What does this PR do?  Eliminates redundant `TransferQueue` controller metadata RPCs and cross-thread event-loop hops in `tqbridge` (`verl/utils/transferqueue_utils.py`) when bridging `KVBatchMeta` inputs and outputs.  Refs verl-project/verl-omni#713 (TransferQueue V1 optimization line; companio…

### #8951 — [[fsdp, model, rollout, hardware] feat: add Step5-VL Ascend GRPO support with FSDPTurbo and vLLM-Ascend](https://github.com/verl-project/verl/pull/8951)
- **作者**: SelfDLer  **时间**: 2026-12-01 21:57 CST
- **摘要**: ### What does this PR do?  Add end-to-end **Step5** multimodal GRPO training support on **Ascend NPU** with **FSDPTurbo** (aligned with `Ascend/FSDPTurbo` PR `#391`) and **vLLM-Ascend**, including:  - Step5 multimodal inputs, FSDPTurbo actor integration (nested FP32 norms, packed TND, R3 router repl…

### #8950 — [[doc] chore: update RL-Insight integration guide for 0.4.0](https://github.com/verl-project/verl/pull/8950)
- **作者**: confused666  **时间**: 2026-12-01 20:52 CST
- **摘要**: ### What does this PR do?  Updates `docs/advance/rl_insight.md` to align the verl integration guide with RL-Insight 0.4.0:  - Document the built-in hardware monitor and both ways to enable it: `+trainer.rl_insight.hardware.enable=True` in the verl command, or a `hardware` section in the YAML pointed…

### #8949 — [V4 a5](https://github.com/verl-project/verl/pull/8949)
- **作者**: yyyy2000  **时间**: 2026-12-01 20:01 CST
- **摘要**: ### What does this PR do?  > Add **concise** overview of what this PR aims to achieve or accomplish. Reference related GitHub issues and PRs that help with the review.  ### Checklist Before Starting  - [ ] Search for similar PRs. Paste at least one query link here: ... - [ ] Format the PR title as `…

### #8948 — [[ci, hardware] feat: preinstall torchaudio CPU build in Ascend images + pitch-shift smoke test](https://github.com/verl-project/verl/pull/8948)
- **作者**: jackon-creator  **时间**: 2026-12-01 16:52 CST
- **摘要**: ### What does this PR do?  Preinstalls the CPU build of torchaudio in every actively published Ascend image and adds a `torchaudio_ascend` workflow with a pitch-shift smoke test for it.  The image ships torch/torch_npu but no torchaudio, and installing a CUDA-linked torchaudio build drags in `libtor…

### #8947 — [[ci] feat: recommend Ascend PR workflows from nightly coverage](https://github.com/verl-project/verl/pull/8947)
- **作者**: lxb007981  **时间**: 2026-12-01 15:59 CST
- **摘要**: ### What does this PR do?  Collect per-workflow coverage from Ascend CI and publish a map with its source snapshot. For each PR, combine coverage recommendations with the existing path filters and run each selected workflow once.  Limit nightly coverage collection and PR recommendations to three wor…

### #8946 — [[trainer, worker, tests] perf: avoid redundant TransferQueue old_log_probs copy in V1 bypass mode](https://github.com/verl-project/verl/pull/8946)
- **作者**: VikingDeng  **时间**: 2026-12-01 15:58 CST
- **摘要**: ### What does this PR do?  Eliminates the redundant `TransferQueue` get-rename-put round-trip of `rollout_log_probs` -> `old_log_probs` in the V1 PPO trainer when `algorithm.rollout_correction.bypass_mode=True`.  Refs verl-project/verl-omni#713 (item 1: `verl` bypass mode get `rollout_log_probs` -> …

### #8944 — [[BREAKING][cfg, worker, trainer, doc] feat: enable use_remove_padding and use_dynamic_bsz by default](https://github.com/verl-project/verl/pull/8944)
- **作者**: wuxibin89  **时间**: 2026-12-01 15:34 CST
- **摘要**: ### What does this PR do?  This breaking change enables `use_remove_padding` and `use_dynamic_bsz` by default for `actor`, `ref`, and `critic` (as well as `rollout.log_prob_use_dynamic_bsz`, which is asserted to match `actor.use_dynamic_bsz`) across `verl/trainer/config/ppo_trainer.yaml`, component …

### #8943 — [[doc] fix: use Atlas A3 product name in checkpoint benchmark](https://github.com/verl-project/verl/pull/8943)
- **作者**: likaizheng666-sketch  **时间**: 2026-12-01 15:05 CST
- **摘要**: ### What does this PR do?  Use `Atlas A3 training products` for the Ascend test setup and both Ascend result rows in the checkpoint engine benchmark, following the terminology from #8606. The setup ties 64 GB of HBM per NPU to the tested configuration, and the result rows describe the 2 × 16 NPU lay…

### #8942 — [[algo] feat: add metrics_as_tensors option to compute_policy_loss_vanilla](https://github.com/verl-project/verl/pull/8942)
- **作者**: wenjung2007  **时间**: 2026-12-01 14:31 CST
- **摘要**: ### What does this PR do?  Adds an optional `metrics_as_tensors: bool = False` argument to `compute_policy_loss_vanilla` in `verl/trainer/ppo/core_algos.py`. When `metrics_as_tensors=True`, `actor/pg_clipfrac`, `actor/ppo_kl`, and `actor/pg_clipfrac_lower` are returned as detached 0-D `torch.Tensor`…
