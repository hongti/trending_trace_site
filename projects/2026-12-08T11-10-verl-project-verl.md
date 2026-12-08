# verl-project/verl — 动态追踪

> 生成时间: 2026-12-08 19:10 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl** 近期动态的中文摘要：

### Issue
本次更新周期内无公开的 Issue 动态。

### Pull Request (PR)
本期共有 10 个 PR 合入，主要围绕模型修复与性能优化、硬件后端适配（NVIDIA 与 Ascend）、新算法引入等方面，具体归纳如下：

**1. 模型修复与性能优化**
*   **Qwen3.5 专项修复与优化**：修复了 Qwen3.5/MoE 线性注意力层（`GatedDeltaNet`）未正确转发 packed `cu_seqlens` 的回归问题（#9118）；优化了 Qwen3.5 packed fallback 路径下的 `conv1d`，以单次 kernel 启动替代 Python 循环，大幅减少开销（#9112）。
*   **配置与工具链修复**：修复了 `actor` 和 `ref` 的 `use_torch_compile` 参数未能正确传递给 `fsdp_config` 的问题（#9111）；修复了 `Metric` 组件未按设计支持列表初始化的问题（#9116）。
*   **SGLang / Ray 兼容性修复**：修复了在开启 `RAY_EXPERIMENTAL_NOSET_CUDA_VISIBLE_DEVICES=1` 时，SGLang 无法正确遵循 Ray GPU 分配的问题（#9113）。

**2. 硬件与量化支持（重点新特性）**
*   **NVIDIA GPU**：新增 Marlin MXFP4 (W4A16) 权重 rollout 支持，可在 Hopper 与 Blackwell GPU 上通过 vLLM 直接重载（#9115）。
*   **华为 Ascend NPU**：新增基于 TileLang 的 FP4/FP8 QAT 量化后端（#9110）；支持 compressed-tensors MXFP8 rollout，覆盖线性层与 MoE 层，并支持从 Megatron actor 同步权重（#9109）。

**3. 算法与文档**
*   **新算法引入**：新增固定系数的 REPO-R 策略损失（基于论文附录 D.2），可使用当前策略的 log prob 重新缩放 token 优势（#9114）。
*   **文档回移**：将 Ascend 教程的修正内容回移至 `release/v0.10.0` 分支（#9117）。

### Release
本次更新周期内无新的版本发布。

---

## 🔀 Pull Requests

### #9118 — [[fsdp, model] fix: restore packed cu_seqlens forwarding for Qwen3.5 linear attention](https://github.com/verl-project/verl/pull/9118)
- **作者**: nono-Sang  **时间**: 2026-12-08 17:43 CST
- **摘要**: ### What does this PR do?  This PR fixes a regression where packed `cu_seqlens` and `cu_seqlens_cpu` are no longer forwarded into Qwen3.5 / Qwen3.5-MoE linear attention (`GatedDeltaNet`) layers during FSDP / FSDP2 / FSDP-Turbo remove-padding training, causing cross-sequence state leakage when multip…

### #9117 — [[doc] fix: backport Ascend tutorial corrections to v0.10.0](https://github.com/verl-project/verl/pull/9117)
- **作者**: renjunying2  **时间**: 2026-12-08 17:32 CST
- **摘要**: ## Changes  Backport #8998 and its follow-up #9099 to `release/v0.10.0`. The 47 changed files are the union of the two original PRs, all under `docs/ascend_tutorial/`. They cover the English and Chinese installation guides, configuration and profiling references, and training examples.  The release …

### #9116 — [[misc] fix: support list initialization in Metric](https://github.com/verl-project/verl/pull/9116)
- **作者**: nickhuuu  **时间**: 2026-12-08 16:51 CST
- **摘要**: ### What does this PR do?  Fixes `Metric.__init__` in `verl/utils/logger/metric.py` so that passing a `list` of numeric values works as documented and type-annotated (`Optional[Numeric | list[Numeric]]`).  Metric currently rejects a documented and type-annotated constructor input. Users initializing…

### #9115 — [[vllm, rollout, veomni, cfg, doc, ci] feat: support Marlin MXFP4 W4A16 rollout with direct reload on NVIDIA GPUs](https://github.com/verl-project/verl/pull/9115)
- **作者**: tongyx361  **时间**: 2026-12-08 16:42 CST
- **摘要**: ### What does this PR do?  Adds weight-only MXFP4 (`W4A16`: group-32 E2M1 routed-expert weights with E8M0 scales and 16-bit expert activations) rollout support on NVIDIA Hopper and Blackwell GPUs via vLLM's Marlin MoE kernel (`moe_backend="marlin"`) and `VLLM_RELOAD_MODE="direct"` in-place weight re…

### #9114 — [[algo, cfg, doc] feat: add fixed-coefficient REPO-R](https://github.com/verl-project/verl/pull/9114)
- **作者**: EazyReal  **时间**: 2026-12-08 16:34 CST
- **摘要**: ### What does this PR do?  Adds an opt-in, fixed-coefficient REPO-R policy loss from [Appendix D.2](https://arxiv.org/abs/2603.11682). It rescales token advantages using detached current-policy log probabilities, then delegates to the existing clipped PPO loss. The existing PPO path handles clipping…

### #9113 — [[rollout, sglang] fix: honor Ray GPU assignments with RAY_EXPERIMENTAL_NOSET_CUDA_VISIBLE_DEVICES](https://github.com/verl-project/verl/pull/9113)
- **作者**: qinyi810  **时间**: 2026-12-08 16:21 CST
- **摘要**: ### What does this PR do?  Fix SGLang replica startup when `RAY_EXPERIMENTAL_NOSET_CUDA_VISIBLE_DEVICES=1`. In the reported on-policy distillation (OPD) run, the teacher's Ray workers had GPU reservations, but the server received `CUDA_VISIBLE_DEVICES=''`. SGLang failed during scheduler startup, bef…

### #9112 — [[model, perf] feat: single-launch zero-separated conv1d for Qwen3.5 packed fallback](https://github.com/verl-project/verl/pull/9112)
- **作者**: hahavguoqu  **时间**: 2026-12-08 15:49 CST
- **摘要**: ### What does this PR do?  Optimizes `_packed_causal_conv1d_fallback` in `verl/workers/engine/fsdp/models/qwen3_5.py` by replacing the per-sequence Python `for`-loop (`O(N)` `conv1d` + `silu` launches per Gated DeltaNet layer) with a single-launch `conv1d` over zero-separated packed segments (`(kern…

### #9111 — [[cfg, fsdp] fix: propagate actor and ref use_torch_compile to fsdp_config](https://github.com/verl-project/verl/pull/9111)
- **作者**: hahavguoqu  **时间**: 2026-12-08 15:48 CST
- **摘要**: ### What does this PR do?  Propagates `actor_rollout_ref.actor.use_torch_compile` and `actor_rollout_ref.ref.use_torch_compile` to `fsdp_config.use_torch_compile` in `dp_actor.yaml` and `dp_ref.yaml`, consistent with sibling FSDP config fields (`entropy_from_logits_with_chunking`, `entropy_from_logi…

### #9110 — [[worker, hardware] feat: add Ascend NPU TileLang backends for FP4/FP8 QAT kernels](https://github.com/verl-project/verl/pull/9110)
- **作者**: wuxibin89  **时间**: 2026-12-08 15:47 CST
- **摘要**: ### What does this PR do?  Move QAT quantization kernels (`fp4`, `fp8`, `nvfp4`) under `verl/workers/qat/kernel/`, split `fp4.py` and `fp8.py` into device-agnostic dispatch layers paired with separate CUDA (`fp4_cuda.py`, `fp8_cuda.py`) and Ascend NPU (`fp4_asc.py`, `fp8_asc.py`) TileLang backends (…

### #9109 — [[rollout, hardware] feat: support compressed-tensors MXFP8 on Ascend](https://github.com/verl-project/verl/pull/9109)
- **作者**: kyle-zhangchi  **时间**: 2026-12-08 14:39 CST
- **摘要**: ### What does this PR do?  Enable compressed-tensors MXFP8 rollout for linear and MoE layers on Ascend, including weight synchronization from the Megatron actor. The rollout accepts the existing per-layer presets and JSON recipes via `config_file`.  ### Checklist Before Starting  - [x] Searched for …
