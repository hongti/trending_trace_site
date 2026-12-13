# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-12-13 21:47 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm-ascend** 近期动态的中文摘要：

### 📋 Issue
- **#25883 [RFC]: 对齐 Ascend 自适应验证与数组批处理预算**
  作者提出跟踪 Ascend 迁移以与 vLLM 上游（#72602 及相关后续）保持协调一致，主要涉及数组批处理预算的自适应验证对齐。

### 🔧 Pull Request (PR)
**新特性与功能**
- **#25890 [Attention] 在投机解码中为 A5 CANN FlashAttn 启用 PCP**：支持 Ascend A5 上的预填充上下文并行，解决了此前 CANN FlashAttn 将所有请求当作 decode 请求处理的局限。
- **#25889 [KV Transfer] 为 Mooncake V2 层级推送新增可选节点发现机制**：支持解码调度器定位活跃的预填充 worker，为未来的并发调度打下基础。

**性能优化（面向 v0.34.0 分支）**
- **#25887 [Kimi] 回溯融合 Decode 算子**：将多项性能优化（QKV/beta concat、KDA gated RMSNorm、DSA post-SFA gate 等）回溯到 `v0.34.0` 版本。

**Bug 修复**
- **#25886 [KDA] 修复填充行的非连续输入问题**：修复 KDA L2 归一化内核在处理切片步长时导致的内存偏移错误。
- **#25885 [Bugfix] 修复默认 dtype 与 FP16 溢出**：修复 `mean_batch_invariant` 默认数据类型被自身断言拒绝的问题，并处理降维时的 FP16 溢出。
- **#25884 [KDA] 修复边界加载问题**：为 `chunk_local_cumsum_vector_kernel` 的边界加载增加零填充，防止读取未定义数据。
- **#25882 [A5][v0.34.0] 修复堆内存泄漏**：为 `RopeRegBaseTilingClass` 添加虚析构函数，修复 Ascend 950 (A5) 自定义算子路径中的 C++ 堆内存泄漏。
- **#25881 [310P][MRV2] 修复指定 Token 对数概率返回为空的问题**：解决 Ascend 310P 在 Model Runner V2 下请求特定 token log probabilities 时返回空分数的 Bug。

**测试与文档**
- **#25888 [Test] 整合并行与 KV 传输单元测试**：将 PCP、DCP 和 KVPP 单元测试围绕“可观察行为”进行整合，消除测试数据与生产代码不匹配的盲区。
- **#25891 [Doc] 文档自动翻译**：使用 `deepseek-v4.1-flash` 自动翻译了 42 个文档文件。

### 🚀 Release
- 本次动态中未包含版本发布信息。

---

## 🐛 Issues

### #25883 — [[RFC]: Align Ascend adaptive verification with array batch budgets](https://github.com/vllm-project/vllm-ascend/issues/25883)
- **作者**: drslark  **时间**: 2026-12-13 19:35 CST
- **标签**: RFC
- **摘要**: ### Motivation.  Track the coordinated Ascend migration for [vLLM #72602](https://github.com/vllm-project/vllm/pull/72602) and its required follow-up [vLLM #73722](https://github.com/vllm-project/vllm/pull/73722). The first changes adaptive-verification batch budgets from request-keyed dictionaries …

## 🔀 Pull Requests

### #25891 — [[Doc] Translated Doc files 2026-12-13](https://github.com/vllm-project/vllm-ascend/pull/25891)
- **作者**: vllm-ascend-ci  **时间**: 2026-12-13 21:17 CST
- **标签**: documentation
- **摘要**: ## Auto-Translation Summary  Translated **42** file(s) using `deepseek-v4.1-flash`:  - <code>/home/runner/_work/vllm-ascend/vllm-ascend/docs/source/locale/zh_CN/LC_MESSAGES/developer_guide/Design_Documents/KV_Cache_Pool_Guide.po</code> - <code>/home/runner/_work/vllm-ascend/vllm-ascend/docs/source/l…

### #25890 — [[Feature][Attention] Enable PCP for A5 CANN FlashAttn in speculative decoding](https://github.com/vllm-project/vllm-ascend/pull/25890)
- **作者**: dianWang325  **时间**: 2026-12-13 21:14 CST
- **标签**: module:tests, module:core
- **摘要**: ### What this PR does / why we need it?  Enable prefill context parallelism (PCP) for CANN FlashAttn on Ascend A5 with device-side tiling.  Previously, CANN FlashAttn treated all requests as decode requests and truncated the slot mapping, preventing correct execution with sharded PCP inputs.  This P…

### #25889 — [[Feature][KV Transfer] Add opt-in peer discovery for Mooncake V2 layerwise push](https://github.com/vllm-project/vllm-ascend/pull/25889)
- **作者**: ifeidepig  **时间**: 2026-12-13 21:03 CST
- **标签**: documentation, module:tests
- **摘要**: ### What this PR does / why we need it?  Refs #25661 (M1). Future concurrent dispatch requires the decode scheduler to locate live prefill workers before exchanging per-request destination metadata. An engine ID and an address alone can identify a previous process after a restart.  This draft covers…

### #25888 — [[Test] Consolidate PCP, DCP and KVPP unit tests around observable behavior](https://github.com/vllm-project/vllm-ascend/pull/25888)
- **作者**: li1how  **时间**: 2026-12-13 20:53 CST
- **标签**: module:tests, ci-run
- **摘要**: ### What this PR does / why we need it?  Several tests supplied the partition, restore indices or cache layout that they were meant to verify. This made it easy to miss a mismatch between the data produced by one stage and the data consumed by the next.  - Exercise PCP and DCP with real managers, ba…

### #25887 — [[v0.34.0][Performance][Kimi] Backport fused decode operators](https://github.com/vllm-project/vllm-ascend/pull/25887)
- **作者**: sugm0521  **时间**: 2026-12-13 20:53 CST
- **标签**: documentation, module:tests, module:ops
- **摘要**: ### What this PR does / why we need it?  Backports #25207 at `61693f26d4a` to `releases/v0.34.0`. It brings the QKV/beta concat, KDA gated RMSNorm and output packing, and DSA post-SFA gate and output packing into the release. It preserves the release-specific QSA and packed causal-conv registrations…

### #25886 — [[Bugfix] Ensure contiguous input in KDA l2norm_fwd for padded rows](https://github.com/vllm-project/vllm-ascend/pull/25886)
- **作者**: Hao-Yuan-He  **时间**: 2026-12-13 20:52 CST
- **标签**: module:tests, module:ops, ci-run
- **摘要**: ### What this PR does / why we need it?  Both KDA L2 normalization kernels locate row `i` at offset `i * N`. Reshaping a slice such as `storage[:, :7]` can retain a row stride of 10, so the second row starts in the previous row's padding. Make the reshaped input contiguous before allocating the outp…

### #25885 — [[Bugfix] Fix default dtype and FP16 overflow in batch_invariant mean](https://github.com/vllm-project/vllm-ascend/pull/25885)
- **作者**: Hao-Yuan-He  **时间**: 2026-12-13 20:52 CST
- **标签**: documentation, module:tests, module:ops, ci-run
- **摘要**: ### What this PR does / why we need it?  `mean_batch_invariant` defaulted to a dtype that its own assertion rejects. It also dropped the requested dtype when reducing one dimension. Default to `None` and pass the choice through to `mean_dim`, preserving that helper's default for direct callers.  An …

### #25884 — [[Bugfix] Zero-pad boundary loads in KDA chunk_local_cumsum_vector_kernel](https://github.com/vllm-project/vllm-ascend/pull/25884)
- **作者**: Hao-Yuan-He  **时间**: 2026-12-13 20:52 CST
- **标签**: module:tests, module:ops, ci-run
- **摘要**: ### What this PR does / why we need it?  `chunk_local_cumsum_vector_kernel` multiplies a triangular matrix by a tile of input values. A boundary check prevents out-of-bounds reads, but it does not define the values in the missing lanes. The dot product can still consume those lanes. Set `padding_opt…

### #25882 — [[BugFix][A5][v0.34.0] Add virtual destructor to RopeRegBaseTilingClass to fix heap memory leak](https://github.com/vllm-project/vllm-ascend/pull/25882)
- **作者**: wenshanchao  **时间**: 2026-12-13 18:31 CST
- **标签**: ready-precise
- **摘要**: ### What this PR does / why we need it?  Backport of #25776 to `releases/v0.34.0`.  Fixes a deterministic C++ host heap memory leak in the Ascend 950 (A5) tiling path of the custom `InplacePartialRotaryMul` operator.  **Root cause**  - `RopeRegBaseTilingClass` in `csrc/attention/inplace_partial_rota…

### #25881 — [[BugFix][310P][MRV2] Return log probabilities for explicitly requested token IDs](https://github.com/vllm-project/vllm-ascend/pull/25881)
- **作者**: czstar82  **时间**: 2026-12-13 18:27 CST
- **标签**: module:tests, ci-run
- **摘要**: ### What this PR does / why we need it?  On Ascend 310P with Model Runner V2, asking for specific token log probabilities can return no scores at all. For example, given logits `[1, 5, 2, 0]` and `SamplingParams(temperature=0, logprob_token_ids=[3, 0])`, the sampled token is 1. The caller should rec…
