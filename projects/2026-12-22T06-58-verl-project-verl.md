# verl-project/verl — 动态追踪

> 生成时间: 2026-12-22 14:58 CST

## AI 总结

以下是 **verl-project/verl** 仓库近期动态的中文摘要：

### 📋 Issue 动态
近期 Issue 主要集中在训练稳定性、显存溢出（OOM）及特定训练参数支持上：
*   **参数支持请求 (#9421)**：用户请求在全参数 GRPO 训练 VLM 时，支持通过 `actor_rollout_ref.actor.freeze_vision_tower` 冻结视觉塔（Vision Tower）参数。
*   **检查点同步隐患 (#9420)**：暴露了 `delta_sharded` 模式下的一个严重隐患——当 rollout 端权重 apply 失败时，系统可能错误地将重试标记为已提交，导致生成模块使用过期权重继续运行。
*   **CUDA OOM Bug (#9412)**：报告了运行 Triton fused linear cross-entropy 内核后，CUDA 线程栈异常增长，导致后续 vLLM KV cache 唤醒时发生 OOM 崩溃。

### 🔨 Pull Request 动态
PR 活动主要围绕修复上述关键 Bug、提升异构硬件兼容性及内核性能优化：

*   **CUDA 栈增长与 OOM 修复**：
    *   **#9411 & #9416**：针对 Issue #9412 的根因修复。在唤醒 rollout KV cache 前恢复 CUDA 线程栈限制，并修复了 Triton linear cross-entropy 内核寄存器溢出导致的栈永久性膨胀问题。
    *   **#9413**：优化 TileLang 融合线性交叉熵内核，在 LoRA 训练场景下跳过被冻结的输入梯度计算，避免冗余开销。
*   **昇腾 长文本支持**：
    *   **#9410 & #9415**：为 Ascend (910) 硬件引入了 100万 token 超长上下文训练支持，涉及 Qwen3.5 MoE + GDN 模型，并将核心修复从 v0.10.0 分支移植到当前主干。
*   **Rollout 与权重加载修复**：
    *   **#9419 (vLLM)**：修复了 vLLM 逐层重载时 IPC bucket 权重被提前释放/复用的问题。
    *   **#9417 (TRTLLM)**：暴露了 partial-loading RPC，并修复了 KV-cache resume 逻辑，防止在不需要时误释放缓存引擎。
*   **其他改进**：
    *   **#9414**：新特性集成 IsoExec。
    *   **#9409**：修复 GDPO 启动器因缺失 `rlla.py` 文件而报错的问题，恢复 example-local RLLA scorer。
    *   **#9418**：临时测试 PR，用于验证 TPU CI 工作流能否在提交 PR 时正确触发（标记为 DO NOT MERGE）。

### 🚀 Release 动态
*   本次提供的动态列表中未包含明确的 Release 发布信息。
*(注：从 Issue #9421 与 PR #9410 中可推断，当前项目正在维护 `release/v0.10.0` 版本线，主干分支正积极吸纳该版本的修复与新特性。)*

---

## 🐛 Issues

### #9421 — [support for parameter: actor_rollout_ref.actor.freeze_vision_tower](https://github.com/verl-project/verl/issues/9421)
- **作者**: Sting-Scorpion  **时间**: 2026-12-22 14:43 CST
- **摘要**: I am using verl 0.10.0, training vlm with full-paramteres. I want to use GRPO training the model with its vit part freezing. I read the tutorial document, it said the parameter "actor_rollout_ref.actor.freeze_vision_tower" is used for "Whether to freeze the vision tower (multimodal model)." But I di…

### #9420 — [[ckpt] delta_sharded can mark a retry as committed and resume generation with stale weights after a failed apply](https://github.com/verl-project/verl/issues/9420)
- **作者**: AdaAibaby  **时间**: 2026-12-22 14:22 CST
- **摘要**: ### What went wrong?  With `delta_sharded` and the default `verify_every=0`, a rollout-side apply failure can leave the trainer's delta snapshot ahead of the rollout. The manager [tells the caller to run `update_weights` again](https://github.com/verl-project/verl/blob/eb5e6920883b9936ad2eaacc03b95f…

### #9412 — [[Bug] CUDA thread stack growth after Triton fused linear cross-entropy can cause OOM on vLLM KV cache wake-up](https://github.com/verl-project/verl/issues/9412)
- **作者**: Tongzh-SEU  **时间**: 2026-12-22 01:13 CST
- **摘要**: ### System Info  | Component | Version | |---|---| | verl | `531dd74` (upstream kernel), `adf9a92` (cleanup tested in [PR #9411](https://github.com/verl-project/verl/pull/9411)) | | GPU | NVIDIA GeForce RTX 5090 D v2, 24 GB | | Driver / CUDA / cuda-bindings | 580.196.07 / 12.8 / 12.9.4 | | PyTorch /…

## 🔀 Pull Requests

### #9419 — [[vllm, rollout] fix: preserve IPC bucket weights during layerwise reload](https://github.com/verl-project/verl/pull/9419)
- **作者**: AdaAibaby  **时间**: 2026-12-22 12:37 CST
- **摘要**: ### What does this PR do?  Fixes #9371. vLLM's layerwise loader may replay an earlier shard after the sender has already reused its bucket. Keep those shards alive independently of the bucket without adding a copy to direct reloads.  Thanks to the reporter of #9371 for identifying the regression and…

### #9418 — [[ci, hardware] test: verify TPU CI triggers on PR (DO NOT MERGE)](https://github.com/verl-project/verl/pull/9418)
- **作者**: jialei777  **时间**: 2026-12-22 12:34 CST
- **摘要**: ### What does this PR do?  Temporary **DO NOT MERGE** test PR to verify that the per-PR TPU CI workflows (`tpu_unit_tests`, `e2e_sft_llm_tpu`, `e2e_v1_separate_async_tpu`) added in #8617 trigger and pass on a pull request.  - Makes a no-op comment edit in `tests/special_tpu/run_tpu_unit_tests.sh` so…

### #9417 — [[rollout, trtllm] fix: expose partial-loading RPC and gate KV-cache resume](https://github.com/verl-project/verl/pull/9417)
- **作者**: he-yufeng  **时间**: 2026-12-22 11:26 CST
- **摘要**: ### What does this PR do?  Addresses V43 and V44 in #9052.  `TRTLLMHttpServer.resume_kv_cache()` now returns early when `free_cache_engine` is false, matching `release_kv_cache()`. When both `free_cache_engine` and `enable_sleep_mode` are false, `release_kv_cache()` is a no-op while `resume_kv_cache…

### #9416 — [[training_utils, perf] fix: prevent CUDA stack growth from Triton linear cross-entropy register spilling](https://github.com/verl-project/verl/pull/9416)
- **作者**: wuxibin89  **时间**: 2026-12-22 10:47 CST
- **摘要**: ### What does this PR do?  Fixes the root cause of [#9412](https://github.com/verl-project/verl/issues/9412), where running the Triton fused `linear_cross_entropy` kernels permanently expanded the CUDA driver's per-thread stack (`CU_LIMIT_STACK_SIZE`) from `1,024 B` to `16,560 B` (pinning several Gi…

### #9415 — [[rollout, worker, hardware] fix: support 1M long-context runs on Ascend](https://github.com/verl-project/verl/pull/9415)
- **作者**: nuerxiati  **时间**: 2026-12-22 10:23 CST
- **摘要**: ### What does this PR do?  Ports the substantive 1M long-context Ascend fixes from the `release/v0.10.0` port (#9410) to current `main`, **without NPU memory-snapshot instrumentation**, MindSpeed `fix_router` support, or v0.10.0-only workarounds.  ### Checklist Before Starting  - [x] Search for simi…

### #9414 — [feat: integrate IsoExec](https://github.com/verl-project/verl/pull/9414)
- **作者**: JiangJiaWei1103  **时间**: 2026-12-22 07:12 CST
- **摘要**: ## Motivation  As titled.

### #9413 — [[training_utils, perf] fix: skip frozen input gradients in TileLang linear cross entropy](https://github.com/verl-project/verl/pull/9413)
- **作者**: dogeONE-bit  **时间**: 2026-12-22 01:29 CST
- **摘要**: ### What does this PR do?  TileLang fused linear cross entropy currently computes both matrix gradients on every backward call. When LoRA targets only decoder layers, autograd discards the full LM-head weight gradient. A frozen backbone has the symmetric problem. This patch skips each unused allocat…

### #9411 — [[worker, rollout] fix: restore CUDA stack limit before rollout KV cache wake-up](https://github.com/verl-project/verl/pull/9411)
- **作者**: Tongzh-SEU  **时间**: 2026-12-22 01:12 CST
- **摘要**: ### What does this PR do?  Restore the CUDA context's initial per-thread stack limit before waking the rollout KV cache. Training kernels can grow the stack allocation outside PyTorch's caching allocator. On an RTX 5090 D v2, 3,872 MiB remained unavailable even after synchronization and `empty_cache…

### #9410 — [fix(npu): opt-in 1M long-context Ascend training support (v0.10.0)](https://github.com/verl-project/verl/pull/9410)
- **作者**: nuerxiati  **时间**: 2026-12-21 22:55 CST
- **摘要**: ## Summary  Adds minimal opt-in support for 1M-token long-context training on Ascend (910) with a Qwen3.5 MoE + GDN model on the `release/v0.10.0` baseline. These are the changes needed for a 1M-token sample to get through the Megatron training step without OOM/NaN on an 8-node job.  ### Changes  1.…

### #9409 — [[reward, recipe] fix: restore the example-local RLLA scorer for GDPO](https://github.com/verl-project/verl/pull/9409)
- **作者**: Gavin-Meng  **时间**: 2026-12-21 21:30 CST
- **摘要**: ### What does this PR do?  This addresses the GDPO launcher in #9070. After #8978, `run_qwen3_8b_fsdp.sh` points to a missing `rlla.py`. Loading the configured scorer on `1e6d688` raises `FileNotFoundError` before scoring a single sample.  ### Checklist Before Starting  - [x] Searched open PRs for […
