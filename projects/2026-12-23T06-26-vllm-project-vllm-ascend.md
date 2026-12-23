# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-12-23 14:26 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm-ascend** 近期动态的简洁摘要：

### ⚙️ Pull Request (PR) 动态
近期 PR 主要集中在**性能优化**、**Bug 修复**及**底层算子/测试增强**，具体归纳如下：

*   **性能优化**
    *   **DeepSeek-V4.1**：为大批次非旋转 prefill 复用 HBM Engram 门控（#27896），并在短序列 decoder replay 中采用低延迟 MegaMoE（#27895）。
    *   **Qwen 系列**：为 BF16 Qwen3 注意力机制融合 QK RMSNorm 与 RoPE，减少冗余计算（#27903）；Qwen4Exp 复用 LightningIndexer block IDs 以优化 Union GBSA prefill（#27902）。
    *   **MoE 内核**：在 Atlas A2 上新增 pure-AIV 且免 permute 的 W4A8 MoE 内核，显著缓解小批量 decode 时的计算瓶颈（#27899）。
*   **Bug 修复**
    *   **Triton 算子**：修复 Ascend 平台部分未覆盖算子中 `softplus` 负尾下溢的精度问题（#27900）。
    *   **Worker 初始化**：在加载 NPU 模型权重前冻结启动堆，修复了设备初始化期间因 GC 引发的内存问题（#27898）。
*   **新特性**
    *   **HiSparse**：支持在配置并置 AscendStore 时跨 TP ranks 共享 Host pool，优化内存使用（#27897）。
*   **测试与 CI**
    *   新增单节点 A5 每日夜间测试，覆盖 Mistral Large 4 MXFP4 的精度与流式吞吐性能（#27901）。
    *   在 PR 流程中引入 `fast-track` 和 `first-time-contributor` 标签，以提升代码审查效率和新人引导体验（#27904）。

### ⚠️ Issue 动态
*   本次提供的数据中未包含近期 Issue 的相关动态。

### 🚀 Release 动态
*   本次提供的数据中未包含近期 Release 发布信息。

---

## 🔀 Pull Requests

### #27904 — [[CI] Add fast-track and first-time-contributor labels for PR triage](https://github.com/vllm-project/vllm-ascend/pull/27904)
- **作者**: MrZ20  **时间**: 2026-12-23 14:23 CST
- **标签**: documentation, ci/build
- **摘要**: ### What this PR does / why we need it?  Related to #27366.  Maintainers can use two labels to find contributors who need guidance and PRs ready for a first or follow-up review.  - `first-time-contributor` is applied when GitHub identifies a first-time contributor at PR creation, including drafts. T…

### #27903 — [[Performance][Model] Fuse QK RMSNorm and RoPE for BF16 Qwen3 attention](https://github.com/vllm-project/vllm-ascend/pull/27903)
- **作者**: Bounty-hunter  **时间**: 2026-12-23 14:16 CST
- **标签**: module:tests, module:ops
- **摘要**: ### What this PR does / why we need it?  On Qwen3-0.6B, a 4,096-token prompt still runs two RMSNorm operations and a separate RoPE per layer with default compilation and `fuse_qknorm_rope` enabled. This patch calls the existing device adaptor's fused split, Q/K normalization and rotary operation fro…

### #27902 — [[Performance][Qwen4Exp] Reuse LightningIndexer block IDs for Union GBSA prefill](https://github.com/vllm-project/vllm-ascend/pull/27902)
- **作者**: Dean11879  **时间**: 2026-12-23 14:12 CST
- **标签**: module:tests, module:ops
- **摘要**: ### What this PR does / why we need it?  Qwen4Exp used to pack 512 block IDs and three residual token positions into each row, then slice off the last three columns and copy the IDs into a contiguous tensor for `union_sparse_gen`. Union already derives tail visibility from the sequence lengths.  For…

### #27901 — [[Test] Add single-node A5 nightly accuracy and performance coverage for Mistral Large 4 MXFP4](https://github.com/vllm-project/vllm-ascend/pull/27901)
- **作者**: tgrhn  **时间**: 2026-12-23 13:34 CST
- **标签**: module:tests
- **摘要**: ## Purpose  Add a single-node A5 nightly case for Mistral Large 4 MXFP4 (TP8, EP, FULL_DECODE_ONLY). One deployment runs AIME 2026 accuracy and a streaming GSM8K throughput smoke benchmark (32 requests, batch 8, 128 output tokens).  ## Validation  The nightly matrix resolver selected the new case. Y…

### #27900 — [[BugFix][Triton] Fix softplus negative-tail underflow across uncovered Ascend operators](https://github.com/vllm-project/vllm-ascend/pull/27900)
- **作者**: zabr1314  **时间**: 2026-12-23 13:30 CST
- **标签**: documentation, module:tests, module:ops
- **摘要**: Refs #27461  ### What this PR does / why we need it?  In Ascend Triton operators that evaluate `softplus(x, beta) = (1/beta) * log(1 + exp(beta * x))` via naive `tl.log(1.0 + tl.exp(bx))`, FP32 rounds `1.0 + exp(bx)` to `1.0` for `bx <= -16.6355` (and overshoots by up to 2× just above that cliff), c…

### #27899 — [[Performance][MoE][A2] Add pure-AIV permute-free small-M W4A8 MoE kernels](https://github.com/vllm-project/vllm-ascend/pull/27899)
- **作者**: Thymos2027  **时间**: 2026-12-23 13:08 CST
- **标签**: module:tests, module:ops
- **摘要**: ### What this PR does / why we need it  On Atlas A2 (`Ascend 910B4-1`), small-batch (`T = 1..4`) decode of W4A8 MoE models (e.g. `Qwen4-35B-A3B`, `E=256, top_k=8, K=2048, N_inter=512`) hits a severe Cube launch/tiling latency floor on the standard MoE pipeline (`MoeInitRoutingV3` + `GroupedMatmulSwi…

### #27898 — [[BugFix][Worker] Freeze the startup heap before loading NPU model weights](https://github.com/vllm-project/vllm-ascend/pull/27898)
- **作者**: MingjieXu2026  **时间**: 2026-12-23 12:28 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Refs #27660 (GC freeze only). The KV cache binding fix is tracked separately in #27761.  `NPUWorker` collected garbage during device initialization but first froze the heap after warmup. This left startup objects in the set scanned by cyclic GC during weight …

### #27897 — [[Feature][HiSparse] Share the Host pool across TP ranks with colocated AscendStore](https://github.com/vllm-project/vllm-ascend/pull/27897)
- **作者**: Esir98  **时间**: 2026-12-23 12:27 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  With colocated HiSparse and AscendStore, TP ranks can hold identical copies of the MLA Host Source. This PR lets Core share one Host pool per eligible TP group when the HiSparse child explicitly selects `transfer_backend=memfabric` and AscendStore uses MemCac…

### #27896 — [[Performance][DeepSeek-V4.1] Reuse the HBM Engram gate for large unrotated prefill batches](https://github.com/vllm-project/vllm-ascend/pull/27896)
- **作者**: zyz111222  **时间**: 2026-12-23 12:23 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Part of #27894.  The HBM Engram gate already serves the packed lookup path. For plain head-sharded FP8 HBM tables, build its derived weight once after loading the model and reuse it for contiguous BF16 batches of at least 8192 tokens with four 5120-wide branc…

### #27895 — [[Performance][DeepSeek-V4.1] Use low latency MegaMoE for short bounded decoder replay](https://github.com/vllm-project/vllm-ascend/pull/27895)
- **作者**: zyz111222  **时间**: 2026-12-23 12:11 CST
- **标签**: module:tests, module:ops
- **摘要**: ### What this PR does / why we need it?  Part of #27894.  A KV producer with an 8192-token prefill budget can process a much smaller decoder tail. Use the maximum padded row count from the existing CPU DP reduction inside the replay forward context. For TP1 with matching DP and EP groups, switch to …
