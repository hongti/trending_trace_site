# verl-project/verl — 动态追踪

> 生成时间: 2026-12-28 15:16 CST

## AI 总结

以下是 **verl-project/verl** 仓库近期动态的中文摘要：

### 一、 Issue 动态
本期共报告了 2 个 Bug，均已有对应修复 PR：
1. **V1 PPO 响应掩码被覆盖 (#9590)**：在使用自定义 DataLoader 字段时，V1 PPO 可能会意外覆盖 agent 的响应掩码。
2. **自适应 KL 系数变负 (#9588)**：自适应奖励 KL 系数在特定计算下可能变为零或负数，导致 KL 惩罚失效或反向，甚至加剧模型偏离。

### 二、 Pull Request 动态
本期共有 10 个 PR，涵盖了关键 Bug 修复、新硬件/算法特性支持及性能优化：

**1. 重要 Bug 修复**
* **#9591**：修复上述 Issue #9590，防止 DataLoader 字段覆盖 V1 agent 轨迹输出。
* **#9589**：修复 Issue #9588，确保在 `n_steps` 较大时自适应 KL 系数保持为正数。
* **#9587**：修复了在使用数据并行进行离线生成时，GPU 资源过度分配的问题（如 TP=2, DP=2 时错误请求了 4-GPU 池）。
* **#9581**：修复 V1 更新中可能导致 GAE 目标写入错误轨迹的问题，改为对整个 PF-PPO 轨迹进行重采样。
* **#9586**：修复了零训练-推理偏差测试中 Pearson 相关系数 (PCC) 的精确度问题。
* **#9585**：调整 CI 配置，为 Megatron SGLang 端到端工作流使用 16-NPU Ascend A3 运行器。

**2. 新特性支持**
* **#9592**：新增 ROCm (gfx950) 硬件支持，提供在 ROCm 上运行 MXFP4 QAT 配方的示例（以 Qwen3-30B-A3B 为例）。
* **#9583**：新增 `trainer.enable_comm_suspend` 功能，在训练和 rollout 共用同一批 GPU 时，挂起空闲的 NCCL 通信器以释放显存。
* **#9582**：为 V1 `separate_async` 模式引入了可选的只读“影子弹性”基础架构，为未来的弹性调度 RFC 迈出第一步。

**3. 性能优化**
* **#9584**：优化 FSDPTurbo 性能，支持在分片后流式加载 DeepSeek V4 权重，同时保留了 CPU offload 及 LoRA 等现有路径。

### 三、 Release 动态
近期无新版本发布。

---

## 🐛 Issues

### #9590 — [[Bug] V1 PPO can overwrite the agent's response mask with a custom DataLoader field](https://github.com/verl-project/verl/issues/9590)
- **作者**: xxzy0529  **时间**: 2026-12-28 13:48 CST
- **标签**: bug
- **摘要**: ### System Info  - verl `0.11.0.dev` from [commit `a0e42ac`](https://github.com/verl-project/verl/commit/a0e42ac070b2ec4eca7dd378dc9b20a3b1f02af9) - Ubuntu 24.04.1 LTS, x86_64, Python 3.12.2, PyTorch 2.14.1+cpu, TensorDict 0.14.3 - Ray 2.55.1, TransferQueue 0.1.12 (SimpleStorage, two storage units),…

### #9588 — [[Bug] Adaptive reward KL coefficient can become negative and reverse the KL penalty](https://github.com/verl-project/verl/issues/9588)
- **作者**: ChangJX521  **时间**: 2026-12-28 11:43 CST
- **标签**: bug
- **摘要**: ### System Info  verl `8cbf2fe24c5eaf359170a88ca4c6ef715411b9d3`, macOS arm64, Python 3.12.16, PyTorch 2.14.1. Both checks ran on CPU with synthetic data.  ### Information  - [ ] The official example scripts - [x] My own modified scripts  ### Tasks  - [ ] An officially supported task in the `example…

## 🔀 Pull Requests

### #9592 — [[recipe, hardware, doc] feat: run the MXFP4 QAT recipe on ROCm, with a Qwen3-30B-A3B example for gfx950](https://github.com/verl-project/verl/pull/9592)
- **作者**: xiaohong42  **时间**: 2026-12-28 14:40 CST
- **摘要**: Depends on #9069; only the last three commits are new.  ### What does this PR do?  Adds ROCm support for the MXFP4 QAT recipe on gfx950. No changes to the verl runtime.  - Adapts the existing MXFP4 example, `run_qwen3_30b_a3b_megatron.sh`, to ROCm. - Adds a ROCm example, `run_qwen3_30b_a3b_megatron_…

### #9591 — [[trainer, rollout] fix: prevent dataloader fields from overwriting V1 agent trajectory outputs](https://github.com/verl-project/verl/pull/9591)
- **作者**: krishna-bairagi  **时间**: 2026-12-28 14:00 CST
- **摘要**: ### What does this PR do?  Fixes #9590.  In `AgentLoopWorkerTQ._agent_loop_postprocess()` (`verl/trainer/ppo/v1/agent_loop_tq.py`), `field = output.as_dict()` was followed by `field.update(kwargs)`. When a custom dataloader (`data.custom_dataloader`) yielded columns matching trajectory or trainer-ow…

### #9589 — [[algo] fix: keep adaptive KL coefficient positive for large n_steps](https://github.com/verl-project/verl/pull/9589)
- **作者**: prateekkumbar4546  **时间**: 2026-12-28 13:27 CST
- **摘要**: ### What does this PR do?  Fixes #9588. `AdaptiveKLController.update` could make the KL coefficient zero or negative in a single update when `n_steps` is large relative to `horizon`, which disables or reverses the KL penalty in the reward. This caps the effective step count at the horizon so one upd…

### #9587 — [[trainer, rollout] fix: prevent GPU over-allocation in offline generation with data parallelism](https://github.com/verl-project/verl/pull/9587)
- **作者**: ChangJX521  **时间**: 2026-12-28 11:07 CST
- **摘要**: ### What does this PR do?  Fix the replica count for offline generation with rollout data parallelism. On four GPUs with TP=2 and DP=2, the entry point currently requests two four-GPU pools. It should request one.  ### Checklist Before Starting  - [x] [Searched related PRs](https://github.com/verl-p…

### #9586 — [[easy][trainer] fix: exact PCC for zero training-inference mismatch](https://github.com/verl-project/verl/pull/9586)
- **作者**: Future-Outlier  **时间**: 2026-12-28 10:55 CST
- **摘要**: ### Why  When testing IsoExec[1] (a zero training inference mismatch project) with verl, we monitor the Pearson correlation coefficient (PCC) between rollout and training probabilities for the same sampled action tokens. We use the logprob mismatch count to verify exact agreement.  Even with zero mi…

### #9585 — [[ci, sglang] fix: use 16-NPU Ascend A3 runners for Megatron SGLang E2…](https://github.com/verl-project/verl/pull/9585)
- **作者**: fangweii1  **时间**: 2026-12-28 10:19 CST
- **摘要**: …E workflow  Switch e2e_ppo_trainer_megatron-deepseek_ascend and e2e_ppo_trainer_megatron-qwen3 from linux-aarch64-a3-800i-8 to linux-aarch64-a3-16 while keeping the 8-NPU workload (ASCEND_RT_VISIBLE_DEVICES=0..7, NUM_GPUS=8). This gives the all-offload Megatron + SGLang rollout + SGLang reward-mode…

### #9584 — [[fsdp_turbo] perf: stream DeepSeek V4 weights after sharding](https://github.com/verl-project/verl/pull/9584)
- **作者**: yyyy2000  **时间**: 2026-12-28 09:41 CST
- **摘要**: ### What does this PR do?  Build the model on meta and load local shards with the FSDPTurbo checkpoint adapter. Preserve CPU offload and the existing path for LoRA and frozen vocabularies. Set VERL_DSV4_STREAMING_LOAD=0 to use the previous loader.   ### Checklist Before Starting  - [ ] Search for si…

### #9583 — [[trainer, rollout] feat: suspend idle NCCL communicators on shared GPUs](https://github.com/verl-project/verl/pull/9583)
- **作者**: ji-huazhong  **时间**: 2026-12-28 09:23 CST
- **摘要**: ### What does this PR do?  When training and rollout take turns on the same GPUs, the idle engine still holds GPU memory in its NCCL communicators. This PR adds `trainer.enable_comm_suspend`, which defaults to `False`. At each phase boundary, the trainer can release the idle communicators' dynamic b…

### #9582 — [[trainer] feat: add shadow elasticity decisions for V1 separate_async](https://github.com/verl-project/verl/pull/9582)
- **作者**: LinQi0777  **时间**: 2026-12-28 08:40 CST
- **摘要**: ### What does this PR do?  Adds the opt-in, read-only elasticity foundation for [RFC #9268](https://github.com/verl-project/verl/issues/9268) Step 1 (PR 1a) on V1 `separate_async`, gated behind `trainer.v1.separate_async.elasticity.mode` (default: `"off"`). No resize controller or device movement is…

### #9581 — [[trainer, algo] fix: resample whole PF-PPO trajectories in V1 updates](https://github.com/verl-project/verl/pull/9581)
- **作者**: RichealYoung  **时间**: 2026-12-28 08:26 CST
- **摘要**: ### What does this PR do?  Refs #7956 (option B). V1 can write a sampled GAE target to another trajectory's key. Losses can remain finite. Thanks to the author of #7956 and #7957 for tracing this. #7957 rejects GAE + PF-PPO. The current PPO entry point selects V1 even with `trainer.use_v1=False`, so…
