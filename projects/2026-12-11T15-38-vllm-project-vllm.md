# vllm-project/vllm — 动态追踪

> 生成时间: 2026-12-11 23:38 CST

## AI 总结

以下是 **vllm-project/vllm** 仓库近期动态的中文摘要：

### 🐛 Issue 动态
近期共报告了 3 个显著的 Bug：
1. **Docker 镜像缺少 `python` 命令** (#73683)：在 `vllm/vllm-openai` 镜像中，由于通过 deadsnakes 安装的 Python 仅注册了 `python3`，导致 PATH 中找不到 `python` 命令。
2. **EAGLE3 辅助隐藏状态被覆盖** (#73679)：在 Transformers 后端下，Fused AllReduce + RMSNorm 操作会覆盖 EAGLE3 的辅助隐藏状态，导致 TP2 时接受率下降。
3. **xgrammar 无法生成多 Token 字符** (#73676)：使用 Tekken Mistral tokenizers 时，xgrammar 后端无法生成 emoji 或其他需要拆分为多个 token 的字符。

### 🔀 PR 动态
本期共有 10 个 PR，涵盖多个重要的 Bug 修复、性能优化和底层机制改进：

**重要 Bug 修复：**
- **#73685**：在 CUDA runtime 镜像中添加 `python -> python3` 的软链接，修复 Issue #73683。
- **#73681**：在 Transformers 后端捕获阶段保留 EAGLE3 辅助隐藏状态，防止被 Fused AllReduce + RMSNorm 覆盖。
- **#73677**：向 xgrammar 传递 Tekken tokens 的真实字节，修复无法生成 emoji 和多 token 字符的问题。
- **#73674**：修复 Cohere 系列模型（含 Cohere2 和 Compass）静默丢弃独立 `lm_head.weight` 权重的问题。
- **#73682**：修复了 CI 中 MegaMoE ReLU² 测试在 B200 环境下持续失败的问题。

**性能优化与新特性：**
- **#73675**：针对 Qwen4Exp 模型，在 SM89 TP4 环境下对 QSA prefill 进行分片，减少了跨 TP 组的重复计算与 KV 冗余。
- **#73678** (草稿)：将 decode-small-kernel-draft-fusion 集成到 ROCm 插件中，旨在提升 MI300X 上的解码性能。
- **#73673**：将 ROCm 平台的 KV cache 预留底线从 2 GiB 降低至 1 GiB，为模型腾出更多可用内存。

**核心与架构改进：**
- **#73684**：改进 Mamba 架构，在释放已完成的请求时刷新其 prompt 状态，优化 prefix caching 的状态管理。
- **#73680**：支持批量不变的 FlashInfer sparse MLA 和稳定的 DSA top-k，确保注意力计算中键值顺序的一致性。

### 🚀 Release 动态
本期提供的数据中未包含版本发布信息，暂无 Release 亮点归纳。

---

## 🐛 Issues

### #73683 — [[Bug]:`vllm/vllm-openai` image has no `python` on PATH (only `python3`)](https://github.com/vllm-project/vllm/issues/73683)
- **作者**: aakar-mutha  **时间**: 2026-12-11 23:29 CST
- **标签**: bug
- **摘要**: ### Your current environment  <details> <summary>The output of <code>python collect_env.py</code></summary>  ```text  Collecting environment information... ==============================         System Info ============================== OS                           : Ubuntu 24.04.4 LTS (x86_64) GCC…

### #73679 — [[Bug]: Fused AllReduce + RMSNorm overwrites EAGLE3 auxiliary hidden states on the Transformers backend](https://github.com/vllm-project/vllm/issues/73679)
- **作者**: ziruil-re  **时间**: 2026-12-11 23:20 CST
- **摘要**: ## Your current environment  - Image `vllm/vllm-openai:v0.35.0` (arm64 manifest `sha256:4f8ede6850009b356bbc25ef0844dbde8fe2583d2b754968ce9776eb4b16e55b`) - Two NVIDIA GB300 GPUs (SM103), driver `580.159.04` - PyTorch `2.14.0+cu132`, Transformers `5.25.1`, FlashInfer `0.7.6.post1` - `datasets==5.2.0…

### #73676 — [[Bug]: xgrammar can't generate emoji or other multi-token characters with Tekken Mistral tokenizers](https://github.com/vllm-project/vllm/issues/73676)
- **作者**: theblackoreo  **时间**: 2026-12-11 23:18 CST
- **标签**: structured-output, mistral
- **摘要**: ### Your current environment  vLLM main at `81444e5` (2026-12-11), xgrammar 0.2.9, mistral-common 1.13.1, Python 3.12. Reproduced on Linux x86 (CPU) and on an Apple M3 Pro (vLLM CPU backend). The bug is in how the xgrammar backend reads the Mistral vocabulary, so it doesn't depend on hardware.  ### …

## 🔀 Pull Requests

### #73685 — [[CI/Build] Add python -> python3 symlink to the CUDA runtime image](https://github.com/vllm-project/vllm/pull/73685)
- **作者**: aakar-mutha  **时间**: 2026-12-11 23:37 CST
- **摘要**: ### Motivation  Fixes #73683.  The CUDA runtime stage (`vllm-runtime-base` in `docker/Dockerfile`) installs Python from deadsnakes and registers only `python3` with `update-alternatives`. Nothing provides `python`, so the published `vllm/vllm-openai` image has no `python` on `PATH`. Tools that run `…

### #73684 — [[Core][Mamba] Refresh a finished request's prompt state on free](https://github.com/vllm-project/vllm/pull/73684)
- **作者**: tdoublep  **时间**: 2026-12-11 23:32 CST
- **标签**: kv-cache-manager
- **摘要**: ### Motivation  With prefix caching and the default sparse retention (`prefix_cache_retention_interval=0`), each Mamba group caches two states per turn: - the prompt-end state, during prefill; - the end-of-output state, when the request finishes.  The prompt-end state is freed as soon as decode move…

### #73682 — [[Bugfix][CI] Pass shared_spec to ErgoMegaMoEExperts in the MegaMoE ReLU² test](https://github.com/vllm-project/vllm/pull/73682)
- **作者**: stoivonen-amd  **时间**: 2026-12-11 23:28 CST
- **标签**: bug, ready
- **摘要**: ### Motivation  `tests/kernels/moe/test_deep_gemm_mega_moe.py::test_deep_gemm_mega_moe_relu2_post_expert_norm_matches_reference[True]` fails every time on main in the (B200) DeepSeek V4 Kernels job:  ``` TypeError: ErgoMegaMoEExperts.__init__() missing 1 required keyword-only argument: 'shared_spec'…

### #73681 — [[Bugfix][Transformers] Preserve EAGLE3 auxiliary hidden states](https://github.com/vllm-project/vllm/pull/73681)
- **作者**: ziruil-re  **时间**: 2026-12-11 23:23 CST
- **标签**: bug
- **摘要**: ### Motivation  Fixes #73679.  EAGLE3 acceptance drops at TP2 when a Transformers verifier hits the fused AllReduce + RMSNorm path. The output hook saves a reference to a layer activation. In the captured Llama FX graph, a later compiled subgraph uses the same storage for its residual input and writ…

### #73680 — [[Determinism] Support batch-invariant FlashInfer sparse MLA and stable DSA top-k](https://github.com/vllm-project/vllm/pull/73680)
- **作者**: ylwang0701  **时间**: 2026-12-11 23:20 CST
- **标签**: documentation, ci/build, nvidia, kimi, batch-invariance
- **摘要**: ### Motivation  Part of #70948 (row 2). On `main`, `VLLM_BATCH_INVARIANT=1` rejects `FLASHINFER_MLA_SPARSE` before the first token. A query needs the same keys in the same order and the same attention reduction in every batch. Top-k ties, racing remap tiles and the choice between dense prefill and s…

### #73678 — [[ROCm][Perf] Integrate iter-40-decode-small-kernel-draft-fusion into the plugin](https://github.com/vllm-project/vllm/pull/73678)
- **作者**: mpashkovskii  **时间**: 2026-12-11 23:19 CST
- **标签**: rocm, dflash, inkling
- **摘要**: > **Draft.** Ported from the thinkingmachines/Inkling-2-Mini uplift on MI300X (vllm `v0.34.0`) onto main `81444e56e` without a GPU run on main yet. It needs my review and a GPU run on main before it leaves draft.  ## Overview  iter-40-decode-small-kernel-draft-fusion in plugin form (references/integ…

### #73677 — [[Bugfix][Structured Output] Give xgrammar the real bytes of Tekken tokens](https://github.com/vllm-project/vllm/pull/73677)
- **作者**: theblackoreo  **时间**: 2026-12-11 23:19 CST
- **标签**: bug, structured-output, mistral
- **摘要**: ### Motivation  Fixes #73676.  With a Tekken Mistral tokenizer, the xgrammar backend can't generate characters that Tekken splits into several tokens (emoji, rare CJK characters). The backend builds its tokenizer info from `MistralTokenizer.vocab`, a list of strings, where the 1435 tokens of `tekken…

### #73675 — [[Perf][Qwen4Exp] Shard Qwen4Exp QSA prefill on SM89 TP4](https://github.com/vllm-project/vllm/pull/73675)
- **作者**: positive666  **时间**: 2026-12-11 23:16 CST
- **标签**: documentation, ci/build, qwen
- **摘要**: ### Motivation  Qwen4Exp repeats BF16 indexer scoring across the TP group and shares the same K/V on pairs of ranks with replicated KV heads. Sharding the prefill rows reduces both sources of duplicate work.  This Draft supersedes [#65606](https://github.com/vllm-project/vllm/pull/65606). It combine…

### #73674 — [[Bugfix][Model] Load untied LM head weights in Cohere models](https://github.com/vllm-project/vllm/pull/73674)
- **作者**: Thysrael  **时间**: 2026-12-11 23:13 CST
- **标签**: bug, speculative-decoding, cohere
- **摘要**: ### Motivation    `CohereForCausalLM` (`CohereForCausalLM` / `Cohere2ForCausalLM`), `Cohere2MoeForCausalLM`, and `CohereCompassForCausalLM` silently discard standalone `lm_head.weight` tensors from checkpoints when `tie_word_embeddings=False` (or when `ModelConfig.maybe_untie_word_embeddings` unties…

### #73673 — [[ROCm] Lower the extensible KV cache margin floor to 1 GiB](https://github.com/vllm-project/vllm/pull/73673)
- **作者**: djramic  **时间**: 2026-12-11 22:58 CST
- **标签**: rocm, ready
- **摘要**: ### Motivation  After #69471 ROCm still keeps a 2 GiB margin floor and a 1 GiB non-torch reserve for the extensible KV cache, twice what other platforms keep, because ROCr maps memory outside torch's allocator when a kernel is first used. On MI355X that memory is mapped before the cache is sized, so…
