# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-12-30 15:04 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm-ascend** 最近动态的中文摘要：

### 🟢 Issue 动态
*   **支持 Ascend NPU 上的 vLLM WeightVault 用于 L5 热重启 (#29434)**
    提交了一个 RFC 提案，计划在 Ascend 平台集成 WeightVault 功能，以支持 L5 级别的热重启。此举旨在让引擎在保持相同配置的情况下高效重启。

### 🔵 PR 动态

**1. Bug 修复**
*   **Qwen4 生成提示修复 (#29435)**：修复了 Qwen4 开启思考模式时生成提示词末尾 `<think>` 标签后缺少换行符的问题，该问题曾影响 IFEval 测试中的推理启动。
*   **A5 算子编译失败修复 (#29432, #29425)**：修复了由于 12 月新版 Blaze 头文件更新，导致 A5 基础镜像构建时 GMM SwiGLU OAI MX（涉及 MXFP4/MXFP8）编译失败的问题。

**2. 性能优化**
*   **量化计算性能提升 (#29430)**：针对 `N=6144` 的 decode projections，改用 NK-NZ MXFP8 QBMM 布局。解决了 Ascend 950DT 上 `QuantBatchMatmulV3` 启动 Cube blocks 数量不足的问题，提升计算资源利用率。
*   **EPLB 权重回写优化 (#29429)**：对异步 EPLB（专家负载均衡）的权重回写过程进行批处理优化，并引入按层地址注册机制，替代了原来逐 tensor 和逐 slot 提交 `copy_` 的低效方式。

**3. 文档更新**
*   **A2 Memcache 配置对齐 (#29428, #29431, #29433)**：更新了 A2 1M Memcache KV Cache Pool 示例，使其与基于 1214 W4A8 checkpoint 实际验证过的配置对齐，并将该文档更新回传至 `v0.34.0` 和 `v0.35.0rc` 分支。
*   **MemFabric RoCE 配置文档 (#29426, #29427)**：在 Memcache 指南中补充了启动前的环境变量设置说明（`MF_HYBM_RDMA_USE_HCOMM=1` 和 `MF_HYBM_RDMA_SWAP_SPACE_SIZE=128`），并回传至 `v0.34.0` 分支。

### 🏷️ Release 动态
*   近期无新的 Release 版本发布。

---

## 🐛 Issues

### #29434 — [[RFC]: Support vLLM WeightVault on Ascend NPU for L5 warm restarts](https://github.com/vllm-project/vllm-ascend/issues/29434)
- **作者**: wang6788  **时间**: 2026-12-30 15:01 CST
- **标签**: RFC
- **摘要**: ### Motivation.  I'd like to take on the Ascend integration of WeightVault for L5 warm restarts under #26421 (Pillar B), building on #19497 and #19805.  RSI runs often restart the engine with the same checkpoint and weight layout. Upstream vllm-project/vllm#76924 moved weight loading into the engine…

## 🔀 Pull Requests

### #29435 — [[BugFix][Qwen4] Append a newline after <think> in generation prompts](https://github.com/vllm-project/vllm-ascend/pull/29435)
- **作者**: sustech-lz  **时间**: 2026-12-30 15:02 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Qwen4's native chat encoder ends a thinking-enabled generation prompt at `<think>`. In a paired IFEval experiment on Qwen4-35B-A3B, starting reasoning on the next line improved strict prompt-level pass@1 by **8.13 percentage points**. The trade-off was **51.7…

### #29433 — [[Doc] Align A2 1M Memcache pool example with validated configuration (v0.35.0rc)](https://github.com/vllm-project/vllm-ascend/pull/29433)
- **作者**: hansonchenmin  **时间**: 2026-12-30 15:00 CST
- **标签**: documentation
- **摘要**: ## What this PR does  Backports the A2 1M Memcache KV Cache Pool example update to `releases/v0.35.0rc`.  Updates section 5.4.3 (A2) to the configuration validated on A2 with the 1214 W4A8 checkpoint:  - **Prefill**: `--gpu-memory-utilization 0.96` with automatic KV (drops `--kv-cache-memory-bytes 4…

### #29432 — [[BugFix][A5] Fix GMM SwiGLU OAI MX compilation with newer Blaze headers](https://github.com/vllm-project/vllm-ascend/pull/29432)
- **作者**: 845473182  **时间**: 2026-12-30 15:00 CST
- **摘要**: ### What this PR does / why we need it?  All four A5 base image builds in [nightly run #418](https://github.com/vllm-project/vllm-ascend/actions/runs/52509442631) failed while testing #29293. The December 29 ops-transformer package checks `BlockEpilogue::ENABLE_SMOOTH_SCALE` in `kernel_qgmm_swiglu_m…

### #29431 — [[Doc] Align A2 1M Memcache pool example with validated configuration (v0.34.0)](https://github.com/vllm-project/vllm-ascend/pull/29431)
- **作者**: hansonchenmin  **时间**: 2026-12-30 15:00 CST
- **标签**: documentation
- **摘要**: ## What this PR does  Backports the A2 1M Memcache KV Cache Pool example update to `releases/v0.34.0`.  Updates section 5.3.3 (A2) to the configuration validated on A2 with the 1214 W4A8 checkpoint:  - **Prefill**: `--gpu-memory-utilization 0.96` with automatic KV (drops `--kv-cache-memory-bytes 490…

### #29430 — [[Performance][Quantization] Use NK-NZ MXFP8 QBMM layout for N=6144 decode projections](https://github.com/vllm-project/vllm-ascend/pull/29430)
- **作者**: U1stRsouland  **时间**: 2026-12-30 15:00 CST
- **标签**: documentation, module:tests, module:core, module:quantization
- **摘要**: ### What this PR does / why we need it?  **Purpose.** Profiling on Ascend 950DT shows that `QuantBatchMatmulV3` for the MXFP8 projections with `N=6144` launches only 24 Cube blocks on a 32-AIC device. The issue appears in both the 8bs (`M=56/64`) and 11bs (`M=77/88`) TP1/DP32 decode traces for `K in…

### #29429 — [[Performance][EPLB] Batch expert weight writeback with per-layer address registration](https://github.com/vllm-project/vllm-ascend/pull/29429)
- **作者**: Liamup777  **时间**: 2026-12-30 14:59 CST
- **标签**: module:tests, module:ops
- **摘要**: ### What this PR does / why we need it?  Asynchronous EPLB writes staged weights back to the live experts on the foreground stream. The upstream NPU path submits one `copy_` per tensor and slot. In a Qwen3.5-397B layer with 58 changed slots and four tensors per slot, this produces 232 copies.  This …

### #29428 — [[Doc] Align A2 1M Memcache pool example with validated configuration](https://github.com/vllm-project/vllm-ascend/pull/29428)
- **作者**: hansonchenmin  **时间**: 2026-12-30 14:56 CST
- **标签**: documentation
- **摘要**: ## What this PR does  Updates the A2 part of section 5.4.3 (1P1D Memcache KV Cache Pool) to the configuration validated on A2 with the 1214 W4A8 checkpoint.  - **Prefill**: `--gpu-memory-utilization 0.96` with automatic KV (drops `--kv-cache-memory-bytes 4900000000`), `HCCL_BUFFSIZE=128`, AIV expans…

### #29427 — [[Doc][v0.34.0] Document MemFabric HCOMM and swap settings for Memcache device RoCE](https://github.com/vllm-project/vllm-ascend/pull/29427)
- **作者**: zouyida2052  **时间**: 2026-12-30 14:55 CST
- **标签**: documentation
- **摘要**: ### What this PR does / why we need it?  The Memcache guide now shows how to set `MF_HYBM_RDMA_USE_HCOMM=1` together with `MF_HYBM_RDMA_SWAP_SPACE_SIZE=128` before launching workers and standalone providers. A zero swap size can prevent remote A5 device RDMA initialization. The guide distinguishes t…

### #29426 — [[Doc] Document MemFabric HCOMM and swap settings for Memcache device RoCE](https://github.com/vllm-project/vllm-ascend/pull/29426)
- **作者**: zouyida2052  **时间**: 2026-12-30 14:55 CST
- **标签**: documentation, fast-track
- **摘要**: ### What this PR does / why we need it?  The Memcache guide now shows how to set `MF_HYBM_RDMA_USE_HCOMM=1` together with `MF_HYBM_RDMA_SWAP_SPACE_SIZE=128` before launching workers and standalone providers. A zero swap size can prevent remote A5 device RDMA initialization. The guide distinguishes t…

### #29425 — [[BugFix][Ops] Fix A5 GmmSwigluOaiMxQuant compilation with newer Blaze headers](https://github.com/vllm-project/vllm-ascend/pull/29425)
- **作者**: Foriv  **时间**: 2026-12-30 14:54 CST
- **摘要**: ### What this PR does / why we need it?  The [A5 image build for #29293](https://github.com/vllm-project/vllm-ascend/actions/runs/52509442631/job/162953307749) fails for both MXFP4 and MXFP8. The newer Blaze kernel in the December 29 ops-transformer package checks `BlockEpilogue::ENABLE_SMOOTH_SCALE…
