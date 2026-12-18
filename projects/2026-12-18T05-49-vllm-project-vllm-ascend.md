# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-12-18 13:49 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm-ascend** 最近动态的中文摘要：

### 🐛 Issue 摘要
- **#26959 [Bug]**: 在 Ascend A3 硬件下，使用 EP8 和 EP16 进行阶梯压测时，MTP 预填充阶段的 `dispatch_ffn_combine` 因申请 898 MiB 显存失败导致程序退出（相关版本：vLLM 0.34.0）。

### 🔧 Pull Request 摘要
**性能与新特性**
- **#26956**: **[Qwen3.8-Flash]** 支持跨 QSA 预填充、GBSA 及 HC 的批处理不变性，修复同一请求因分配不同 KV 组/边界/物理页导致结果不一致的问题。
- **#26961**: **[SpecDecode]** 为 DFlash2 分组卷积新增 Ascend 原生的零聚合 Triton kernel。
- **#26964**: **[SpecDecode]** 为 `AscendQwen4ExpMTP` 实现本地 argmax 归约 (`get_top_tokens`)。
- **#26966**: **[v0.35.0/MRV2]** 优化 MoE drafting 流程，在无每步 DP all-reduce 的情况下保持锁步状态，修复了之前 DP>1 且启用 EP 时被无条件跳过的问题。

**CI 与测试优化**
- **#26965**: 修复 AI Review 切换机器人后导致的审查线程无法关闭和 pass 标签陈旧问题。
- **#26960 / #26962**: 针对单节点 `DeepSeek_V4_Flash_A5` 夜间测试环境，分别提供加载 `/etc/hixlep` 端点以及在 PD 分离前通过 PEER2PEER 生成 HIXL 表的解决方案。
- **#26957** **[v0.34.0]**: 将 `MiniMax-M3-W8A8-A3-EAGLE3` 的 HCCL 连接超时时间从 120 秒提升至 600 秒。

**文档与构建更新**
- **#26963**: 新增 `Qwen3.6-35B-A3B` 在 A3 上的 PD 分离教程，涵盖双 Prefill 实例配置、MemCache pooling、CANN/ATB shell 初始化及 W4A8C8 配置。
- **#26958** **[v0.35.0rc]**: 将 6 个预编译 A5 `deep-build` 算子 wheel 及 JIT 缓存升级至 p1 版本。

### 🚀 Release 摘要
- 本周期内无新版本发布。

---

## 🐛 Issues

### #26959 — [[Bug]: [A3] EP8 和 EP16 阶梯压测时，MTP 预填充调用 dispatch_ffn_combine 均因申请 898 MiB 显存失败而退出](https://github.com/vllm-project/vllm-ascend/issues/26959)
- **作者**: angleseeker  **时间**: 2026-12-18 12:06 CST
- **标签**: bug, advanced-features, mtp/speculative-decode
- **摘要**: ### Your current environment  - **硬件**　Ascend A3。A 组为 4 卡 8 Die，B 组为 8 卡 16 Die。两组故障逻辑设备均报告总显存 61.27 GiB。 - **版本**　vLLM 0.34.0，Python 3.12.13，V2 Model Runner，BF16。vLLM-Ascend 推定为 [0.34.0rc1](https://github.com/vllm-project/vllm-ascend/releases/tag/v0.34.0rc1)。两组首个异常栈中各有 9 个 `vllm_ascend` 栈帧，文件、行号和对应…

## 🔀 Pull Requests

### #26966 — [[Performance][v0.35.0][MRV2] Keep lockstep MoE drafting without per-step DP all-reduce on KV consumers](https://github.com/vllm-project/vllm-ascend/pull/26966)
- **作者**: GDzhu01  **时间**: 2026-12-18 13:16 CST
- **标签**: module:tests, module:core, ready-precise
- **摘要**: ﻿### What this PR does / why we need it?  PR #25736 added an unconditional `return False` in `should_skip_allreduce_across_dp_group(..., includes_draft_vote=True)` whenever `DP > 1`, `EP` is enabled, and the drafter is a MoE model (e.g., DeepSeek-V4.1 DSpark). While this prevented deadlocks when one…

### #26965 — [[CI] Fix AI Review thread resolution and stale pass labels](https://github.com/vllm-project/vllm-ascend/pull/26965)
- **作者**: MrZ20  **时间**: 2026-12-18 12:36 CST
- **标签**: documentation, ai-review, ai-review-passed
- **摘要**: ### What this PR does / why we need it?  Fixes #26899.  After AI Review switched to `github-actions[bot]` in #26730, GitHub rejected requests to close review threads. #26908 kept reviews and waivers from failing, but the threads stayed open.  This PR restores automatic thread resolution and improves…

### #26964 — [[Performance][SpecDecode] Support local argmax reduction (get_top_tokens) in AscendQwen4ExpMTP](https://github.com/vllm-project/vllm-ascend/pull/26964)
- **作者**: pbhfcycssjlmm  **时间**: 2026-12-18 12:28 CST
- **标签**: module:tests
- **摘要**: ### What this PR does  Implements `AscendQwen4ExpMTP.get_top_tokens(self, hidden_states, spec_step_idx=0)` in `vllm_ascend/models/qwen4_exp/mtp.py` (matching `Glm5NextMTP.get_top_tokens` in `vllm_ascend/models/glm5next/mtp.py` and the NVIDIA counterpart in vllm-project/vllm#65836), enabling `use_loc…

### #26963 — [[Doc] Document Qwen3.6 A3 PD with two Prefill instances and MemCache pooling](https://github.com/vllm-project/vllm-ascend/pull/26963)
- **作者**: Jingluo-nan  **时间**: 2026-12-18 12:27 CST
- **标签**: documentation
- **摘要**: ### What this PR does / why we need it?  Forward-ports the English Qwen3.6-35B-A3B tutorial from #26828 at commit `77e55938d` to `main`.  - Document CANN and ATB shell initialization and the A3 W4A8C8 checkpoint. - Group the 950DT and A3 PD examples into hardware tabs and preserve legacy links. The …

### #26962 — [[CI] Generate DeepSeek V4 Flash A5 HIXL tables before the PD split with PEER2PEER](https://github.com/vllm-project/vllm-ascend/pull/26962)
- **作者**: xiaogan1998-dafeiyu  **时间**: 2026-12-18 12:24 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  This is the dynamic alternative to #26960 for the single-node `DeepSeek_V4_Flash_A5` nightly in #23317. Once the PCP4 prefill and DP4 decode workers receive separate device masks, each group can miss direct links to the other group. A switch-plane record with…

### #26961 — [[Performance][SpecDecode] Add zero-gather Ascend Triton kernel for DFlash2 grouped conv](https://github.com/vllm-project/vllm-ascend/pull/26961)
- **作者**: pbhfcycssjlmm  **时间**: 2026-12-18 12:20 CST
- **标签**: documentation, module:tests, module:ops
- **摘要**: ### What this PR does  Adds an Ascend-native zero-gather Triton kernel (`vllm_ascend/ops/triton/spec_decode/dflash2_grouped_conv.py`) for DFlash2 two-tap grouped convolution and wires `vllm_ascend/models/qwen3_dflash2.py` (`DFlashGroupedConv._convolve`) to dispatch to it, with automatic fallback to …

### #26960 — [[CI] Load /etc/hixlep endpoints for the DeepSeek V4 Flash A5 PD nightly](https://github.com/vllm-project/vllm-ascend/pull/26960)
- **作者**: xiaogan1998-dafeiyu  **时间**: 2026-12-18 12:18 CST
- **标签**: module:tests, nightly-failure
- **摘要**: ### What this PR does / why we need it?  This is the runner-provisioned alternative for the single-node `DeepSeek_V4_Flash_A5` nightly in #23317. The test uses one eight-NPU A5 runner, with PCP4 for prefill and DP4 for decode. Once each service sees only its four devices, local HIXL discovery can mi…

### #26958 — [[Misc][v0.35.0rc] Bump A5 deep-build wheels and JIT cache to p1](https://github.com/vllm-project/vllm-ascend/pull/26958)
- **作者**: QwertyJack  **时间**: 2026-12-18 12:04 CST
- **标签**: ci/build
- **摘要**: ### What this PR does / why we need it?  Update the 6 prebuilt `deep-build` operator wheels and precompiled A5 JIT cache pinned on `releases/v0.35.0rc` (`Dockerfile.a5`, `Dockerfile.a5.openEuler`, and `.github/workflows/_selected_tests.yaml`) to the unified `p1` patch revision (`vllm-ascend/deep-bui…

### #26957 — [[CI][v0.34.0] Raise the MiniMax-M3 W8A8 A3 EAGLE3 HCCL connect timeout to 600s](https://github.com/vllm-project/vllm-ascend/pull/26957)
- **作者**: yingyingzizi  **时间**: 2026-12-18 12:02 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Set `HCCL_CONNECT_TIMEOUT` from 120 to 600 seconds only for `MiniMax-M3-W8A8-A3-EAGLE3` on `releases/v0.34.0`. Keep `HCCL_EXEC_TIMEOUT` and all other settings unchanged.  The [nightly job](https://github.com/vllm-project/vllm-ascend/actions/runs/50112598964/j…

### #26956 — [[Feature][Qwen3.8-Flash] Support batch invariance across QSA prefill, GBSA and HC](https://github.com/vllm-project/vllm-ascend/pull/26956)
- **作者**: yeyunu  **时间**: 2026-12-18 11:58 CST
- **标签**: documentation, module:tests, module:ops, module:core
- **摘要**: ### What this PR does / why we need it?  The same Qwen3.8-Flash request can select different KV groups during prefill, use different GBSA reduction boundaries or physical KV pages, and produce different HyperConnection outputs when its batch companions change.  This draft brings #21935 (`8bed1e23b`)…
