# verl-project/verl — 动态追踪

> 生成时间: 2026-12-26 14:30 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl** 近期动态的中文摘要：

### 🐛 Issues 摘要
近期提交的 Issue 主要集中在模型合并、奖励计算及资源调度的 Bug 反馈：
*   **模型合并缺陷（2项）**：`legacy_model_merger.py` 脚本存在两个严重问题。一是将非 DTensor 的重复条目直接拼接，导致生成的张量体积膨胀为原大小的 `world_size` 倍（#9539）；二是导出 LoRA adapter 时硬编码了 `lora_alpha: 0`，导致导出的适配器实际失效（#9536）。
*   **奖励信息丢失/报错**：Agent 循环和奖励循环在处理奖励额外信息时，仅以首个样本的键为准。当不同样本的计算输出存在差异时，会引发 KeyError 或静默丢失部分键值（#9534）。
*   **Ray 资源调度问题**：`RayResourcePool.get_placement_groups` 在首次调用时返回的是未排序的 placement groups，而非节点 IP 排序后的缓存列表（#9532）。

### 🔧 Pull Requests 摘要
PR 活动主要围绕修复上述 Issue 以及提升性能、引入新特性展开：
*   **新特性**：
    *   **共享视觉编码器**（#9538）：为 VLM 强化学习引入了可选的共享视觉编码器流水线，带有去重存储和 vLLM ECConnector，适用于冻结视觉塔的场景，有效提升处理效率。
*   **重要修复**：
    *   **LoRA 与张量合并修复**：修复模型合并器中张量错误拼接的问题（#9540）；要求导出 LoRA 时必须传入 `--lora_alpha`，修复其失效问题（#9537）。
    *   **奖励键值合并修复**：将 reward extra-info 的键集合改为跨样本取并集，而非仅依赖首个样本（#9535）。
    *   **Ray 调度修复**：确保首次调用时也返回按节点排序的 placement groups（#9533）；减少了 Ray worker 组中主端口冲突的概率（#9528）。
    *   **MoE 与 Megatron 修复**：支持 veomni `moe_split` 中的 `n_routed_experts` 配置以对齐 `moe_merge` 逻辑（#9530）；修复 Megatron 引擎加载初始权重时未正确传递 `dist_checkpointing_prefix` 的问题（#9527）。
*   **性能优化与重构**：
    *   **Megatron 内存优化**（#9529）：在 score centering 期间限制采样的 log-prob 内存，防止内存溢出。
    *   **移除重试机制**（#9541）：精简并移除了此前 PR #8395 中引入的 weight-sync 失败重试机制代码。

### 🚀 Release 摘要
*   近期暂无新版发布。

---

## 🐛 Issues

### #9539 — [[Bug] legacy_model_merger concatenates replicated non-DTensor entries into world_size-times oversized tensors](https://github.com/verl-project/verl/issues/9539)
- **作者**: dingsheng758  **时间**: 2026-12-26 11:56 CST
- **摘要**: ### Summary  `FSDPModelMerger._load_and_merge_state_dicts` in `scripts/legacy_model_merger.py` concatenates every non-DTensor checkpoint entry with `torch.cat(dim=0)`:  ```python             else:                 state_dict[key] = torch.cat(state_dict[key], dim=0) ```  FSDP only wraps sharded parame…

### #9536 — [[Bug] legacy_model_merger writes lora_alpha: 0 into the exported LoRA adapter, silently making it a no-op](https://github.com/verl-project/verl/issues/9536)
- **作者**: dingsheng758  **时间**: 2026-12-26 11:40 CST
- **摘要**: ### Summary  `scripts/legacy_model_merger.py` (`save_lora_adapter`) writes a hardcoded `"lora_alpha": 0` into `adapter_config.json`:  ```python peft_dict = {     "r": lora_rank,     "lora_alpha": 0,  # lora_alpha is not set. An error should be raised to inform the user to set it manually.     "targe…

### #9534 — [[Bug] agent-loop/reward-loop reward extra-info columns are keyed off the first sample: KeyError with heterogeneous compute_score outputs, silent key loss otherwise](https://github.com/verl-project/verl/issues/9534)
- **作者**: dingsheng758  **时间**: 2026-12-26 11:32 CST
- **摘要**: ### Summary  The agent loop and the reward loop build the reward extra-info columns by keying off the **first sample's** `reward_extra_info` only:  ```python # verl/experimental/agent_loop/agent_loop.py (_postprocess) reward_extra_infos = [input.extra_fields.get("reward_extra_info", {}) for input in…

### #9532 — [[Bug] RayResourcePool.get_placement_groups returns node-unsorted placement groups on the first call](https://github.com/verl-project/verl/issues/9532)
- **作者**: dingsheng758  **时间**: 2026-12-26 11:14 CST
- **摘要**: ### Summary  `RayResourcePool.get_placement_groups` (verl/single_controller/ray/base.py) caches the node-IP-sorted placement groups but returns the raw creation-order list on its first call:  ```python def get_placement_groups(self, strategy="STRICT_PACK", name=None, device_name="cuda"):     if self…

## 🔀 Pull Requests

### #9541 — [[ckpt, vllm, doc] refactor: remove weight-sync retry machinery introduced in #8395](https://github.com/verl-project/verl/pull/9541)
- **作者**: jianjunzhong  **时间**: 2026-12-26 14:16 CST
- **摘要**: ### What does this PR do?  Removes the mid-sync failure-retry machinery introduced in #8395 across `ShardedP2PCheckpointEngine`, `CheckpointEngineManager`, and `BucketedWeightSender`/`BucketedWeightReceiver`, and simplifies rollout layout caching to be keyed by layout digest rather than departed `pe…

### #9540 — [[ckpt] fix: keep replicated non-DTensor entries single-copy in legacy_model_merger](https://github.com/verl-project/verl/pull/9540)
- **作者**: dingsheng758  **时间**: 2026-12-26 11:57 CST
- **摘要**: ### What does this PR do?  `FSDPModelMerger._load_and_merge_state_dicts` in `scripts/legacy_model_merger.py` concatenated every non-DTensor checkpoint entry with `torch.cat(dim=0)`. FSDP only wraps sharded parameters in DTensors; plain entries - model buffers such as `rotary_emb.inv_freq`, unwrapped…

### #9538 — [[rollout, fsdp, vllm, cfg, tests] feat: add shared vision encoder with deduplicated store and vLLM ECConnector](https://github.com/verl-project/verl/pull/9538)
- **作者**: SelfDLer  **时间**: 2026-12-26 11:55 CST
- **摘要**: ### What does this PR do?  Adds an opt-in **Shared Vision Encoder** pipeline (`actor_rollout_ref.model.shared_vision_encoder.enable=True`, default `False`) for VLM RL with frozen vision towers, eliminating redundant image decoding, preprocessing, vision-encoder forward passes, and duplicated `pixel_…

### #9537 — [[ckpt] fix: require --lora_alpha when legacy_model_merger exports a LoRA adapter](https://github.com/verl-project/verl/pull/9537)
- **作者**: dingsheng758  **时间**: 2026-12-26 11:41 CST
- **摘要**: ### What does this PR do?  `scripts/legacy_model_merger.py` (`save_lora_adapter`) wrote a hardcoded `"lora_alpha": 0` into `adapter_config.json`; its own inline comment says an error should be raised instead. PEFT scales the adapter delta by `lora_alpha / r`, so an adapter produced by this path cont…

### #9535 — [[rollout, reward] fix: union reward_extra_info keys across samples instead of using the first sample's keys](https://github.com/verl-project/verl/pull/9535)
- **作者**: dingsheng758  **时间**: 2026-12-26 11:33 CST
- **摘要**: ### What does this PR do?  The agent loop (`AgentLoopManager._postprocess`) and the reward loop (`RewardLoopManager.compute_rm_score`) built the reward extra-info columns by enumerating `reward_extra_infos[0].keys()` and indexing every sample with `info[key]`. Reward outputs can be heterogeneous acr…

### #9533 — [[ray, single_controller] fix: return the node-sorted cache from get_placement_groups](https://github.com/verl-project/verl/pull/9533)
- **作者**: dingsheng758  **时间**: 2026-12-26 11:14 CST
- **摘要**: ### What does this PR do?  `RayResourcePool.get_placement_groups` caches the node-IP-sorted placement groups in `self.pgs` but returns the raw creation-order list on its first call; every later call returns the sorted cache. Consumers of the return value therefore observe a different rank-to-node ma…

### #9530 — [[ckpt] fix: support n_routed_experts configs in veomni moe_split (reverse of moe_merge)](https://github.com/verl-project/verl/pull/9530)
- **作者**: dingsheng758  **时间**: 2026-12-26 10:55 CST
- **摘要**: ### What does this PR do?  `scripts/veomni/moe_split.py` reads only `config.num_experts`, while its docstring claims to be the reverse process of `moe_merge.py` — and `moe_merge.py` resolves the expert count from either `num_experts` (Qwen3-MoE) or `n_routed_experts` (DeepSeek). Running `moe_split` …

### #9529 — [[megatron, algo, perf] fix: bound sampled log-prob memory during score centering](https://github.com/verl-project/verl/pull/9529)
- **作者**: FrogEye22  **时间**: 2026-12-26 10:47 CST
- **摘要**: ### What does this PR do?  With per-sample temperatures, Megatron requires `use_fused_kernels=False`. In score centering, the non-fused path already normalizes the local vocabulary in chunks for the rollout head. It then clones the logits and invokes parallel cross entropy for a single sampled label…

### #9528 — [[ray] fix: reduce master port collisions in Ray worker groups](https://github.com/verl-project/verl/pull/9528)
- **作者**: Rain6ow  **时间**: 2026-12-26 10:41 CST
- **摘要**: ### What does this PR do?  Reduce the chance that the OS reassigns a probed master port before TCPStore starts (#3147). Only Ray worker groups that select their own endpoint opt in. **The probe releases its socket.** Another explicit bind can still win the race, and OS allocation retains the origina…

### #9527 — [[megatron, cfg, doc] fix: pass dist_checkpointing_prefix when loading initial weights](https://github.com/verl-project/verl/pull/9527)
- **作者**: BichengWang  **时间**: 2026-12-26 09:05 CST
- **摘要**: ### What does this PR do?  Makes the Megatron engine use `dist_checkpointing_prefix` again when it loads initial weights.  #4139 added this option for checkpoints whose keys carry a prefix, such as `module.` in NeMo 2. The engine refactor in #6067 removed the code that passed it on, but the option a…
