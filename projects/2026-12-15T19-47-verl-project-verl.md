# verl-project/verl — 动态追踪

> 生成时间: 2026-12-16 03:47 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl** 近期动态的中文摘要：

### 📋 Issue
- **#9278 FSDP 下非融合 actor log-probs 精度问题**
  作者报告，在关闭 flash-attn 交叉熵（如开启 `full_determinism`）且非 GPU 训练的场景下，温度为 1 时非融合 actor log-probs 仍保持 bf16 精度，可能导致数值精度问题。

### 🔧 Pull Request
近期共有 10 个 PR，主要涵盖 FSDP 精度修复、Rollout 机制优化与新算法支持，具体归纳如下：

**重要修复：**
- **FSDP 精度修复**：
  - **#9279** 修复上述 Issue #9278，在关闭 flash-attn 交叉熵时，将非融合 bf16 log-probs 的计算提升至 float32 精度。
  - **#9275** 修复温度缩放（temperature division）精度丢失问题，将非融合的温度除法保持在 float32 下计算，避免因转换为 bf16 导致的精度衰减（如 0.7 变成 0.699）。
- **MoE 权重同步修复**：
  - **#9276** 修复 delta 权重同步中，针对 Transformers 5 打包的 3D MoE 参数无法正确生成每个专家 HF 插槽的问题。
- **Rollout 协调与指标修复**：
  - **#9272** 修复 SGLang PD（预填充-解码）分离式部署中，暂停和恢复生成时各阶段请求协调不同步的问题。
  - **#9270** 修复并恢复 vLLM 原生投机解码指标（如 `spec_accept_rate`）向日志记录器的转发。

**新特性与性能优化：**
- **新算法支持**：
  - **#9269** 引入 **TRIAGE 策略损失**，作为一种可选的 PPO loss，专门用于缓解低精度 rollout 场景下的训练与推理不一致问题。
- **Rollout 功能增强**：
  - **#9277** 支持在 Agent 循环的每一轮（而非仅第一轮）报告 prefix-cache 命中情况。
  - **#9271** 在 VeOmni 引擎重载配置时保留 Qwen4 MoE FP32 logits，并在符合条件的 vLLM 构建版本上启用 R3。
  - **#9273** 支持 V1 AgentLoopWorkerTQ rollout 追踪在线按 worker 采样，并强化异步追踪的生命周期管理。
- **性能提升**：
  - **#9274** 通过按 FSDPModule 单元进行批量连续化处理与异步预取，加速 FSDP2 全权重导出性能。

### 🚀 Release
- 本次动态周期内无新版本发布。

---

## 🐛 Issues

### #9278 — [[fsdp] non-fused actor log-probs stay bf16 at temperature 1 when flash-attn's cross-entropy is off (e.g. full_determinism)](https://github.com/verl-project/verl/issues/9278)
- **作者**: devanshi-code18  **时间**: 2026-12-16 02:33 CST
- **摘要**: ### System Info  verl main 91b5caeb (code below). The repro runs verl's `logprobs_from_logits` on CPU: macOS arm64, PyTorch 2.14.1, Transformers 5.27.1. No GPU training run with this config.  ### Information  - [ ] The official example scripts - [x] My own modified scripts  ### Tasks  - [ ] An offic…

## 🔀 Pull Requests

### #9279 — [[fsdp] fix: compute non-fused bf16 log-probs in float32](https://github.com/verl-project/verl/pull/9279)
- **作者**: NingLee  **时间**: 2026-12-16 03:45 CST
- **摘要**: ### What does this PR do?  Fixes #9278.  When flash-attn's cross-entropy is off (e.g. `full_determinism` defaults `VERL_DISABLE_FLASH_ATTN_CE=1`) and no NPU kernel is used, `logprobs_from_logits` falls back to `logprobs_from_logits_v2`, whose non-float branch ran `F.log_softmax` directly on bf16 row…

### #9277 — [[rollout] feat: report prefix-cache hits for every turn of an agent loop](https://github.com/verl-project/verl/pull/9277)
- **作者**: nataliekung  **时间**: 2026-12-16 00:37 CST
- **摘要**: ### What does this PR do?  Reports prefix-cache hits for every turn of an agent loop, not just the first.  #7565 put the server's per-request `num_cached_tokens` into `TokenOutput.extra_fields`. `ToolAgentLoop._handle_generating_state` copies `extra_fields` only on the first generate call; later cal…

### #9276 — [[fsdp] fix: emit per-expert HF slots for packed MoE params in delta weight sync](https://github.com/verl-project/verl/pull/9276)
- **作者**: airbate  **时间**: 2026-12-16 00:04 CST
- **摘要**: Fixes #9257.  ### Root Cause `FSDPEngine._get_per_tensor_param` (seed/full sync) expands Transformers 5 packed 3-D MoE tensors (`*.mlp.experts.{gate_up_proj,down_proj}`) via `unfuse_moe_params`, whereas `FSDPEngine.get_per_tensor_param_shard` + `_hf_delta_entry` emitted the packed parameter names vi…

### #9275 — [[fsdp] fix: keep non-fused temperature division in float32 without full (N, V) copy](https://github.com/verl-project/verl/pull/9275)
- **作者**: airbate  **时间**: 2026-12-16 00:04 CST
- **摘要**: Fixes #9086.  ### Root Cause `_scale_logits_by_temperature` in `verl/workers/engine/fsdp/transformer_impl.py` cast fp32 `temperature` to `logits.dtype` (bf16: `0.7 -> 0.69921875`, `0.6 -> 0.6015625`) and divided in bf16 before feeding non-fused log-probs, entropy, Σπ², and logits processors, causing…

### #9274 — [[fsdp, perf] feat: batch FSDP2 full-weight export per FSDPModule unit with async prefetch](https://github.com/verl-project/verl/pull/9274)
- **作者**: WyattJia  **时间**: 2026-12-15 23:11 CST
- **摘要**: ### What does this PR do?  Accelerates FSDP2 full-tensor weight export in `FSDPEngine._get_per_tensor_param()` by batching contiguous `DTensor` local shards per owning `FSDPModule` unit with ping-pong pinned H2D staging and depth-1 async `all_gather_into_tensor` prefetch instead of issuing one block…

### #9273 — [[trainer, misc] feat: support V1 AgentLoopWorkerTQ rollout trace sampling and harden async trace lifecycle](https://github.com/verl-project/verl/pull/9273)
- **作者**: WyattJia  **时间**: 2026-12-15 23:10 CST
- **摘要**: ### What does this PR do?  Implements online per-worker rollout trace budget sampling (`max_samples_per_step_per_worker`) in V1 `AgentLoopWorkerTQ` (resolving `# TODO(wuxibin): add trace support`) and hardens `RolloutTraceConfig` / `rollout_trace_op` / `rollout_trace_attr` against partial init failu…

### #9272 — [[rollout, sglang] fix: coordinate prefill and decode pause/resume in SGLangPDReplica](https://github.com/verl-project/verl/pull/9272)
- **作者**: WyattJia  **时间**: 2026-12-15 23:09 CST
- **摘要**: ### What does this PR do?  Fixes `SGLangPDReplica.abort_all_requests()` and `SGLangPDReplica.resume_generation()` in prefill-decode (P/D) disaggregated rollout so pause/resume coordinates all prefill and decode server groups in safe dependency order instead of only targeting `self.servers[0]` (relat…

### #9271 — [[veomni, rollout] feat: preserve Qwen4 MoE FP32 logits and enable R3 on capable vLLM source builds](https://github.com/verl-project/verl/pull/9271)
- **作者**: JeffDamon  **时间**: 2026-12-15 21:40 CST
- **摘要**: ### What does this PR do?  Preserve the explicit Qwen4 MoE output projection dtype when the VeOmni engine reloads a local config. Allow an untagged vLLM build that exposes the routed-expert and auxiliary-output APIs to serve R3 rollouts. Check that completed nonempty generations actually return rout…

### #9270 — [[vllm, rollout, trainer] fix: forward native speculative decoding metrics to loggers](https://github.com/verl-project/verl/pull/9270)
- **作者**: ZiyiXu06  **时间**: 2026-12-15 21:15 CST
- **摘要**: ### What does this PR do?  Restore Trainer V1's `rollout/spec_accept_rate` and `rollout/spec_accept_length` for vLLM speculative decoding, including DSpark, using only changes in verl.  With native per-request statistics enabled, vLLM returns metrics on `CompletionOutput.spec_decode_metrics`. The cu…

### #9269 — [[algo, trainer, doc] feat: add TRIAGE policy loss for training–inference mismatch](https://github.com/verl-project/verl/pull/9269)
- **作者**: zhangyimi  **时间**: 2026-12-15 20:46 CST
- **摘要**: ### What does this PR do?  Adds [TRIAGE](https://arxiv.org/abs/2610.07043) as an opt-in PPO loss for training with low-precision rollouts. The default loss stays unchanged.  - **Gate** flags 64-token segments with negative advantage and a large mismatch. Within those segments it downweights tokens t…
