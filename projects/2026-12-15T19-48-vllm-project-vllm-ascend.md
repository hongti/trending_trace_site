# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-12-16 03:48 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm-ascend** 最近动态的中文摘要：

### 📋 Issue
* **#26386 [性能优化]**：针对 Ascend A3 (910C) 上 Qwen4Exp Union GBSA prefill 路径的性能调查。作者建议避免在执行 `union_sparse_gen` 之前对 block IDs 进行重复打包，以减少冗余的索引拷贝开销。

### 🔧 Pull Request
**Bug 修复**
* **#26387 [DeepSeek V4.1]**：修复 MC2 combine 在 full graph replay 时未写入非激活行的问题。通过跳过被 mask 的 MC2 full graphs 的 MegaMHC，防止 DeepGEMM 将 NaN 值传播到有效数据行。
* **#26381 [v0.34.0]**：恢复被回滚的 Triton Ascend 升级，将其更新至 3.6.0+dev20261215，修复 NumPy 2.3.5 typing 问题，并解除了对 NumPy 1.26.4 的版本强制限制。
* **#26380 [v0.34.0]**：回移 Qwen3.8-Flash-Next TP2 相关补丁，修复 `Qwen4Exp` 在线权重重载和 level-2 休眠问题，并补充了相关测试覆盖。

**性能优化**
* **#26379 [Ops]**：为 dense `AscendSiluAndMul` 新增 2D 分块 Triton SwiGLU kernel，以提升 BF16/FP16 MLP 激活计算的效率。
* **#26378**：优化解码请求索引的时序，将其在 DP 协调之前提前异步排队，以减少等待延迟。
* **#26377**：缓存 Qwen4Exp 解码阶段的 persistent buffer views（基于 padded row count 等维度作为键），优化混合批次处理的性能。

**维护与同步**
* **#26385 / #26382**：同步适配 vLLM 主分支代码（推进至 12 月 16 日快照），当前发布版本维持在 `v0.35.0`。
* **#26384 / #26383 [撤销]**：撤销在 CI 镜像中安装 12 月 14 日 CANN ops-transformer 子包的更改。

### 🚀 Release
* **近期无新版本发布**。
* *注*：当前主干版本保持为 `v0.35.0`，同时有多个针对 `v0.34.0` 的修复与补丁正在合入。

---

## 🐛 Issues

### #26386 — [[Performance]: Investigate redundant index copies in Qwen4Exp Union GBSA prefill on Ascend A3](https://github.com/vllm-project/vllm-ascend/issues/26386)
- **作者**: hwrenxi  **时间**: 2026-12-16 01:44 CST
- **摘要**: ### Proposal to improve performance  Could we avoid repacking block IDs before `union_sparse_gen` in the Qwen4Exp Union GBSA prefill path on Ascend A3 (910C)?  In [`_cann_union_inputs`](https://github.com/vllm-project/vllm-ascend/blob/4c69fe4499566ad149efc28fe07ff94d6c984e9f/vllm_ascend/models/qwen4…

## 🔀 Pull Requests

### #26387 — [[BugFix][DeepSeek V4.1] Skip MegaMHC for masked MC2 full graphs](https://github.com/vllm-project/vllm-ascend/pull/26387)
- **作者**: linfeng-yuan  **时间**: 2026-12-16 02:08 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  On DeepSeek V4.1, MC2 combine can leave inactive rows unwritten during full graph replay. If those rows contain NaNs, DeepGEMM MegaMHC can propagate them to valid tokens in the same tile. We observed this with both FlashMLA and CANNBotDSL on Ascend 950. In on…

### #26385 — [[Misc] Main2main 1216](https://github.com/vllm-project/vllm-ascend/pull/26385)
- **作者**: zhao-stack  **时间**: 2026-12-16 01:32 CST
- **标签**: module:tests, module:ops, main2main
- **摘要**: ### What this PR does / why we need it?  Advance the verified vLLM main commit to the December 16, 01:00 Asia/Shanghai snapshot. The release stays at `v0.35.0`.  - **Full PR** against Ascend `4c69fe4499566ad149efc28fe07ff94d6c984e9f` covers [ebf0f0c0 → c5e0ae88](https://github.com/vllm-project/vllm/…

### #26384 — [[Revert] Revert "[CI] Install December 14 CANN ops-transformer subpackages in images" (#26335)](https://github.com/vllm-project/vllm-ascend/pull/26384)
- **作者**: vllm-ascend-ci  **时间**: 2026-12-16 01:29 CST
- **摘要**: Revert of PR #26335 (merged onto `main`).  Original PR: #26335 Original author: @underfituu Merge commit: `92f36583a9c2885fc21ad58f8569ce1850117834`  --- ### What this PR does / why we need it?  Install the December 14, 2026 CANN 9.3.0 ops-transformer subpackages in the Ubuntu and openEuler images f…

### #26383 — [Revert "[CI] Install December 14 CANN ops-transformer subpackages in images"](https://github.com/vllm-project/vllm-ascend/pull/26383)
- **作者**: LQDLove  **时间**: 2026-12-16 01:28 CST
- **摘要**: Reverts vllm-project/vllm-ascend#26335 - vLLM main: https://github.com/vllm-project/vllm/commit/ebf0f0c00ceaff5d77d097b8aedd73dfe8d06c71

### #26382 — [[Misc]feat: adapt to vLLM main (4a9da59f)](https://github.com/vllm-project/vllm-ascend/pull/26382)
- **作者**: submitter-dev  **时间**: 2026-12-16 01:12 CST
- **标签**: module:tests, module:ops, merge-conflicts
- **摘要**: ### What this PR does / why we need it?  Adapt vllm-ascend to vLLM main commits up to December 14.  ### Changes  | Files | Upstream vLLM change | vllm-ascend adaptation | |-------|---------------------|------------------------| | `vllm_ascend/core/kv_cache_config_builder.py`<br>`vllm_ascend/distribu…

### #26381 — [[BugFix][v0.34.0] Upgrade triton-ascend to 3.6.0+dev20261215 and fix NumPy 2.3.5 typing](https://github.com/vllm-project/vllm-ascend/pull/26381)
- **作者**: tangdafu  **时间**: 2026-12-16 01:08 CST
- **标签**: documentation, ci/build, module:tests, module:core, module:quantization, recipe
- **摘要**: ### What this PR does / why we need it?  This restores the Triton Ascend upgrade from #25849 after its rollback in #26374. The previous wheel required NumPy 1.26.4. The new wheel leaves NumPy unpinned, so a fresh lint image can retain NumPy 2.3.5 even when an incremental install keeps 1.26.4. That e…

### #26380 — [[BugFix][CI][v0.34.0] Backport Qwen3.8-Flash-Next TP2 unpacked IPC coverage (#21697)](https://github.com/vllm-project/vllm-ascend/pull/26380)
- **作者**: Windfeng8  **时间**: 2026-12-16 01:00 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Backport #21697 (`e99fa79ab`) to `releases/v0.34.0` to fix `Qwen3.8-Flash-Next` (`Qwen4Exp`) online weight reload and level-2 sleep issues and add TP2 unpacked IPC weight-transfer E2E coverage on `vllm==0.34.0`:  - Add TP2 unpacked IPC weight-transfer coverag…

### #26379 — [[Performance][Ops] Add tiled Triton SwiGLU kernel for dense AscendSiluAndMul](https://github.com/vllm-project/vllm-ascend/pull/26379)
- **作者**: diaochengxi  **时间**: 2026-12-16 00:48 CST
- **标签**: documentation, module:tests, module:ops
- **摘要**: ### What this PR does / why we need it?  Adds a 2D tiled Triton SwiGLU kernel (`vllm_ascend/ops/triton/activation/swiglu.py`) and uses it in `AscendSiluAndMul.forward_oot` for dense BF16/FP16 MLP activations, replacing the CANN `SwiGlu` operator (`torch_npu.npu_swiglu`) on the hot path.  **Functiona…

### #26378 — [[Performance] Stage decode request indices before DP coordination](https://github.com/vllm-project/vllm-ascend/pull/26378)
- **作者**: Lethobenthos20  **时间**: 2026-12-16 00:40 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Queue the asynchronous request-index copy after local ordering and before graph dispatch and DP coordination. Consume it only for the identical NumPy mapping and clear the reference. Skip early staging for dummy batches, PCP, prefill and DP size one. Collecti…

### #26377 — [[Performance] Cache persistent Qwen GDN decode views](https://github.com/vllm-project/vllm-ascend/pull/26377)
- **作者**: Lethobenthos20  **时间**: 2026-12-16 00:40 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Cache nine views of persistent buffers for all-speculative Qwen4Exp decode. Key by the padded row count, token count and backing tensor identities. Mixed batches, prefills and overflow retain the existing allocation path. Kernels still populate values on each…
