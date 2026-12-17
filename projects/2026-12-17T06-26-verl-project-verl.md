# verl-project/verl — 动态追踪

> 生成时间: 2026-12-17 14:26 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl** 近期动态的中文摘要：

### 📋 Issue 摘要
*   **#9321 [Question] Qwen4-35B-A3B GRPO 训练时间表咨询**
    开发者计划使用 Megatron（Actor 训练）和 vLLM（Rollout）对 Qwen4-35B-A3B 模型进行 GRPO 训练。虽然该模型已在某些列表中标记为支持，但相关 PR 尚未完全合并，因此询问具体的支持时间表。

---

### 🔧 Pull Request 摘要

**✨ 新特性与模型支持**
*   **#9324 支持在 Ascend 环境运行 MiniMax M3 VL RL**
    新增在昇腾硬件上，结合 VeOmni 训练与 vLLM Ascend rollout 支持 MiniMax M3 VL 模型的 GRPO 训练。
*   **#9323 支持 DeepSeek-V4.1 处理器及 VeOmni 配置**
    为 DeepSeek-V4.1 模型添加 tokenizer/processor 层支持，并打通 VeOmniEngine 的并行与内核选择配置。
*   **#9320 SGLang HTTP 引擎支持 Sticky Header 转发**
    在 SGLang 的 HTTP 适配器中新增了 `X-SMG-Routing-Key` 粘性路由头的转发支持，优化请求路由。

**🐛 Bug 修复**
*   **#9322 修复蒸馏损失计算崩溃问题**
    修复了在开启 rollout 重要性采样时，on-policy 蒸馏损失（`distillation_loss`）因嵌套权重未转换为 padded tensor 而导致的崩溃。
*   **#9318 修复 transformers 5 下 Qwen2-VL 系列权重导出问题**
    解决了在新版 transformers 5 环境下，Qwen2-VL / Qwen2.5-VL 使用 FSDP 导出时 checkpoint 名称映射错误的问题。
*   **#9317 修复 fp8/mxfp8 QAT 部分量化校验漏洞**
    完善了启动检查机制，拒绝在 fp8/mxfp8 QAT 模式下配置部分 rollout 量化，防止 fake-quant 范围不一致。
*   **#9316 修复 Linear 压缩目标下 Embedding 被误量化问题**
    修复了 `CompressedTensorsWeightQuantizer` 错误地将 `model.embed_tokens.weight` 纳入量化范围的问题。
*   **#9315 修复 CUDA 上 FP8_BLOCK 导出未对齐权重报错**
    解决了在 CUDA/NPU 上，形状非 128 倍数的权重导出至 FP8_BLOCK 时 TileLang 内核报错的问题。
*   **#9314 修复 Megatron Trainer M-RoPE 位置 ID 异常**
    通过签名受限方式将 `second_per_grid_ts` 转发给 `agent_loop` 并加入 Megatron 白名单，修复了 M-RoPE position ids 计算异常。

**🛠️ 维护与更新**
*   **#9319 升级 TPU GRPO 镜像依赖**
    将 TPU GRPO 镜像中的 `TORCHTITAN_COMMIT` 版本向前升级至最新的 main 分支提交。

---

### 🚀 Release 摘要
*   *近期无版本发布。* 

*(注：近期 verl 团队主要精力集中在修复训练精度与权重导出相关的边缘 Bug，以及推进对 DeepSeek-V4.1、MiniMax M3 VL 等前沿模型和昇腾硬件的支持。)*

---

## 🐛 Issues

### #9321 — [[Question] Timeline for Qwen4-35B-A3B GRPO with Megatron and vLLM](https://github.com/verl-project/verl/issues/9321)
- **作者**: DBMing  **时间**: 2026-12-17 10:15 CST
- **摘要**: Hi verl team,  I’m planning to run GRPO on Qwen4-35B-A3B with Megatron for actor training and vLLM for rollouts. I saw that Qwen4-35B-A3B is checked off in #8186, but the linked PRs (#8825 and #8583) appear to focus on VeOmni and FSDP.  Has the Megatron + vLLM combination been validated end to end f…

## 🔀 Pull Requests

### #9324 — [[veomni, rollout] feat: support MiniMax M3 VL RL on Ascend](https://github.com/verl-project/verl/pull/9324)
- **作者**: yeyeyeping  **时间**: 2026-12-17 12:38 CST
- **摘要**: ### What does this PR do?  Enable GRPO for MiniMax M3 VL with VeOmni training and vLLM Ascend rollout. The example uses R3 and full weight synchronization.  **Dependency:** VeOmni router replay is merged in ByteDance-Seed/VeOmni#1611. The full weight export hook in ByteDance-Seed/VeOmni#1612 is stil…

### #9323 — [[veomni, model] feat: support DeepSeek-V4.1 processor and VeOmni parallel/kernel config](https://github.com/verl-project/verl/pull/9323)
- **作者**: wuxibin89  **时间**: 2026-12-17 11:56 CST
- **摘要**: ### What does this PR do?  This draft PR adds DeepSeek-V4.1 support to `verl`'s tokenizer/processor layer and `VeOmniEngine` parallel & kernel-selection plumbing, paired with VeOmni draft PR [ByteDance-Seed/VeOmni#1627](https://github.com/ByteDance-Seed/VeOmni/pull/1627):  - Adds a backend-agnostic …

### #9322 — [[trainer, algo] fix: convert nested rollout_is_weights to padded tensor in distillation_loss](https://github.com/verl-project/verl/pull/9322)
- **作者**: wangyajundoc  **时间**: 2026-12-17 10:17 CST
- **摘要**: ### What does this PR do?  Fixes a crash in policy-gradient on-policy distillation (`distillation_loss` / `distillation_ppo_loss` with `use_policy_gradient=True`) when rollout importance sampling (`rollout_correction` / `rollout_is_weights`) is enabled on `NO_PADDING` (Nested Jagged Tensor) batches:…

### #9320 — [[rollout, sglang] feat: support sticky X-SMG-Routing-Key header in SGLang HTTP engine adapters](https://github.com/verl-project/verl/pull/9320)
- **作者**: weikaih04  **时间**: 2026-12-17 09:29 CST
- **摘要**: ### What does this PR do?  Adds optional sticky-routing header forwarding (`X-SMG-Routing-Key`) to `HttpServerEngineAdapter` and `AsyncHttpServerEngineAdapter` in `verl/workers/rollout/sglang/http_server_engine.py`:  - Adds optional `extra_headers: Optional[dict[str, str]] = None` to `_make_request`…

### #9319 — [[hardware, docker] chore: bump TorchTitan to ed6247aa in the TPU GRPO image](https://github.com/verl-project/verl/pull/9319)
- **作者**: wenjung2007  **时间**: 2026-12-17 04:01 CST
- **摘要**: ### What does this PR do?  Bumps `TORCHTITAN_COMMIT` in the TPU GRPO image (`examples/tpu/grpo/Dockerfile`) from `34a0d8b4` (11/25/2026) to torchtitan main at [`ed6247aa`](https://github.com/google-pytorch/torchtitan/commit/ed6247aa5fc4f02a52e242718572c50580084933) (12/16/2026, the merge of google-p…

### #9318 — [[fsdp, rollout] fix: send checkpoint names for Qwen2-VL / Qwen2.5-VL on transformers 5](https://github.com/verl-project/verl/pull/9318)
- **作者**: Rockyeast  **时间**: 2026-12-17 03:37 CST
- **摘要**: ### What does this PR do?  Fixes #9310. Every FSDP export path runs the state dict through `convert_weight_keys`, which maps in-memory names back to checkpoint names only through `model._checkpoint_conversion_mapping`. transformers 5 removed that attribute and moved the renames into `transformers.co…

### #9317 — [[megatron, rollout] fix: reject partial rollout quantization for fp8/mxfp8 QAT](https://github.com/verl-project/verl/pull/9317)
- **作者**: Rockyeast  **时间**: 2026-12-17 03:18 CST
- **摘要**: ### What does this PR do?  Fixes #9312. The `fp8` and `mxfp8` QAT modes fake-quantize every linear GEMM, dense and expert alike. The startup check compares only QAT modes, so a partial rollout config passes: - `linear: null, moe: FP8_BLOCK` exports attention and dense MLP layers in BF16; - `linear: …

### #9316 — [[rollout] fix: do not quantize embeddings for a Linear compressed-tensors target](https://github.com/verl-project/verl/pull/9316)
- **作者**: Rockyeast  **时间**: 2026-12-17 03:18 CST
- **摘要**: ### What does this PR do?  Fixes #9313. `CompressedTensorsWeightQuantizer._module_scheme` falls back to the `Linear`-targeted scheme for any 2D weight that is not ignored, so `model.embed_tokens.weight` is exported as FP8 plus `weight_scale`. In compressed-tensors, `Linear` means `nn.Linear` only, a…

### #9315 — [[rollout] fix: export unaligned FP8_BLOCK weights on the ceil grid on CUDA](https://github.com/verl-project/verl/pull/9315)
- **作者**: Rockyeast  **时间**: 2026-12-17 03:18 CST
- **摘要**: ### What does this PR do?  Fixes #9309. On CUDA/NPU, the FP8_BLOCK export sends every weight to the TileLang kernel `fp8_quant(weight, (128, 128))`, which raises for shapes that are not multiples of the block. Every MLA model hits this at the first weight sync (`kv_a_proj_with_mqa` has 576 rows), an…

### #9314 — [[rollout, megatron] fix: forward second_per_grid_ts to trainer M-RoPE position ids](https://github.com/verl-project/verl/pull/9314)
- **作者**: NingLee  **时间**: 2026-12-17 01:59 CST
- **摘要**: Fixes #9311.  ### What does this PR do?  Forward `second_per_grid_ts` through `agent_loop` in a signature-gated way, and whitelist it in the Megatron `model_forward` files, so trainer M-RoPE position ids receive the value.  ### Test  Tests added. Local environment has no torch, so CI to verify.
