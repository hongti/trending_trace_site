# verl-project/verl — 动态追踪

> 生成时间: 2026-12-20 13:31 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl** 近期动态的中文摘要：

### 📋 Issue 动态
近期主要暴露了两个影响训练与推理的回归/性能问题：
*   **#9374 [FSDP 性能退化]**：在关闭 flash-attn 交叉熵时，`logprobs_from_logits_v2` 处理 2D 去 padding logits 会逐 token 循环，导致训练批次速度减慢约 1.55 倍。
*   **#9371 [vLLM 权重同步 Bug]**：在 vLLM 分层重载时，Unmerged-LoRA 基础权重同步会加载被覆盖的桶数据，导致 rollout 与 actor 的 log-prob 出现严重偏差（此问题由 #8780 引入的回归导致）。

### 🔧 PR 动态
PR 活动主要围绕修复上述 Issue、优化性能以及引入新特性展开：

**✨ 新特性与架构升级**
*   **#9368 [远程 Rollout 服务]**：引入独立的远程 vLLM rollout 服务及两阶段 `vllm_remote_delta` checkpoint 引擎，增强部署灵活性。
*   **#9370 [昇腾 NPU 支持]**：新增在华为昇腾 NPU 上使用 Ascend IPC 进行协同部署权重同步的功能。

**🐛 重要 Bug 修复**
*   **#9375 [修复性能退化]**：针对 Issue #9374，将逐 token 循环改为按行分块处理，修复了 `logprobs_from_logits_v2` 的性能瓶颈。
*   **#9372 [修复权重覆盖]**：针对 Issue #9371，在执行 `load_weights` 前，将分桶的 base weights 从复用的 IPC 缓冲区中复制出来，避免数据被覆盖。
*   **#9373 [Checkpoint 修复]**：修复 FSDP2 checkpoint 可能因特定参数排序而截断权重的问题，改为从分片 DTensors 推断 checkpoint mesh。
*   **#9376 [MoE 参数同步修复]**：修复 FSDP 权重同步时打包的 3D MoE 专家参数问题，将其正确展开为每个专家对应的 HF 插槽。
*   **#9377 [序列并行切片修复]**：修复 `slice_input_tensor` 中的 rank 获取逻辑，并调整 3D MRoPE `position_ids` 沿 `dim=-1` 切片。
*   **#9369 [配置校验修复]**：修复评估采样时错误读取训练温度的问题，防止非正温度引发异常。

**🚀 性能与内存优化**
*   **#9379 [内存优化]**：在 eager 模式下限制 chunked entropy 保存的激活值大小，避免 float32 转换和概率张量堆积导致内存溢出。
*   **#9378 [交叉熵重构]**：重构通用 TileLang 交叉熵，优化大词表（如 15 万+）下多标签查询的索引扫描效率。

### 🚀 Release 动态
近期无新版本发布信息。

---

## 🐛 Issues

### #9374 — [[fsdp] logprobs_from_logits_v2 loops once per token on 2-D remove-padding logits (about 1.55x slower train_batch when flash-attn CE is off)](https://github.com/verl-project/verl/issues/9374)
- **作者**: tongping  **时间**: 2026-12-20 03:11 CST
- **摘要**: ### System Info  The loop quoted below is on verl main `f46cf8c` (2026-12-18). We measured with the parent commit of #6699 (`bb3d9b43`), where `logprobs_from_logits_v2` and the FSDP engine's remove-padding call to `logprobs_from_logits` have the same per-row loop and 2-D input. Runtime: torch 2.9.1+…

### #9371 — [[vllm, rollout] Unmerged-LoRA base sync loads overwritten bucket data under vLLM layerwise reload (Qwen3-4B at default 2048 MB: rollout/actor log-prob diff 0.76 mean, 48.8 max); regression from #8780](https://github.com/verl-project/verl/issues/9371)
- **作者**: zhenwen-liang  **时间**: 2026-12-19 19:48 CST
- **摘要**: <!-- bug-report.yml fields: System Info / Information / Tasks / Reproduction / Expected behavior. Sections below map onto them. -->  ### System Info verl `f46cf8c2` (main, 2026-12-18), vLLM 0.35.0 (pinned), torch 2.14.0+cu130, transformers 5.24.1, peft 0.19.1, ray 2.55.1; 2× H100 80GB, FSDP actor + …

## 🔀 Pull Requests

### #9379 — [[fsdp, training_utils] fix: bound saved activations in eager chunked entropy](https://github.com/verl-project/verl/pull/9379)
- **作者**: dogeONE-bit  **时间**: 2026-12-20 12:45 CST
- **摘要**: ### What does this PR do?  The optional chunked entropy helper keeps float32 casts and probabilities from all chunks until backward. In eager mode, save the input and one float32 log-partition per row, then recompute probabilities a chunk at a time. The input and its gradient still scale with tokens…

### #9378 — [[perf, worker, tests] refactor: index multi-label queries in generic TileLang cross entropy](https://github.com/verl-project/verl/pull/9378)
- **作者**: dogeONE-bit  **时间**: 2026-12-20 12:13 CST
- **摘要**: ### What does this PR do?  For score centering, an actor can request one action and 128 candidate log probabilities per token. At a vocabulary size of 151,936, the generic TileLang CUDA path scans each row's queries across 1,187 vocabulary tiles per pass. This patch indexes the queries once and reus…

### #9377 — [fix(fsdp): use explicit group rank in `slice_input_tensor` and slice 3D MRoPE `position_ids` along `dim=-1`](https://github.com/verl-project/verl/pull/9377)
- **作者**: ApacheWang  **时间**: 2026-12-20 11:36 CST
- **摘要**: ## Summary Two fixes in `verl/workers/engine/fsdp/utils/ulysses.py`: 1. **`slice_input_tensor`**: `sp_world_size` used `dist.get_world_size(group)`, while `sp_rank` called `get_ulysses_sequence_parallel_rank()` (ignoring an explicitly passed `group`). Changed to `dist.get_rank(group)` so rank and wo…

### #9376 — [[fsdp] fix: emit per-expert HF slots for packed MoE params in delta weight sync](https://github.com/verl-project/verl/pull/9376)
- **作者**: Manitchahar  **时间**: 2026-12-20 06:15 CST
- **摘要**: ### What does this PR do?  Fixes #9257.  Expands Transformers 5 packed 3-D MoE expert parameters (`*.mlp.experts.gate_up_proj` and `*.mlp.experts.down_proj`) into per-expert HF slots in FSDP's sharded delta weight sync path (`FSDPEngine.get_per_tensor_param_shard` + `FSDPEngine._hf_delta_entry`), ma…

### #9375 — [[fsdp] fix: chunk logprobs_from_logits_v2 rows instead of looping per token](https://github.com/verl-project/verl/pull/9375)
- **作者**: NingLee  **时间**: 2026-12-20 03:46 CST
- **摘要**: Fixes #9374. Flatten the leading dimensions and process bounded chunks of rows (about 32 MiB of float32 log_softmax output per chunk), preserving the row-wise numerics for both the bf16 log_softmax path and the fp32/fp64 logsumexp path. Empty-row inputs now return an empty tensor instead of failing …

### #9373 — [[ckpt, fsdp] fix: infer the checkpoint mesh from sharded DTensors](https://github.com/verl-project/verl/pull/9373)
- **作者**: yanqiyang62  **时间**: 2026-12-19 22:24 CST
- **摘要**: ### What does this PR do?  An FSDP2 checkpoint can start with a replicated buffer or an unwrapped parameter. If that key sorts first, the merger can read just rank 0 and save truncated weights. The export appears to succeed, but the model fails to reload.  Select the mesh from a DTensor with a `Shar…

### #9372 — [[vllm, rollout] fix: copy bucketed base weights out of the reused IPC buffer before load_weights](https://github.com/verl-project/verl/pull/9372)
- **作者**: zhenwen-liang  **时间**: 2026-12-19 19:49 CST
- **摘要**: ### What does this PR do?  Fixes #9371. This is a regression from #8780.  `BucketedWeightReceiver` hands `on_bucket_received` zero-copy views of a single IPC buffer, and the sender refills that buffer with the next bucket after the ack. The base-weight branch of `vLLMColocateWorkerExtension.update_w…

### #9370 — [[ckpt, vllm, hardware] feat: use Ascend IPC for colocated weight sync on NPU](https://github.com/verl-project/verl/pull/9370)
- **作者**: lxb007981  **时间**: 2026-12-19 18:28 CST
- **摘要**: ### What does this PR do?  Resolve vllm_ipc to npu_ipc when PyTorch exposes torch.npu. Load vLLM plugins and build the Ascend trainer init info with packed transfer enabled by default.  ### Checklist Before Starting  - [x] Search for similar PRs. Paste at least one query link here: ... - [x] Format …

### #9369 — [[cfg, trainer] fix: validate the temperature used for evaluation sampling](https://github.com/verl-project/verl/pull/9369)
- **作者**: yanqiyang62  **时间**: 2026-12-19 18:01 CST
- **摘要**: ### What does this PR do?  Validation sampling uses `actor_rollout_ref.rollout.val_kwargs.temperature`, but the configuration check was reading the training temperature. This allowed a non-positive validation temperature through when the training temperature was positive. The same check could reject…

### #9368 — [[3/4][ckpt, rollout, vllm] feat: add standalone remote rollout service and vllm_remote_delta engine](https://github.com/verl-project/verl/pull/9368)
- **作者**: aoshen02  **时间**: 2026-12-19 17:29 CST
- **摘要**: ### What does this PR do?  Introduce the standalone remote vLLM rollout server (`verl.workers.rollout.vllm.remote_rollout_service`) and the two-stage `vllm_remote_delta` checkpoint engine (`RemoteDeltaCheckpointEngine`), enabling cross-cluster asynchronous RL weight synchronization where patch encod…
