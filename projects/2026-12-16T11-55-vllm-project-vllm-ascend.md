# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-12-16 19:55 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm-ascend** 近期活动的中文摘要：

### Issue 动态
- **上下文并行（Context Parallel）路线图规划**：发布了 2027 年第一季度上下文并行（PCP 和 DCP）路线图草案（#26566）。该规划承接了 2026 年第四季度的工作，并计划正式退役旧版的 DSA-CP。

### PR 动态
- **模型性能优化与新特性**：
  - **Inkling 2 Mini 图与解码优化**：通过一系列连续 PR（#26559 至 #26562）大幅优化该模型，包括引入 Ascend PIECEWISE 图路径支持、融合短卷积与 KV cache 写入、引入 paged attention 解码，以及在限定上下文和批次内支持 FULL decode 图重放。
  - **Qwen4Exp 与 HY4 SpecDecode 优化**：在 Ascend A2 上为 Qwen4Exp 启用 QSA 和 GDN 优化，结合稀疏索引打包并避免冗余的张量并行 scatter（#26569）；在 Ascend 950 上将 HY4 DFly draft 投影与 MLA Prolog V3 融合（#26563）。
  - **新增 AgentHint**：引入了 AgentHint 功能（#26568）。
- **文档修复与改进**：
  - 修复了 Qwen3-VL Dense 模型教程中未定义的部署变量及 950DT 检查点路径错误（#26565, #26567）。
  - 改进了 GLM5.2 和 Qwen4-35B-A3B 模型教程中的术语一致性（#26564）。

### Release 动态
- 本周期内无新版本发布。

---

## 🐛 Issues

### #26566 — [[RFC][Draft]: Context Parallel Roadmap Q1 2027](https://github.com/vllm-project/vllm-ascend/issues/26566)
- **作者**: li1how  **时间**: 2026-12-16 19:12 CST
- **摘要**: ### Motivation.  Sub-issue of #26546. This roadmap tracks Q1 2027 work on Context Parallelism (PCP and DCP) in vLLM Ascend, following the Q4 2026 roadmap (#24321). With legacy DSA-CP retired and core MRV2 PCP/DCP paths established in Q4, Q1 focuses on two areas: broadening model and feature-composit…

## 🔀 Pull Requests

### #26569 — [[Performance][Qwen4Exp] Enable Qwen4Exp QSA and GDN optimizations on A2](https://github.com/vllm-project/vllm-ascend/pull/26569)
- **作者**: ffggs  **时间**: 2026-12-16 19:45 CST
- **标签**: documentation, module:tests, module:ops
- **摘要**: ### What this PR does / why we need it?  Qwen4Exp on Ascend A2 can now combine sparse index packing with KV cache writes and avoid a redundant tensor-parallel scatter in GDN.  **`capabilities.py` — QSA**  When the required QSA kernels are installed, A2 can use the following optimizations for compati…

### #26568 — [Add AgentHint](https://github.com/vllm-project/vllm-ascend/pull/26568)
- **作者**: XU2LIU  **时间**: 2026-12-16 19:42 CST
- **标签**: documentation, module:tests, module:core, merge-conflicts
- **摘要**: ### What this PR does / why we need it?  ### Does this PR introduce _any_ user-facing change?  ### How was this patch tested?  ---  ### Checklist  #### Testing  - [ ] **Boundary / edge-case coverage**: I reviewed whether this change involves   boundary conditions (e.g. empty input, single/zero eleme…

### #26567 — [[Doc][Tutorial] Qwen3-VL Dense: document the deployment parameters and correct the 950DT checkpoint path](https://github.com/vllm-project/vllm-ascend/pull/26567)
- **作者**: ziminMIAO  **时间**: 2026-12-16 19:20 CST
- **标签**: documentation
- **摘要**: ### What this PR does / why we need it?  Two problems in `docs/source/tutorials/models/Qwen-VL-Dense.md` made the deployment commands unusable as written.  1. **Undefined `$1..$4` in section 5.1.** The three `vllm serve` blocks took the    visible devices, the port, the data parallel size and the te…

### #26565 — [[Doc][Tutorial] Qwen3-VL Dense: document the deployment parameters and correct the 950DT checkpoint path](https://github.com/vllm-project/vllm-ascend/pull/26565)
- **作者**: ziminMIAO  **时间**: 2026-12-16 19:11 CST
- **标签**: documentation
- **摘要**: ### What this PR does / why we need it?  Two problems in `docs/source/tutorials/models/Qwen-VL-Dense.md` made the deployment commands unusable as written.  1. **Undefined `$1..$4` in section 5.1.** The three `vllm serve` blocks took the    visible devices, the port, the data parallel size and the te…

### #26564 — [[Doc] Improve terminology consistency in GLM5.2 and Qwen4-35B-A3B tutorials](https://github.com/vllm-project/vllm-ascend/pull/26564)
- **作者**: herizhen  **时间**: 2026-12-16 19:09 CST
- **标签**: documentation
- **摘要**: ### What this PR does / why we need it?  This PR improves wording and terminology consistency in two model tutorial docs, with no change to technical content:  - `docs/source/tutorials/models/GLM5.2.md`:   - Use the official product name `AscendStore` instead of `Ascend Store`.   - Unify the disaggr…

### #26563 — [[Performance][SpecDecode] Fuse HY4 DFly draft projections with MLA Prolog V3 on Ascend 950](https://github.com/vllm-project/vllm-ascend/pull/26563)
- **作者**: jiajinzhu2  **时间**: 2026-12-16 19:06 CST
- **摘要**: ### What this PR does / why we need it?  HY4 Flash DFly repeats query and KV projections, normalization, RoPE and query absorption in each draft layer. This patch uses `torch_npu.npu_mla_prolog_v3` to fuse that work for local BF16 drafts with FP8 KV on Ascend 950.  - Prepare the rotary inputs and dr…

### #26562 — [[Feature] [5/N] Support bounded FULL decode graphs for Inkling 2 Mini](https://github.com/vllm-project/vllm-ascend/pull/26562)
- **作者**: do420  **时间**: 2026-12-16 19:04 CST
- **标签**: documentation, module:tests, module:ops, module:core, merge-conflicts
- **摘要**: **Part 5/N.** Adds FULL graph replay for uniform single-token decode within the validated context and batch limits.  Depends on https://github.com/vllm-project/vllm-ascend/pull/26561. Initial model support is in vllm-project/vllm-ascend#26301 (1/N). This draft targets upstream main, so Files changed…

### #26561 — [[Performance] [4/N] Use paged attention for Inkling 2 Mini decode](https://github.com/vllm-project/vllm-ascend/pull/26561)
- **作者**: do420  **时间**: 2026-12-16 19:04 CST
- **标签**: documentation, module:tests, module:ops, module:core, merge-conflicts
- **摘要**: **Part 4/N.** Adds paged attention for eligible single-token decode and preserves native prefill and long-context fallback.  Depends on https://github.com/vllm-project/vllm-ascend/pull/26560. Initial model support is in vllm-project/vllm-ascend#26301 (1/N). This draft targets upstream main, so Files…

### #26560 — [[Performance] [3/N] Fuse Inkling 2 Mini short convolution and KV cache writes](https://github.com/vllm-project/vllm-ascend/pull/26560)
- **作者**: do420  **时间**: 2026-12-16 19:04 CST
- **标签**: documentation, module:tests, module:ops, module:core, merge-conflicts
- **摘要**: **Part 3/N.** Adds fused short convolution and physical-slot KV writes for eligible A5 BF16 PIECEWISE batches.  Depends on https://github.com/vllm-project/vllm-ascend/pull/26559. Initial model support is in vllm-project/vllm-ascend#26301 (1/N). This draft targets upstream main, so Files changed incl…

### #26559 — [[Feature] [2/N] Support breakable PIECEWISE graphs for Inkling 2 Mini](https://github.com/vllm-project/vllm-ascend/pull/26559)
- **作者**: do420  **时间**: 2026-12-16 19:04 CST
- **标签**: module:tests, module:core, merge-conflicts
- **摘要**: **Part 2/N.** Adds the Ascend PIECEWISE path and reuses physical cache indices within each forward pass.  Depends on vllm-project/vllm-ascend#26301. Initial model support is in vllm-project/vllm-ascend#26301 (1/N). This draft targets upstream main, so Files changed includes earlier layers. Review th…
