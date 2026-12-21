# vllm-project/vllm — 动态追踪

> 生成时间: 2026-12-21 14:06 CST

## AI 总结

# vLLM 仓库近期动态摘要（2026-12-21）

## 🐛 Issue（2 条）

1. **#76129 [Feature] Multi-GPU FlashInfer autotune 缓存重复调优问题**
   - 在 TP/PP > 1 的多卡场景下，vLLM 仍使用旧的 per-rank autotune 文件路径，导致每次 serving flag 变更都会重新调优，效率低下，需改进为共享缓存机制。

2. **#76123 [Bug] Qwen4 工具调用流式输出异常**
   - 使用 `tool_choice="required"` + `stream=true` 时，工具调用被错误地以文本形式返回在 `content` 字段中（形如 `<tool_call>`），且 `finish_reason` 为 `"stop"` 而非 `"tool_calls"`，影响工具调用功能的正确性。
   - 环境信息：vLLM 0.35.0rc1.dev928（基于 main 分支，2026-12-14），torch 2.14.0+cu130，CUDA 13.0，flashinfer 0.7.6，xgrammar 0.2.9。

## 🔧 Pull Request（10 条）

### 重要功能修复
1. **#76128 [RL][Model Loader] 支持部分权重直接重载**
   - 允许 LoRA 训练器（如 TRL）在合并 adapter 后只发送变化的权重，而非冻结的 base 权重，避免被 completeness check 拒绝。优化 RL 训练流程的通信开销。

2. **#76130 [Multimodal Bugfix] Muse Glimmer 视频加载元数据丢失**
   - `MuseGlimmerProcessingInfo` 未覆写 `get_data_parser()`，继承的默认解析器会剥离视频 loader 元数据。修复后保留必要元数据。

3. **#76125 [MoE Bugfix] 修复空 batch 在 top-k gating 中的崩溃**
   - `topk_softmax` 和 `topk_sigmoid` 在 `num_tokens == 0` 时会失败，根因是共享 top-k CUDA launcher 计算 shared memory 时除零。修复后可正确处理空输入。

4. **#76122 [Bugfix] 堆叠 checkpoint 权重尺寸过大时告警**
   - 针对 fused merged-column 和 QKV loader，当 checkpoint tensor 大于目标 shard 时会静默截断，现改为告警提示，提升可调试性。

### ROCm MI300X MoE 性能优化（6 条）
本批集中为 **MI300X (gfx942)** 平台的多款 MoE 模型添加 Triton fused MoE kernel 优化配置（替代 ROCm 默认未调优参数）：

| PR | 模型 | 配置 |
|----|------|------|
| #76127 | MiniMax-M2（含 M2.1） | TP4 / FP8，E=256 N=384 |
| #76126 | Qwen3-Next-80B-A3B（Instruct/Thinking） | TP1 / bf16，E=512 N=512 |
| #76124 | Qwen3-Coder-480B-A35B | TP4 / FP8，E=160 N=640 |
| #76121 | GLM-4.5-Air | TP4 / bf16，E=128 N=352 |
| #76120 | Qwen3-235B-A22B（含 2507 Instruct/Thinking） | TP8 / bf16，E=128 |
| #76119 | Qwen3-30B-A3B（含 Qwen3-Coder-30B-A3B） | TP1 / bf16，E=128 N=768 |

这批配置针对不同 MoE 形状提供专用 Triton kernel 调优参数，显著提升 MI300X 上未启用 AITER 时的吞吐性能。

## 📦 Release
- **无新版本发布。**

## 📌 总结
本批动态核心集中在三个方面：**ROCm MI300X 平台的 MoE 性能优化**（6 个模型新增 fused MoE 配置，是数量最多的变更）、**RL/LoRA 训练流程优化**（部分权重重载）、以及若干**关键 Bug 修复**（空 batch 崩溃、Qwen4 工具调用流式异常、多卡 autotune 缓存效率等）。

---

## 🐛 Issues

### #76129 — [[Feature]: Multi-GPU FlashInfer autotune cache re-tunes for every serving flag change](https://github.com/vllm-project/vllm/issues/76129)
- **作者**: YiboZh  **时间**: 2026-12-21 13:56 CST
- **标签**: quantization
- **摘要**: ### 🚀 The feature, motivation and pitch  With TP or PP > 1, vLLM uses the legacy per-rank FlashInfer autotune file:  ``` <VLLM_CACHE_ROOT>/flashinfer_autotune_cache/<flashinfer ver>/<arch>/<hash>/autotune_configs_dp{dp}_rank{r}.json ```  `<hash>` comes from `flashinfer_autotune_cache_hash()`, which …

### #76123 — [[Bug]: Qwen4: `tool_choice="required"` + `stream=true` returns the tool call as `<tool_call>` text in `content` (no `tool_calls`, `finish_reason: "stop"`)](https://github.com/vllm-project/vllm/issues/76123)
- **作者**: disolutionsFL  **时间**: 2026-12-21 13:40 CST
- **标签**: tool-calling, qwen
- **摘要**: ## Your current environment  - vLLM `0.35.0rc1.dev928+g44d15cc43` (main @ `44d15cc`, 2026-12-14), built from source - torch `2.14.0+cu130`, CUDA 13.0, flashinfer-python `0.7.6.post1`, xgrammar `0.2.9`, llguidance `1.7.6`, transformers `5.27.1` - 3x NVIDIA GeForce RTX 5060 Ti 16 GB (SM120), driver 61…

## 🔀 Pull Requests

### #76130 — [[Bugfix][Multimodal] Keep video loader metadata in Muse Glimmer](https://github.com/vllm-project/vllm/pull/76130)
- **作者**: huangsiyuan0422  **时间**: 2026-12-21 14:05 CST
- **摘要**: Fixes #76073  ## Problem  `MuseGlimmerProcessingInfo` did not override `get_data_parser()`, so it inherited the default `MultiModalDataParser(video_needs_metadata=False)`. The parser stripped the loader's metadata, and `MuseGlimmerMultiModalProcessor._call_hf_processor()` always read `meta = {}` — s…

### #76128 — [[RL][Model Loader] Allow partial direct-reload weight updates](https://github.com/vllm-project/vllm/pull/76128)
- **作者**: aoshen02  **时间**: 2026-12-21 13:53 CST
- **标签**: documentation, ready
- **摘要**: ## Purpose  LoRA trainers that merge adapters on the trainer side (e.g. TRL) want to send only the weights LoRA changed, not the frozen base weights. Direct reload's completeness check rejects such an update, and even without the check, rerunning post-load processing on weights the update never rewr…

### #76127 — [[ROCm][Perf][MoE] Add fused_moe config for MiniMax-M2 TP4 (FP8) on MI300X](https://github.com/vllm-project/vllm/pull/76127)
- **作者**: kevinwang-gfx9  **时间**: 2026-12-21 13:47 CST
- **标签**: rocm, minimax
- **摘要**: ### Motivation  On MI300X (gfx942), MiniMax-M2 (and M2.1, same MoE shape) with block-FP8 weights at TP4 runs its routed experts through the Triton fused MoE kernel with E=256, N=384: with the ROCm defaults (`VLLM_ROCM_USE_AITER` unset) the FP8 MoE backend resolves to `TRITON`. vLLM has no MI300X con…

### #76126 — [[ROCm][Perf][MoE] Add fused_moe config for Qwen3-Next-80B-A3B (bf16) on MI300X](https://github.com/vllm-project/vllm/pull/76126)
- **作者**: kevinwang-gfx9  **时间**: 2026-12-21 13:45 CST
- **标签**: rocm, qwen
- **摘要**: ### Motivation  On MI300X (gfx942), Qwen3-Next-80B-A3B (Instruct and Thinking, same MoE shape) in bf16 at TP1 runs its routed experts through the Triton fused MoE kernel with E=512, N=512: with the ROCm defaults (`VLLM_ROCM_USE_AITER` unset) the unquantized MoE backend resolves to `TRITON`. vLLM has…

### #76125 — [[Bugfix][MoE] Handle empty batches in top-k gating](https://github.com/vllm-project/vllm/pull/76125)
- **作者**: PrathamRanka  **时间**: 2026-12-21 13:45 CST
- **标签**: bug
- **摘要**: ### Motivation  Fixes #76108.  Both `topk_softmax` and `topk_sigmoid` fail when called with an empty input batch (`num_tokens == 0`).  The root cause is that the shared top-k gating CUDA launcher calculates a zero-sized grid for empty batches and attempts to launch a CUDA kernel with invalid launch …

### #76124 — [[ROCm][Perf][MoE] Add fused_moe config for Qwen3-Coder-480B-A35B TP4 (FP8) on MI300X](https://github.com/vllm-project/vllm/pull/76124)
- **作者**: kevinwang-gfx9  **时间**: 2026-12-21 13:41 CST
- **标签**: rocm, qwen
- **摘要**: ### Motivation  On MI300X (gfx942), Qwen3-Coder-480B-A35B with block-FP8 weights at TP4 runs its routed experts through the Triton fused MoE kernel with E=160, N=640: with the ROCm defaults (`VLLM_ROCM_USE_AITER` unset) the FP8 MoE backend resolves to `TRITON`. vLLM has no MI300X config for this sha…

### #76122 — [[Bugfix] Warn on oversized stacked checkpoint weights](https://github.com/vllm-project/vllm/pull/76122)
- **作者**: mzgong1121  **时间**: 2026-12-21 13:40 CST
- **标签**: bug, ci/build, cohere
- **摘要**: ### Motivation  Addresses #74846 for the fused merged-column and QKV loaders. These paths derive the slice length from the destination shard and then call `narrow`, so an oversized checkpoint tensor loads successfully while silently discarding the excess rows. Exact-size and pre-sharded inputs must …

### #76121 — [[ROCm][Perf][MoE] Add fused_moe config for GLM-4.5-Air TP4 (bf16) on MI300X](https://github.com/vllm-project/vllm/pull/76121)
- **作者**: kevinwang-gfx9  **时间**: 2026-12-21 13:40 CST
- **标签**: rocm, glm
- **摘要**: ### Motivation  On MI300X (gfx942), GLM-4.5-Air in bf16 at TP4 runs its routed experts through the Triton fused MoE kernel with E=128, N=352: with the ROCm defaults (`VLLM_ROCM_USE_AITER` unset) the unquantized MoE backend resolves to `TRITON`. vLLM has no MI300X config for this shape, so every batc…

### #76120 — [[ROCm][Perf][MoE] Add fused_moe config for Qwen3-235B-A22B TP8 (bf16) on MI300X](https://github.com/vllm-project/vllm/pull/76120)
- **作者**: kevinwang-gfx9  **时间**: 2026-12-21 13:38 CST
- **标签**: rocm, qwen
- **摘要**: ### Motivation  On MI300X (gfx942), Qwen3-235B-A22B (and the 2507 Instruct / Thinking releases, same MoE shape) in bf16 at TP8 runs its routed experts through the Triton fused MoE kernel with E=128, N=192: with the ROCm defaults (`VLLM_ROCM_USE_AITER` unset) the unquantized MoE backend resolves to `…

### #76119 — [[ROCm][Perf][MoE] Add fused_moe config for Qwen3-30B-A3B (bf16) on MI300X](https://github.com/vllm-project/vllm/pull/76119)
- **作者**: kevinwang-gfx9  **时间**: 2026-12-21 13:37 CST
- **标签**: rocm, qwen
- **摘要**: ### Motivation  On MI300X (gfx942), Qwen3-30B-A3B (and Qwen3-Coder-30B-A3B, same MoE shape) in bf16 at TP1 runs its routed experts through the Triton fused MoE kernel with E=128, N=768: with the ROCm defaults (`VLLM_ROCM_USE_AITER` unset) the unquantized MoE backend resolves to `TRITON`. vLLM has an…
