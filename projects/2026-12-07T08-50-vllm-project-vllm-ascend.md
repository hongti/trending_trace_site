# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-12-07 16:50 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm-ascend** 近期动态的中文摘要：

### 📦 Release
本期暂无新的 Release 版本发布。

### 🔧 Pull Request (PR)
本期共有 9 个 PR，涵盖了新特性支持、Bug 修复、性能优化及文档更新，具体归纳如下：

**1. 新特性与版本支持 (针对 `v0.34.0`)**
* **MiniMax M3.1 支持** (#24910)：向 `releases/v0.34.0` 合入 MiniMax-M3.1-Flash C8 KV caches 支持，通过 MooncakeConnectorV2 实现直接的 P/D（Prefill/Decode）传输。
* **QFA INT8-GQA KV cache** (#24905)：在之前的 revert 后，重新将 QFA INT8-GQA KV cache 特性 cherry-pick 回 `releases/v0.34.0`。

**2. 性能优化**
* **MoE SwiGLU 融合算子** (#24903)：在 MoE MLP 中通过 `DeviceOperator.clipped_swiglu` 融合 clipped SwiGLU 激活。在 Ascend 910B2C (BF16) 下，实现 **1.57x–9.33x** 的显著加速。
* **Qwen4 FP8 优化** (#24906)：优化 Ascend 950DT 上的原生 FP8 Qwen4 QSA，修复了 GBSA 后端拒绝 256 维 QSA heads 的问题。

**3. Bug 修复**
* **KV cache 预算计算** (#24908)：修复 Worker 在自动计算 KV cache 预算时，遗漏权重加载外分配的常驻缓冲区，导致分配超过实际 HBM 可用空间的问题。
* **Kimi 模型修复**：将 Kimi K3.1 本地 TP 的 preempt offload 设为可选 (#24907)；修复 GQA DSpark 缓存所有权和设备长度问题 (#24901)。
* **Qwen3.8-Flash-Next 加载失败** (#24904)：修复在 `v0.34.0` 版本中因 `AscendTextGatedResidual` 处理旧版 `MergedColumnParallelLinear` padding 导致的 checkpoint 加载报错。

**4. 文档与教程**
* **MiniMax-M3 分布式指南** (#24909)：补充 5 个 MiniMax-M3 Ascend 分布式预设配置，并更新至模型指南中。
* **清理无效配置** (#24902)：从 GLM5.2 教程中移除不再支持的 `enable_dsa_cp` 死配置开关，避免误导用户。

### ❓ Issue
本期暂无公开的 Issue 动态。

---

## 🔀 Pull Requests

### #24910 — [[Feature][v0.34.0] Support MiniMax M3.1 C8 KV cache with MooncakeConnectorV2](https://github.com/vllm-project/vllm-ascend/pull/24910)
- **作者**: XuMinhan  **时间**: 2026-12-07 16:49 CST
- **摘要**: ### What this PR does / why we need it?  Backports #24090 to `releases/v0.34.0` for MiniMax-M3.1-Flash C8 KV caches with MooncakeConnectorV2 direct P/D transfer. The main PR is still pending.  - Enable the MiniMax INT8 sparse-attention capability on A2/A3 while keeping   the hardware capability chec…

### #24909 — [[Doc][Recipes] Add MiniMax-M3 Ascend distributed recipes](https://github.com/vllm-project/vllm-ascend/pull/24909)
- **作者**: oumaekumi  **时间**: 2026-12-07 16:47 CST
- **标签**: recipe
- **摘要**: ### What this PR does / why we need it?  Follow up on #21065 by adding five distributed MiniMax-M3 Ascend presets and links to them in the model guide. The layouts come from the [MiniMax-M3 Ascend tutorial](https://docs.vllm.ai/projects/ascend/en/latest/tutorials/models/MiniMax-M3.html).  | Tutorial…

### #24908 — [[BugFix][Worker] Account for resident buffers in KV cache sizing](https://github.com/vllm-project/vllm-ascend/pull/24908)
- **作者**: bowgneo  **时间**: 2026-12-07 16:47 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  The automatic KV cache budget can omit persistent model-runner buffers allocated outside weight loading. A worker can then size its KV cache above the HBM available at startup.  Use the profiler's measured device memory consumption and add only the transient …

### #24907 — [[BugFix][Model] Make preempt offload optional for Kimi K3.1 local TP](https://github.com/vllm-project/vllm-ascend/pull/24907)
- **作者**: Dawn952  **时间**: 2026-12-07 16:45 CST
- **标签**: documentation, module:tests, module:core
- **摘要**: ### What this PR does / why we need it?  #16967 required PreemptOffloadConnector for graph-only o_proj TP to prevent preempted requests from returning to Prefill with potentially different KV. #21624 extended the same startup and runtime conditions to the new fine-grained TP paths.  Kimi K3.1 now ac…

### #24906 — [[Performance][Model] Optimize native FP8 Qwen4 QSA on Ascend 950DT](https://github.com/vllm-project/vllm-ascend/pull/24906)
- **作者**: wuzhenqing  **时间**: 2026-12-07 16:34 CST
- **标签**: documentation, module:tests
- **摘要**: ### What this PR does / why we need it?  On Ascend 950DT with CANN 9.3.0-beta.1 (950 ops B008), the GBSA backend rejects the 256-dimensional QSA heads in `Qwen/Qwen4-35B-A3B-FP8`. This patch gathers paged keys and values once per attention call and applies CANN fused inference attention to the group…

### #24905 — [[Cherry-pick][releases/v0.34.0][Attention][Feature] QFA INT8-GQA KV cache support (from #21570) — re-apply after #24872](https://github.com/vllm-project/vllm-ascend/pull/24905)
- **作者**: AJF-cmd  **时间**: 2026-12-07 16:24 CST
- **标签**: documentation, module:tests, module:ops, module:core, module:quantization
- **摘要**: Re-applies the QFA INT8-GQA KV cache backport onto `releases/v0.34.0` after the revert in #24872, carrying #21570's content through main commit `db35a43`.  ### Why re-apply now, held for merge?  #24782 was merged and then reverted by #24872 because the flashinfer operator package — the carrier the f…

### #24904 — [[BugFix][v0.34.0][Model] Handle legacy MergedColumnParallelLinear padding in AscendTextGatedResidual](https://github.com/vllm-project/vllm-ascend/pull/24904)
- **作者**: Windfeng8  **时间**: 2026-12-07 16:22 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Fixes Qwen3.8-Flash-Next (`Qwen4Exp`) checkpoint loading and weight reload on `releases/v0.34.0` with `vllm==0.34.0`.  **Root cause:** - `AscendTextGatedResidual` (`vllm_ascend/models/qwen4_exp/hc_fused.py`) inherits from upstream `vllm.models.qwen4_exp.amd.h…

### #24903 — [[Performance][MoE] Fuse clipped SwiGLU activation via DeviceOperator.clipped_swiglu in MoE MLP        ](https://github.com/vllm-project/vllm-ascend/pull/24903)
- **作者**: frankliee  **时间**: 2026-12-07 16:18 CST
- **标签**: module:tests, module:ops
- **摘要**: ### What this PR does / why we need it?  **Performance highlights (Ascend 910B2C, BF16):** **1.57x–9.33x** MoE clipped-SwiGLU activation speedup across `M=16..65536` (**1.76x–9.28x** at `2*inter=1536`, **1.57x–9.33x** at `2*inter=4096`, `max_abs=0.0`).  In `vllm_ascend/ops/fused_moe/moe_mlp.py` (`_u…

### #24902 — [[Doc] Drop the unsupported enable_dsa_cp switch from the GLM5.2 tutorial](https://github.com/vllm-project/vllm-ascend/pull/24902)
- **作者**: ZhouTangjun  **时间**: 2026-12-07 16:12 CST
- **标签**: documentation
- **摘要**: ## Why  The published `v0.32.0rc` docs still ship the `enable_dsa_cp` switch in the GLM5.2 tutorial, but this release no longer supports DSA-CP — the flag is dead configuration and misleads readers who copy the recipes.  ## What changed  Removed `"enable_dsa_cp": true` from **21** launch recipes in …

### #24901 — [[BugFix][Kimi] Fix GQA DSpark cache ownership and device lengths](https://github.com/vllm-project/vllm-ascend/pull/24901)
- **作者**: MAyang38  **时间**: 2026-12-07 16:10 CST
- **标签**: documentation, module:tests, module:core
- **摘要**: ### What this PR does / why we need it?  Carries forward the Kimi GQA DSpark work from #23177 (original implementation by @SparrowMu), with the local compatibility fixes needed on current main. The original PR currently has merge conflicts. This PR uses the existing model-state extension point and a…
