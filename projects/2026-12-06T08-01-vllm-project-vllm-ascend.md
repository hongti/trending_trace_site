# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-12-06 16:01 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm-ascend** 近期动态的中文摘要：

### 📌 Issue (问题讨论)
- **新特性 RFC (#24789)**：提出针对 `head_dim=512` MTP 层的“混合分页验证后端”方案，目前处于提议讨论阶段。
- **模型适配请求 (#24787)**：请求为 MiniCPM5 系列（含 1B/2B 及 15B-A2.5B MoE）提供 Ascend 平台原生支持。目前上游 vLLM 仅提供了 NVIDIA 后端实现。
- **CI 测试异常 (#24786)**：报告 12 月 6 日 v0.34.0 环境下的每日定时测试失败，需开发者排查。

### 🚀 Pull Request (代码提交)
**【新模型支持】**
- **MiniCPM5 系列接入 (#24790, #24793)**：正式新增 MiniCPM5-1B/2B 在 Ascend 平台的支持（BF16, TP1）；同时提交了 15B-A2.5B MoE 模型的适配计划草案（WIP 状态）。

**【重要修复与优化】**
- **AscendStore 状态恢复 (#24791)**：修复了在 retry 和 recompute 期间 AscendStore pooling 丢失的问题。
- **注意力掩码修复 (#24788)**：修复非因果滑动窗口 FIA 掩码保留问题，并向 `v0.32.0rc` 版本回传。
- **编译缓存崩溃修复 (#24783)**：修复了在 `FULL_AND_PIECEWISE` 模式下，服务流量后重放 `npugraph_ex` 编译缓存因 kernel 签名不匹配导致的引擎初始化崩溃。
- **KV Pool 性能提升 (#24792)**：对回收 KV 块上的 C8 V-scale refill 操作进行向量化改造，替换原有的逐元素 `fill` 调用，提升执行效率。
- **HiSparse 性能优化 (#24784)**：在不同 staging 大小间复用 Prefill gather kernel，减少不必要的开销。

**【分支与工程维护】**
- **主干同步 (#24795)**：将 vllm-ascend 适配至 12 月 5 日的 vLLM 最新主干代码。
- **特性回传 (#24782)**：将 QFA INT8-GQA KV cache 支持特性 cherry-pick 至 `releases/v0.34.0` 分支。
- **文档调整 (#24794)**：将 MS Service Metric 页面移至配置指南目录下，修正导航结构。

### 📦 Release (版本发布)
- 本次提供的动态中未包含版本发布信息。

---

## 🐛 Issues

### #24789 — [[RFC] Hybrid paged-verify backend for head_dim=512 MTP layers](https://github.com/vllm-project/vllm-ascend/issues/24789)
- **作者**: JinGuoju001  **时间**: 2026-12-06 15:00 CST
- **摘要**: # RFC Summary: Hybrid Paged-Verify Backend for head_dim=512 MTP Layers  **Status**: Proposed for maintainer discussion **Target**: vllm-ascend `main` **Supersedes**: #22275 **Related**: #23125, #17041, flash-attention-npu v4  ## TL;DR  Gemma4-26B-A4B / 31B global attention layers use `head_dim=512`.…

### #24787 — [[Model] MiniCPM5 系列 Ascend 适配：15B-A2.5B MoE 原生支持（含 1B/2B 验收）](https://github.com/vllm-project/vllm-ascend/issues/24787)
- **作者**: hereisaway  **时间**: 2026-12-06 13:14 CST
- **摘要**: ### 📚 任务问题描述  ## 背景 MiniCPM5 系列（1B / 2B / 15B-A2.5B MoE）上游 vLLM 已完成模型接入（PR #69127，merge commit `77b42a2`，2026-11-29），但**平台实现只提供 NVIDIA 后端**（`vllm/models/minicpm5_moe/nvidia/`）。vllm-ascend 仓库目前没有 MiniCPM5 的 issue/PR/e2e/文档/支持矩阵条目。  - **1B / 2B**：`model_type=llama`、`LlamaForCausalLM`，可走 Ascend 通用 Llam…

### #24786 — [Daily test failure on 2026-12-06 12:00 - run 47605992931 - please check](https://github.com/vllm-project/vllm-ascend/issues/24786)
- **作者**: github-actions[bot]  **时间**: 2026-12-06 12:09 CST
- **摘要**: <!-- vllm-ascend-daily:47605992931 -->  ## Schedule Daily Tests  [Run #47605992931](https://github.com/vllm-project/vllm-ascend/actions/runs/47605992931)  ## UT  <!-- daily-failure:7c1c49874bba4bad2d49d9910d46ad1d95567e0acb046e98c2c1016e648710c4 --> - [run-all-tests (v0.34.0) / a3-2 card-(part 4-5)]…

## 🔀 Pull Requests

### #24795 — [[Misc]feat: adapt to vLLM main (281bfa5e)](https://github.com/vllm-project/vllm-ascend/pull/24795)
- **作者**: submitter-dev  **时间**: 2026-12-06 15:57 CST
- **标签**: module:tests, module:ops, module:core
- **摘要**: ### What this PR does / why we need it?  Adapt vllm-ascend to vLLM main commits up to December 05.  ### Changes  | Files | Upstream vLLM change | vllm-ascend adaptation | |-------|---------------------|------------------------| | — | [3c944dca](https://github.com/vllm-project/vllm/commit/3c944dca58f…

### #24794 — [[Doc][Misc] Move the MS Service Metric page into the configuration guide](https://github.com/vllm-project/vllm-ascend/pull/24794)
- **作者**: Sunfanxi0828  **时间**: 2026-12-06 15:53 CST
- **标签**: documentation
- **摘要**: ## Summary  `docs/source/user_guide/ms_service_metric.md` lives at the user guide root, but both `docs/source/user_guide/index.md` and the `mkdocs.yml` nav list it under the **Configuration** section. As a result the rendered sidebar nested the page under Configuration while it was still published a…

### #24793 — [[WIP][Model] MiniCPM5-15B-A2.5B Ascend adaptation plan (draft)](https://github.com/vllm-project/vllm-ascend/pull/24793)
- **作者**: hereisaway  **时间**: 2026-12-06 15:43 CST
- **标签**: documentation, module:tests
- **摘要**: > **DRAFT / WIP — plan only. Not runnable or tested on Ascend yet. Please do not merge.**  ### What this PR is  A draft plan for **MiniCPM5-15B-A2.5B** (MoE, 15B total / ~2.5B active) on Ascend, tracked in #24787. It adds a WIP tutorial and a **not-yet-enabled** E2E config (placeholder thresholds). …

### #24792 — [[Performance][KVPool] Vectorize C8 V-scale refill on recycled KV blocks](https://github.com/vllm-project/vllm-ascend/pull/24792)
- **作者**: luoxiaolin712  **时间**: 2026-12-06 15:25 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  `C8KVBlockZeroer.zero_block_ids` restores the static C8_MXFP V-scale constants on KV blocks recycled at step boundaries. The previous implementation called `fill()` once per block; each call is a Python slice + view construction + `copy_` launch (~28 us host …

### #24791 — [[BugFix] Restore AscendStore pooling across retry and recompute](https://github.com/vllm-project/vllm-ascend/pull/24791)
- **作者**: WZN-JJB  **时间**: 2026-12-06 15:24 CST
- **标签**: module:tests, module:core
- **摘要**: ### What this PR does / why we need it?  Stacked on #22274. This PR currently includes that base recovery change because both PRs target `main`. After #22274 merges, this branch will be rebased to retain only the pooling increment. Review the [pooling-only diff](https://github.com/WZN-JJB/vllm-ascen…

### #24790 — [[Model] Add MiniCPM5-1B/2B support on Ascend (A2, BF16, TP1)](https://github.com/vllm-project/vllm-ascend/pull/24790)
- **作者**: hereisaway  **时间**: 2026-12-06 15:18 CST
- **标签**: documentation, module:tests
- **摘要**: ### What this PR does  Adds Ascend support / acceptance materials for **MiniCPM5-1B** and **MiniCPM5-2B** (OpenBMB MiniCPM5 dense series).  Both are standard `LlamaForCausalLM` checkpoints (`model_type=llama`), so they run on the generic Ascend Llama path — **no `vllm_ascend/models` adaptation and n…

### #24788 — [[BugFix][Attention] Preserve non-causal sliding-window FIA masks (backport #19512)](https://github.com/vllm-project/vllm-ascend/pull/24788)
- **作者**: sunny-rain-63  **时间**: 2026-12-06 13:36 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Fixes #24699.  Backports the focused non-causal sliding-window attention fix from #19512 (56af62b5) to `releases/v0.32.0rc`, without the unrelated full ACL graph changes.  For non-causal sliding-window FIA, the previous path used `sparse_mode=0` without an at…

### #24784 — [[Performance][HiSparse] Reuse the Prefill gather kernel across staging sizes](https://github.com/vllm-project/vllm-ascend/pull/24784)
- **作者**: Esir98  **时间**: 2026-12-06 11:07 CST
- **标签**: module:ops
- **摘要**: ### What this PR does / why we need it?  HiSparse Prefill staging launches a masked gather with a plan width and destination capacity that grow with the request context. When both values are constexpr, new staging sizes can trigger synchronous Triton compilation during Prefill.  Pass the plan width …

### #24783 — [[BugFix][Compilation] Guard npugraph_ex cache replay against kernel signature mismatch](https://github.com/vllm-project/vllm-ascend/pull/24783)
- **作者**: lcz479  **时间**: 2026-12-06 09:55 CST
- **标签**: module:tests, ci-run
- **摘要**: ### What this PR does / why we need it?  Replaying a runtime-captured `npugraph_ex` compile-cache entry after serving traffic can crash engine initialization on `FULL_AND_PIECEWISE`:  ``` ValueError: too many values to unpack (expected 8) RuntimeError: Engine core initialization failed. ```  **Deter…

### #24782 — [[Cherry-pick][releases/v0.34.0][Attention][Feature] QFA INT8-GQA KV cache support (from #21570)](https://github.com/vllm-project/vllm-ascend/pull/24782)
- **作者**: AJF-cmd  **时间**: 2026-12-06 09:32 CST
- **标签**: documentation, module:tests, module:ops, module:core, module:quantization
- **摘要**: Backport #21570 to `releases/v0.34.0`.  ### What this PR does / why we need it?  Cherry-pick of #21570 (QFA INT8-GQA KV cache support) onto `releases/v0.34.0`, applied as a single squashed commit. The `/cherry-pick` bot run failed on a merge conflict; this PR carries the same net change (12 files, +…
