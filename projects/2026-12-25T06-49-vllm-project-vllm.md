# vllm-project/vllm — 动态追踪

> 生成时间: 2026-12-25 14:49 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm** 近期动态的中文摘要：

### 📋 Issue 动态
- **#77752 [RFC]: 统一构建草稿模型配置**
  作者提出在投机解码（Speculative Decoding）场景下，应集中统一构建草稿模型的配置。目前各草稿加载器只是简单复制目标模型的 `VllmConfig` 并修补部分字段，缺乏统一规范来定义草稿应保留、重算或丢弃哪些内容。

### 🔧 Pull Request 动态
本次共有 10 个 PR，涵盖性能优化、Bug 修复及文档更新：

**1. 性能优化与重构**
- **#77760 [量化]**: 简化打包的 INT4 转换逻辑，并移除了对 CUDA 张量的强制依赖，使其能在 CPU 上运行。
- **#77756 [模型性能]**: 优化 FireRedASR2 模型，在每个注意力层中移除了两次不必要的编码器数据拷贝，提升运行效率。
- **#77753 [基准测试]**: 为 MoonEP 添加基准测试，测量推理时的 padding（填充）开销，并测试不均匀 EP（专家并行）输入的表现。

**2. Bug 修复**
- **#77757 [Rust 前端修复]**: 修复了 Rust 前端丢失聊天消息 `name` 属性的问题，该问题曾导致 FunctionGemma 和 Kimi K2 的模板请求返回 HTTP 400 错误。
- **#77755 [MiniMax-M3 修复]**: 修复了 MiniMax-M3 在流式输出中错误保留标记前缀的问题。
- **#77754 [投机解码修复]**: 修正 DFlash2 草稿 logits 缓存大小，使其匹配候选词汇表，解决了服务未修剪 logits 目标模型时的潜在问题。
- **#77758 [ROCm/KVConnector 修复]**: 在解码器端为 WRITE 接收操作添加超时机制，修复了死亡 prefiller 导致请求挂起及 KV 内存无法释放的问题。

**3. 文档更新**
- **#77759 [文档]**: 详细解释了 Model Runner V2 中 CUDA graph 的捕获与调度机制，理清了 `CompilationConfig.mode=NONE` 时的运行逻辑。
- **#77751 / #77750 [文档]**: 更新了分离式编码器指南，明确说明了在 E+PD 和 E+P+D 架构下，具体由哪个 worker 接收 embedding。

### 🚀 Release 动态
- 本次提供的数据中**未包含 Release 相关信息**。

---

## 🐛 Issues

### #77752 — [[RFC]: Build the draft model's config in one place](https://github.com/vllm-project/vllm/issues/77752)
- **作者**: novaleolin  **时间**: 2026-12-25 14:07 CST
- **标签**: RFC, speculative-decoding, quantization
- **摘要**: ### Motivation.  In speculative decoding, each draft loader copies the target's `VllmConfig` and patches a few fields. Nothing defines what a draft should keep, recompute or drop, so the same kinds of bug are fixed one loader at a time. Since Model Runner V2 became the default (2026-08-27), I count …

## 🔀 Pull Requests

### #77760 — [[Quantization] Simplify packed INT4 conversion and remove CUDA assumptions](https://github.com/vllm-project/vllm/pull/77760)
- **作者**: 38e9b0f8  **时间**: 2026-12-25 14:28 CST
- **标签**: nvidia, quantization
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  The W4A8 conversion helpers currently require CUDA tensors even though the underlying operations can run on CPU.  The packed INT4 conversion also processes each nibble individually, which can be simplified by flipping the high bit of each nibble with a …

### #77759 — [[Docs] Explain CUDA graph capture and dispatch in Model Runner V2](https://github.com/vllm-project/vllm/pull/77759)
- **作者**: ZJY0516  **时间**: 2026-12-25 14:24 CST
- **标签**: documentation, nvidia, mrv2
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  How can a model run with `CompilationConfig.mode=NONE` and still replay both full and piecewise CUDA graphs? The design guide describes nested compiler wrappers, which obscures how Model Runner V2 handles models such as Qwen3.5 on NVIDIA GPUs. The compi…

### #77758 — [[ROCm][KVConnector][MoRIIO] Time out WRITE receives on the decoder](https://github.com/vllm-project/vllm/pull/77758)
- **作者**: tjtanaa  **时间**: 2026-12-25 14:18 CST
- **标签**: documentation, rocm, needs-rebase, kv-connector, scheduler
- **摘要**: ### Motivation  Revives #58962 by @amirakb89, whose commits are kept in this branch. Fixes the request hang of #59114. The blocks of a dead prefiller stay allocated (see Details), so the KV usage part of that issue remains.  In MoRIIO WRITE mode the decoder allocates the KV blocks, the prefiller wri…

### #77757 — [[Bugfix][Rust Frontend] Pass the `name` of chat messages to chat templates](https://github.com/vllm-project/vllm/pull/77757)
- **作者**: shivang21007  **时间**: 2026-12-25 14:16 CST
- **标签**: bug, qwen, deepseek, gpt-oss, rust, kimi, glm, inkling
- **摘要**: ### Motivation  Fixes #77748.  The Rust frontend drops the `name` of every chat message. FunctionGemma's template requires it on tool results, so each request with one fails with HTTP 400. Kimi K2's template heads a tool result `tool` instead of the tool's name, and named users all become `user`.  C…

### #77756 — [[Perf][Model] FireRedASR2: drop two encoder copies per attention layer](https://github.com/vllm-project/vllm/pull/77756)
- **作者**: Bany-Zhao  **时间**: 2026-12-25 14:11 CST
- **标签**: multi-modality
- **摘要**: > Opening as a draft first; I will mark it ready for review in a few days.  ### Motivation  The FireRedASR2 Conformer encoder copies its attention scores twice per layer for values the layer does not need to materialize:  - `RelPosMultiHeadAttention._rel_shift` allocates an `(N, H, T, 1)` zero colum…

### #77755 — [[Bugfix][MiniMax-M3] Do not hold back a marker prefix inside streamed content](https://github.com/vllm-project/vllm/pull/77755)
- **作者**: huangsiyuan0422  **时间**: 2026-12-25 14:11 CST
- **标签**: bug, tool-calling, minimax
- **摘要**: Re-opens #77348 as a ready-for-review PR. The discussion so far, including the reporter's on-hardware check, is on that PR.  ---  ## Problem  With `--reasoning-parser minimax_m3 --tool-call-parser minimax_m3`, a streamed tool call is silently dropped when a delta boundary falls right after the `<` o…

### #77754 — [[Bugfix][Spec Decode] Size the DFlash2 draft logits cache to the candidate vocab](https://github.com/vllm-project/vllm/pull/77754)
- **作者**: huangsiyuan0422  **时间**: 2026-12-25 14:11 CST
- **标签**: bug, speculative-decoding, mrv2, dflash
- **摘要**: Re-opens #75414 as a ready-for-review PR. The review discussion and the approval from @devanshi-code18 are on that PR.  ---  ## Purpose  Fixes #75376. Serving a target whose logits are trimmed to an unpadded vocabulary with a DFlash2 speculator that declares the padded one (Inkling-2-Mini `200058` v…

### #77753 — [[Benchmark][MoonEP] Measure inference padding overhead and test uneven EP inputs](https://github.com/vllm-project/vllm/pull/77753)
- **作者**: likethe1stlove  **时间**: 2026-12-25 14:09 CST
- **标签**: performance
- **摘要**: ### Motivation  MoonEP pads inputs to a shared buffer capacity and then aligns each expert segment for grouped GEMM. During inference, EP ranks can have different token counts, so these two sources of extra work can vary independently.  This follows the [discussion in #52095](https://github.com/vllm…

### #77751 — [[Docs] Update the disaggregated encoder guide for E+PD and E+P+D](https://github.com/vllm-project/vllm/pull/77751)
- **作者**: gty111  **时间**: 2026-12-25 14:03 CST
- **标签**: documentation, kv-connector, mooncake
- **摘要**: ### Motivation  The [disaggregated encoder guide](https://docs.vllm.ai/en/latest/features/disagg_encoder/) explains how to launch examples but leaves readers to work out which worker receives embeddings and how to verify a remote read. The example README also describes eager execution and manual pre…

### #77750 — [[Docs] Update the disaggregated encoder guide for E+PD and E+P+D](https://github.com/vllm-project/vllm/pull/77750)
- **作者**: gty111  **时间**: 2026-12-25 13:59 CST
- **标签**: documentation, kv-connector, mooncake
- **摘要**: ### Motivation  The [disaggregated encoder guide](https://docs.vllm.ai/en/latest/features/disagg_encoder/) explains how to launch examples but leaves readers to work out which worker receives embeddings and how to verify a remote read. The example README also describes eager execution and manual pre…
