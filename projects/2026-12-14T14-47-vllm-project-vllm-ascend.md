# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-12-14 22:47 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm-ascend** 近期动态的中文摘要：

### 🚀 Pull Requests (合并请求)

本期 PR 活动主要围绕新硬件支持、大模型适配、性能优化及 Bug 修复展开：

*   **新特性与模型支持**
    *   **Ascend 950 (A5)**：集成了华为云 PyPI 仓库预构建的 `deep-gemm-pod` wheel 包 (#26146)。
    *   **Qwen4 支持**：为 Qwen4-35B-A3B 的强化学习（RL）场景新增了 prefill 和 decode 对齐机制 (#26143)；同时将该模型支持向后移植至 v0.34.0 分支，并修复了 layerwise reload 和 empty PCP shards 问题 (#26141)。
*   **性能优化 (针对 v0.34.0 / Qwen3.5 / A5)**
    *   融合了 GDN AllGather 和 QKVZ projection (#26139)。
    *   融合了 attention output projection 和 ReduceScatter (#26142)，有效减少了通信与计算串行带来的延迟。
*   **关键 Bug 修复**
    *   **v0.30.0**：修复了在 Ascend 上运行 Kimi K3 时强制要求使用 Model Runner V2 的问题 (#26145)。
    *   **v0.34.0**：修复了在启用混合 KV cache 管理器时，Kimi RecoverSSM 无法与 AscendStore 协同工作（且禁用本地 prefix caching）的问题 (#26140)。
*   **测试、重构与 CI**
    *   **测试**：在 Trace Replay 测试中增加了对强制非贪婪 token 的 logprob 校验，防作弊检测 (#26144)。
    *   **重构**：将 HiSparse 下的 Push page 计算逻辑移入 `LayerTransferRequest` 中 (#26137)。
    *   **CI**：修复并恢复了由 review 触发的 CI 门控重跑和 PR 评论功能 (#26138)。

### 🐛 Issues (问题)
*   本次提供的数据中未包含近期独立 Issue 动态。

### 📦 Release (版本发布)
*   本次提供的数据中无新版本发布信息。

---

## 🔀 Pull Requests

### #26146 — [[Feature][A5] Integrate prebuilt deep-gemm-pod wheel for Ascend 950](https://github.com/vllm-project/vllm-ascend/pull/26146)
- **作者**: QwertyJack  **时间**: 2026-12-14 22:31 CST
- **标签**: documentation, ci/build, module:tools
- **摘要**: ### What this PR does / why we need it?  Following #25220, this PR integrates the prebuilt `deep-gemm-pod` wheel from the Huawei Cloud Ascend PyPI repo (`ASCEND_INDEX_URL`) into Ascend 950 (A5, `aarch64`, CANN 9.3.0) image builds and A5 PR test workflows:  1. **Pinned prebuilt wheel via `ASCEND_INDE…

### #26145 — [[BugFix][v0.30.0] Require Model Runner V2 for Kimi K3 on Ascend](https://github.com/vllm-project/vllm-ascend/pull/26145)
- **作者**: Dawn952  **时间**: 2026-12-14 22:29 CST
- **标签**: module:tests, module:core
- **摘要**: ### What this PR does / why we need it?  Refs #23685 on `releases/v0.30.0`. The [Kimi K3 guide](https://github.com/vllm-project/vllm-ascend/blob/releases/v0.30.0/docs/source/tutorials/models/Kimi-K3.md#L25) requires Model Runner V2. The Ascend runner selector in this release defaults to V1 when the …

### #26144 — [[Test][RL] Check the logprob of a forced non-greedy token in Trace Replay](https://github.com/vllm-project/vllm-ascend/pull/26144)
- **作者**: LeON-Nie-code  **时间**: 2026-12-14 22:19 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  The one-card Qwen3 test accepts any finite logprob with a rank. A replay could return the greedy token's score for a different token and still pass.  Record the top five scores at the second decoding step, keep the first token fixed and force a lower-scoring …

### #26143 — [[Feature] Add Qwen4 prefill and decode alignment for the RL recipe](https://github.com/vllm-project/vllm-ascend/pull/26143)
- **作者**: wangx700  **时间**: 2026-12-14 22:18 CST
- **标签**: documentation, module:tools
- **摘要**: ### What this PR does / why we need it?  For Qwen4-35B-A3B reinforcement learning, different reduction orders or token layouts can change the log probability assigned to the same response token. This draft contributes the vLLM Ascend backend part of the four-repository align6645 recipe.  The rollout…

### #26142 — [[Performance][v0.34.0][Qwen3.5] Fuse attention output projection and ReduceScatter on A5](https://github.com/vllm-project/vllm-ascend/pull/26142)
- **作者**: q664171689  **时间**: 2026-12-14 22:17 CST
- **标签**: module:tests, module:ops
- **摘要**: ### What this PR does / why we need it?  Use the existing `SequenceParallelMMReduceScatterOp` for compatible GDN and full attention projections, including eligible MTP layers. Transfer ownership of the reduction only after the static checks pass. Both runtime paths produce a token shard. The shared …

### #26141 — [[Feature][v0.34.0][Qwen4] Backport Qwen4-35B-A3B support and fix layerwise reload and empty PCP shards](https://github.com/vllm-project/vllm-ascend/pull/26141)
- **作者**: wangx700  **时间**: 2026-12-14 22:16 CST
- **标签**: module:tests, module:core
- **摘要**: ### What this PR does / why we need it?  The released Qwen4-35B-A3B checkpoint uses `qwen4_moe` and `Qwen4MoeForConditionalGeneration`. The original release pairing failed during model configuration.  - Backport #24922 to register the released architecture, tokenizer, renderer and parsers, and handl…

### #26140 — [[BugFix][v0.34.0] Allow Kimi RecoverSSM with AscendStore and local prefix caching disabled](https://github.com/vllm-project/vllm-ascend/pull/26140)
- **作者**: MAyang38  **时间**: 2026-12-14 22:14 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Backports #24159 (57f7eb445f1497d0611b3537cdbd1c8b93c5f351) to `releases/v0.34.0`.  With the hybrid KV cache manager enabled, AscendStore can select `mamba_cache_mode="align"` to transfer recurrent state even when local prefix caching is disabled. The Kimi Re…

### #26139 — [[Performance][v0.34.0][Qwen3.5] Fuse GDN AllGather and QKVZ projection on A5](https://github.com/vllm-project/vllm-ascend/pull/26139)
- **作者**: q664171689  **时间**: 2026-12-14 22:14 CST
- **标签**: module:tests, module:ops
- **摘要**: ### What this PR does / why we need it?  Gathering the SP shard and then projecting QKVZ serializes communication and compute. Use the CCU AllGatherMatMul result for QKVZ and pass the gathered tensor to the existing BA projection. The decoder skips the standalone gather only on a successful dispatch…

### #26138 — [[CI] Restore review-triggered gate reruns and PR comments](https://github.com/vllm-project/vllm-ascend/pull/26138)
- **作者**: jperezdealgaba  **时间**: 2026-12-14 22:10 CST
- **标签**: ci/build
- **摘要**: ### What this PR does / why we need it?  After #26109, a [review of #25995](https://github.com/vllm-project/vllm-ascend/actions/runs/49288402446/job/151649100187) could no longer refresh the gate. GitHub supplied a branch name, the commit lookup returned no PR, and checkout cleared the directory con…

### #26137 — [[Refactor][HiSparse] move Push page calculations into LayerTransferRequest](https://github.com/vllm-project/vllm-ascend/pull/26137)
- **作者**: jiangyinzuo  **时间**: 2026-12-14 22:09 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  ### Does this PR introduce _any_ user-facing change?  ### How was this patch tested?  ---  ### Checklist  #### Testing  - [ ] **Boundary / edge-case coverage**: I reviewed whether this change involves   boundary conditions (e.g. empty input, single/zero eleme…
