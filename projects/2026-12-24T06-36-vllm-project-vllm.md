# vllm-project/vllm — 动态追踪

> 生成时间: 2026-12-24 14:36 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm** 近期（2026年12月24日左右）动态的中文摘要：

### 🚨 Issue 动态
*   **#77408 [Bug][ROCm][DeepSeek-V4.1] 短提示词 Logits 坍缩问题**
    在 ROCm 平台上运行 DeepSeek-V4.1-Flash-1214 时，处理短提示词（如结尾为 `"...Hello! How can"`）会出现异常，导致下一个 Token 的预测分布坍缩为仅包含 BOS（Beginning of Sequence）的先验状态。

### 🔧 PR 动态
近期 PR 主要集中在**核心组件的 Bug 修复**、**新硬件/新模型的适配优化**以及**投机解码的性能与功能增强**。

**1. 重要 Bug 修复**
*   **ROCm DeepSeek-V4.1 短提示词修复 (#77409)**：针对上述 Issue，引入了可选的非 BOS 专家保护机制，修复短提示词的 Logit 坍缩问题。
*   **Kimi K3 FP8 竞争与性能修复 (#77413)**：修复了 FP8 索引器中 key-scale 的读取竞争问题，并加速了 KDA 扫描。
*   **B200 内核共享内存竞争修复 (#77412)**：修复了 mHC pre + RMSNorm 内核中间歇性发生的共享内存竞争问题。
*   **调度准入逻辑修复 (#77406)**：在使用投机解码时，如果预填充阶段已完成请求，则跳过准入过程中的解码步骤。
*   **KV 卸载限制修复 (#77407)**：修复了交接尾部存储未正确读取卸载 Token 限制的问题。
*   **量化配置修复 (#77414)**：修复了 GTE 编码器中单层 `ignore` 或 `targets` 配置未生效的问题。
*   **注意力块表溢出修复 (#77415)**：修复了 `StaticSinkAttentionBuilder` 中的块表切片溢出隐患。
*   **Rust 前端指标修复 (#77416)**：对于提前结束的请求，不再将其未到达的生命周期阶段记录为 0 秒延迟，避免污染指标。

**2. 新特性**
*   **投机解码自适应验证 (#77411)**：为投机解码引入了三态（Tree/Chain/Skip）自适应验证机制以及 DP（数据并行）模式共识。

**3. 性能优化**
*   **DFlash2 卷积向量化 (#77410)**：通过 2D 组加载广播机制对 DFlash2 分组卷积进行了向量化优化，提升了执行效率。

### 🚀 Release 动态
*   近期无新的版本发布信息。

---

## 🐛 Issues

### #77408 — [[Bug][ROCm][DeepSeek-V4.1] 1214 collapses short-prompt logits to the BOS-only prior](https://github.com/vllm-project/vllm/issues/77408)
- **作者**: smurthy024  **时间**: 2026-12-24 13:50 CST
- **标签**: rocm, deepseek
- **摘要**: # Issue draft (vllm-project/vllm)  Title: [Bug][ROCm][DeepSeek-V4.1] 1214 collapses short-prompt next-token logits to the BOS-only prior; opt-in non-BOS expert guard proposed  ## Summary  `deepseek-ai/DeepSeek-V4.1-Flash-1214` returns the document-start prior instead of the expected token for short …

## 🔀 Pull Requests

### #77416 — [[Bugfix][Rust Frontend] Skip latency metrics for phases a request never reached](https://github.com/vllm-project/vllm/pull/77416)
- **作者**: dev-jin  **时间**: 2026-12-24 14:30 CST
- **标签**: bug, rust
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  On the Rust frontend, a request that ends before reaching a lifecycle phase is still observed in that phase's latency histogram, as 0 s. A client that gives up while queued adds a 0 s sample to the queue, prefill, inference and decode time histograms, a…

### #77415 — [[Bugfix][Attention] Fix StaticSinkAttentionBuilder block table slice overflow](https://github.com/vllm-project/vllm/pull/77415)
- **作者**: AasheeshT  **时间**: 2026-12-24 14:26 CST
- **标签**: bug
- **摘要**: ### Motivation  Discovered while testing #75320; this is an independent pre-existing bug in `StaticSinkAttentionBuilder.build()` (`vllm/model_executor/layers/attention/static_sink_attention.py`).  `self.block_table_with_sink` allocates `self.max_num_blocks` request-block columns (`cdiv(max_model_len…

### #77414 — [[Bugfix][Quantization] Apply per-layer ignore and targets to GTE encoders](https://github.com/vllm-project/vllm/pull/77414)
- **作者**: LantaoJin  **时间**: 2026-12-24 14:21 CST
- **标签**: bug, quantization
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  A quantization config that names single layers of a GTE encoder, in `ignore` or in per-layer `targets`, is not applied: every layer is treated alike. A checkpoint that keeps some encoder layers unquantized then gets quantized layers built for them. Clas…

### #77413 — [[Bugfix][Perf][Kimi K3] Fix the FP8 indexer's key-scale race and speed up the KDA scans](https://github.com/vllm-project/vllm/pull/77413)
- **作者**: gau-nernst  **时间**: 2026-12-24 14:20 CST
- **标签**: bug, kimi
- **摘要**: ### Motivation  - FP8 indexer: the epilogue's scale read (generic proxy) is not ordered before the TMA load that refills the slot (async proxy). A late read gets a later tile's scale, so logits are off by a power of two. Reproducer in Details. - KDA scans: `ptxas` cannot prove that the warp is conve…

### #77412 — [[Bugfix][Kernel] Fix a shared-memory race in the mHC pre + RMSNorm kernel](https://github.com/vllm-project/vllm/pull/77412)
- **作者**: LucasWilkinson  **时间**: 2026-12-24 14:06 CST
- **标签**: bug
- **摘要**: ### Motivation  `(B200) mHC Kernels` fails intermittently in `test_deepseek_v41_mhc_overlap_preserves_outputs_on_replay`, seen on #71466 ([#112869](https://buildkite.com/vllm/ci/builds/112869)) and #74134 ([#112886](https://buildkite.com/vllm/ci/builds/112886)).  The kernel returns wrong values. In …

### #77411 — [[Feature][SpecDecode] Add tri-state Tree/Chain/Skip adaptive verification and DP mode consensus](https://github.com/vllm-project/vllm/pull/77411)
- **作者**: KeyanHu-git  **时间**: 2026-12-24 14:06 CST
- **标签**: documentation, speculative-decoding, torch.compile, qwen, nvidia, mrv2, dflash
- **摘要**: ### Motivation  **Draft / stacked on #73225 (`030588e39b`) — please review only the final incremental commit (`d7a429fe75`, 1 DCO-signed commit rebased onto `upstream/main = b9b5544285`, incremental Prod `+7,682/-1,188` · Tests `+4,001/-85` · Docs `+39/-18` across 37 files).**  Ancestor-closed tree …

### #77410 — [[Perf][Spec Decode] Vectorize DFlash2 grouped conv with 2D group-load broadcast](https://github.com/vllm-project/vllm/pull/77410)
- **作者**: JhihJian  **时间**: 2026-12-24 14:00 CST
- **标签**: qwen, dflash
- **摘要**: ### Motivation  In `vllm/model_executor/models/qwen3_dflash2.py`, `_dflash2_grouped_conv_kernel` maps 1D channel indices to group indices via `groups = channels // GROUP_SIZE` and issues element-wise indexed loads `tl.load(delta_row + groups)`.  On backends where repeated indexed loads degrade into …

### #77409 — [[Bugfix][ROCm][DeepSeek-V4.1] Opt-in non-BOS expert guard for 1214 short-prompt logit collapse](https://github.com/vllm-project/vllm/pull/77409)
- **作者**: smurthy024  **时间**: 2026-12-24 13:51 CST
- **标签**: bug, documentation, rocm, deepseek
- **摘要**: ## Purpose  `deepseek-ai/DeepSeek-V4.1-Flash-1214` collapses the next-token distribution to the BOS-only prior on short prompts: with the chat prefix ending in `"...Hello! How can"` the model returns `"\n"` (logprob -2.38) instead of `" I"` (0.000). The failing distribution is the distribution of a …

### #77407 — [[Bugfix][KV Offload] Apply the offload token limit to hand-off tails](https://github.com/vllm-project/vllm/pull/77407)
- **作者**: guan404ming  **时间**: 2026-12-24 13:48 CST
- **标签**: bug, kv-connector
- **摘要**: ### Motivation    - The hand-off tail store computes its own token window, unlike every other store trigger (#76227). - It reads `max_offload_tokens: 0` as no limit, so the tail is stored anyway. - A limit below the tail boundary fails an assert, which stops EngineCore (#52397, #61970).  ### Modific…

### #77406 — [[Bugfix][Core] Skip the decode step in admission when prefill ends the request](https://github.com/vllm-project/vllm/pull/77406)
- **作者**: rebel-jinhwan  **时间**: 2026-12-24 13:46 CST
- **标签**: bug, scheduler
- **摘要**: ### Motivation  With speculative decoding, full-sequence admission (`scheduler_reserve_full_isl`, on by default) counts the first decode step after the prefill: `1 + num_spec_tokens + num_lookahead_tokens` slots (#75724). A request whose prefill samples its last token (`max_tokens=1`, or a resumed r…
