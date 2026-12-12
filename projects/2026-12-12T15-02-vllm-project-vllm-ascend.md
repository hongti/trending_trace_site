# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-12-12 23:02 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm-ascend** 近期动态的中文摘要：

### 🚀 Pull Requests (拉取请求)
本次共有 10 个 PR 更新，主要涵盖性能优化、Bug 修复、新特性支持以及 CI/文档改进：

**新特性与性能优化**
*   **HND KV cache 布局支持 (#25825)**：为 Qwen4Exp 在 A2/A3 INT8 C8 架构上端到端支持 HND KV cache 布局。
*   **HiSparse 性能提升 (#25829)**：优化 PD（Prefill/Decode）页面恢复机制，使其能与正在进行的 decode 过程重叠，减少等待时间（配合 Mooncake Host 传输）。

**重要 Bug 修复**
*   **Mooncake KV Cache 修复 (#25824)**：修复 Kimi K3.1 在 Mooncake P/D 架构下，窗口化 GQA 导致的 GQA 容量计算及 BLHNC 布局错误。
*   **MRV2 Prefill 失败修复 (#25823)**：修复 v0.34.0 版本中，由于 eager TP 填充导致的空闲 MTP 查询宽度丢失进而引发的 prefill 失败问题。
*   **MoE 图形隔离修复 (#25822)**：修复 MoE 模块问题，确保 SP（Sequence Parallel）重叠流事件不会进入分离的 FX 图表中，并添加了 CPU 回归测试。
*   **CI CODEOWNERS 误报修复 (#25826)**：修复 CI 检查逻辑，避免将 PR 自身已删除的文件误判为过期的 CODEOWNERS 条目。

**测试、CI 与文档**
*   **Nightly 测试增强 (#25827)**：为 Ascend 平台上的 Kimi K3/K3.1 Pro 新增针对自动前缀缓存（APC）场景的夜间检查，防止“引擎重算所有 prompt 却仍通过准确度检查”的漏洞。
*   **CI 流程优化 (#25828)**：允许仅修改 `tests/ut/` 目录的 PR 在无需维护者添加 `ready-precise` 等额外标签的情况下直接合并。
*   **GLM-5.3-Flash OOM 文档 (#25820, #25821)**：为 GLM-5.3-Flash 添加针对 prefill 阶段内存溢出（OOM）的 FAQ 指南，建议预留约 15% 的设备内存并降低 batch 大小。

### ⚠️ Issues (议题)
*   本次提供的数据中未包含近期的 Issue 动态。

### 🏷️ Releases (发布版本)
*   本次提供的数据中未包含近期的 Release 动态。

---

## 🔀 Pull Requests

### #25829 — [[Performance][HiSparse] Overlap PD page restores with ongoing decode](https://github.com/vllm-project/vllm-ascend/pull/25829)
- **作者**: zhenwenqi2024  **时间**: 2026-12-12 22:31 CST
- **标签**: module:tests, ci-run
- **摘要**: ### What this PR does / why we need it?  A new HiSparse request can arrive while other DP ranks are decoding. Core plans the imported tail and promoted pages after Mooncake completes the Host transfer. Submitting those H2D copies on the compute stream can delay the local forward and leave peers wait…

### #25828 — [[CI] Let UT-only PRs merge without a run-enabling label](https://github.com/vllm-project/vllm-ascend/pull/25828)
- **作者**: wangxiyuan  **时间**: 2026-12-12 22:18 CST
- **标签**: documentation, ci/build, ci-run
- **摘要**: ## What this PR does / why we need it?  A PR that only changes files under `tests/ut/` currently cannot merge until a maintainer adds a `ready-precise` (or `main2main`) label, because `tests/ut/**` is part of the `src` path filter and the ci-gate requires a run-enabling label whenever `src` matches.…

### #25827 — [[Test][Nightly] Add paired prefix cache checks for Kimi K3 and K3.1 Pro on Ascend](https://github.com/vllm-project/vllm-ascend/pull/25827)
- **作者**: Dwight2458  **时间**: 2026-12-12 22:16 CST
- **标签**: ci/build, module:tests
- **摘要**: ### What this PR does / why we need it?  Kimi accuracy checks can pass even when the engine recomputes every prompt. This PR adds four nightly jobs covering five automatic prefix caching (APC) scenarios. They use separate ON and OFF service launches and the same tokenized inputs. The A5 job shares t…

### #25826 — [[BugFix][CI] Flag CODEOWNERS entries staled by files the PR itself deletes](https://github.com/vllm-project/vllm-ascend/pull/25826)
- **作者**: wangxiyuan  **时间**: 2026-12-12 22:09 CST
- **标签**: ci/build, ready-precise, ci-run
- **摘要**: ## What this PR does / why we need it?  The ci-gate CODEOWNERS coverage check runs against the **base branch** checkout (`.github/workflows/pr_test.yaml` checks out `base.ref`), so a file deleted or renamed by the PR still exists in the tree the staleness check sees. A PR that removes a tracked file…

### #25825 — [[Feature][Qwen4Exp] Support HND KV cache layout end-to-end for A2/A3 INT8 C8](https://github.com/vllm-project/vllm-ascend/pull/25825)
- **作者**: dypforever  **时间**: 2026-12-12 21:45 CST
- **标签**: documentation, module:tests, module:ops, module:quantization
- **摘要**: ### What this PR does / why we need it?  Depends on #25441 (stacked on `3d446332b`; once #25441 merges, this PR contains only the single HND commit).  Extends the A2/A3 INT8 C8 QSA KV cache path (#25441) to support end-to-end HND (`BLHNC` / `HND` / `LBHNC`, `PA_BNBD`) KV cache layout in alignment wi…

### #25824 — [[BugFix][KV Cache] Fix Kimi GQA capacity and BLHNC layout with Mooncake](https://github.com/vllm-project/vllm-ascend/pull/25824)
- **作者**: MAyang38  **时间**: 2026-12-12 21:38 CST
- **标签**: module:tests, ci-run
- **摘要**: ### What this PR does / why we need it?  Kimi K3.1 with a windowed GQA DSpark draft hits two cache issues in Mooncake P/D:  1. The v0.34 planner still forces 128-token draft manager blocks when Mooncake is enabled. This wastes shared-pool block IDs and reduces long-context capacity, although merged …

### #25823 — [[BugFix][MRV2][v0.34.0] Preserve idle MTP query widths through eager TP padding](https://github.com/vllm-project/vllm-ascend/pull/25823)
- **作者**: Karryking3  **时间**: 2026-12-12 21:37 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Addresses the [prefill failure reported on #25792](https://github.com/vllm-project/vllm-ascend/pull/25792#issuecomment-7652359930). The release branch pairs with vLLM **v0.34.0** (`62d4bc3c7e`). Its draft dispatch checks that the target and drafter agree on t…

### #25822 — [[BugFix][MoE] Keep SP overlap stream events out of split FX graphs](https://github.com/vllm-project/vllm-ascend/pull/25822)
- **作者**: ericxk  **时间**: 2026-12-12 20:43 CST
- **标签**: module:tests, module:ops
- **摘要**: ### What this PR does / why we need it?  This is the shared-expert part of #24378. The Kimi model and SFA changes stay in the draft. This PR only changes `AscendMoERunner` and adds a CPU regression test.  When sequence-parallel shared experts overlap with routed projections, tracing the stream and e…

### #25821 — [[Doc][v0.34.0] Add GLM-5.3-Flash prefill OOM FAQ](https://github.com/vllm-project/vllm-ascend/pull/25821)
- **作者**: Wyz-134  **时间**: 2026-12-12 20:42 CST
- **标签**: documentation
- **摘要**: ### What this PR does / why we need it?  Help GLM-5.3-Flash users recover from out-of-memory errors during prefill. The FAQ suggests starting with about 15% of device memory in reserve, reducing the batch token limit if needed, and gradually increasing utilization only when more KV cache is needed. …

### #25820 — [[Doc] Add GLM-5.3-Flash prefill OOM FAQ](https://github.com/vllm-project/vllm-ascend/pull/25820)
- **作者**: Wyz-134  **时间**: 2026-12-12 20:42 CST
- **标签**: documentation, ci-run
- **摘要**: ### What this PR does / why we need it?  Help GLM-5.3-Flash users recover from out-of-memory errors during prefill. The FAQ suggests starting with about 15% of device memory in reserve, reducing the batch token limit if needed, and gradually increasing utilization only when more KV cache is needed. …
