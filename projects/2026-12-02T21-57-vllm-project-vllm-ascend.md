# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-12-03 05:57 CST

## AI 总结

# vllm-ascend 仓库动态摘要（截至 2026-12-02）

---

## Issue（5 个，均为 Bug）

| 编号 | 关键问题 |
|------|----------|
| #24377 | **Mooncake KV Pool**：逐层发送失败会关闭活跃的 GET 会话，影响混合 block-key 池化 + prefetch 场景 |
| #24376 | **容错机制失效**：Model Runner V2 + 异步调度下，Runtime Guard 绕过了异步采样输出的设备故障恢复流程 |
| #24375 | **A5 GLM-5.3 W8A8C8-mxfp8 decode 死锁**：首个真实请求触发 `NPUGraph.replay` 永久挂死，AICore 99% 空转内核死循环 |
| #24371 | **LoRA 精度不一致**：Ascend 910B2 上 BF16 K-only LoRA 的 raw logprobs 在 eager 与 ACLGraph 模式间存在偏差 |
| #24368 | **Engram 内存泄漏**：共享 UVA 初始化在集合通信失败时未释放映射，影响同节点 Engram / Qwen PLE |

---

## PR（10 个）

### 🚀 新特性
- **#24374**：为 GLM-5-Next indexer 新增可选的 **Ascend 原生 DeepSelect TopK 适配器**，通过 `vllm_ascend/ops/deep_select.py` 实现 Triton 索引器调度
- **#24372**：新增独立的 **A5 TileLang GDN RecoverSSM 内核**（verify / plan / compact / commit 四个算子），作为纯张量模块解耦

### ♻️ 重构
- **#24373**：接入**多模型 GDN RecoverSSM 框架**，支持 Qwen3.8 Flash Next / Qwen4Exp / Qwen3.6-35B-A3B / Qwen3.5-397B-A17B，Qwen4Exp 特有逻辑隔离
- **#24362**：将 `gather_ssm_states`、`scatter_ssm_states_`、`gather_initial_states` 三个 Mamba 状态操作**统一复用一个 Triton 内核**

### 🐛 Bug 修复
- **#24370**：将 compressed-tensors 的逐层 `group_size` 正确传递给 `AscendW4A16FusedMoEMethod`，修复 MoE 量化方案配置缺失
- **#24366**：修复 **Qwen4 KV Offload** 中 packed cache pages 被错误截断的问题（K 的 64 KiB 载荷非物理连续）
- **#24365**：Model Runner V2 进入未量化 A5 MTP 专家层时，**回退到普通 MoE 通信方式**而非 FUSED_MC2
- **#24363**：修复 Ascend ModelSlim 检查点中 Qwen3.5/Qwen3-Next **shared_expert_gate 以 W8A8_DYNAMIC 存储**但上游按非量化构建的加载问题

### 📄 文档 / 发布
- **#24364**：刷新 **Kimi K3.1 Pro 950DT 部署配置**，对齐 0.34 部署脚本
- **#24369**：**准备 v0.34.0rc1 发布**（详见下方）

---

## Release

### 📦 v0.34.0rc1（发布准备中，PR #24369）

- **对齐上游 vLLM v0.34.0**
- 位于 `releases/v0.34.0` 分支，从 #23583 同步
- 版本说明涵盖 **DeepSeek** 相关更新（原文截断）
- 当前为 rc1 预发布阶段，正式版待后续发布

---

### 总体趋势

本日活动集中在 **多模型 GDN RecoverSSM 框架化** 与 **A5（950DT）平台适配** 两大方向，同时暴露了多个关键 Bug：Mooncake 会话管理、异步容错恢复、NPUGraph 死锁、LoRA 精度偏差等。版本节奏上正推进至 **v0.34.0rc1**，与上游 vLLM 同步。

---

## 🐛 Issues

### #24377 — [[Bug][KV Pool] Layerwise send failure can close an active Mooncake GET session](https://github.com/vllm-project/vllm-ascend/issues/24377)
- **作者**: do420  **时间**: 2026-12-03 04:45 CST
- **摘要**: ### Environment  vLLM Ascend main `235cbb71af8b235a80798494d118dafb88253ac6`, pinned vLLM `c410543d9ffff03f5f6c4a8c0ae1d3ad082c4a15`, Mooncake block-key hybrid layerwise pooling with prefetch enabled.  ### Reproduction  Using the CPU fixture in `test_mooncake_hybrid.py`, start a prefix hit and block…

### #24376 — [[Bug]: Runtime Guard bypasses fault recovery for asynchronous sampling output](https://github.com/vllm-project/vllm-ascend/issues/24376)
- **作者**: do420  **时间**: 2026-12-03 04:20 CST
- **标签**: architecture-features, post-processing
- **摘要**: With Model Runner V2, async scheduling, and `--enable-fault-tolerance`, a device error surfaced by the async copy event should mark the worker faulted and reset its device. When Runtime Guard's sample hooks wrap the result on the output rank, the executor reports the error but skips that worker quar…

### #24375 — [[Bug]: A5 GLM-5.3-W8A8C8-mxfp8 decode 侧首个真实请求触发 NPUGraph.replay 永久挂死（AICore 99% 空转内核死循环）](https://github.com/vllm-project/vllm-ascend/issues/24375)
- **作者**: xuyucheng220  **时间**: 2026-12-03 02:21 CST
- **标签**: glm5, llm-model
- **摘要**: # Issue 草稿（提请用户审核，勿直接提交）  ## 标题 [Bug]: A5 GLM-5.3-W8A8C8-mxfp8 decode 侧首个真实请求触发 NPUGraph.replay 永久挂死（AICore 99% 空转内核死循环）  ## 正文  ### 环境  ```text 硬件                 : Atlas A5 / Ascend 950DT, 4机 (P0/P1 prefill + D0/D1 decode, 每机8卡) 镜像                 : quay.nju.edu.cn/ascend/vllm-ascend:nightly-main-…

### #24371 — [BF16 K-only LoRA raw logprobs differ between eager and ACLGraph on Ascend 910B2](https://github.com/vllm-project/vllm-ascend/issues/24371)
- **作者**: Caelora000  **时间**: 2026-12-03 01:01 CST
- **摘要**: ## Environment  Ascend 910B2, CANN 9.2.1, aarch64, Python 3.12, torch 2.10.0+cpu, torch-npu 2.10.0.post7, vLLM 0.30.0+empty and vLLM-Ascend 0.30.0. Unquantized Qwen3-1.7B BF16, TP1, one rank-16 K-only adapter. The public fixture generates its own nonzero BF16 factors and eight raw token prefixes. Th…

### #24368 — [[Bug][Engram] Shared UVA initialization leaks its mapping when a collective fails](https://github.com/vllm-project/vllm-ascend/issues/24368)
- **作者**: do420  **时间**: 2026-12-02 23:48 CST
- **摘要**: ### Environment  vLLM Ascend main `b55f6b05f3313d2c5c54ab01df2d7e11632ceee7` with vLLM `c410543d9ffff03f5f6c4a8c0ae1d3ad082c4a15`. This affects `SharedUvaBuffer` in the same-node Engram and Qwen PLE host-offload paths.  ### Reproduction  1. Start a two-rank Gloo group. On rank 0, construct `SharedUv…

## 🔀 Pull Requests

### #24374 — [[Feature] Add optional Ascend DeepSelect TopK adapter for GLM-5-Next indexer](https://github.com/vllm-project/vllm-ascend/pull/24374)
- **作者**: Liuchenbing-2026  **时间**: 2026-12-03 01:07 CST
- **摘要**: ### What this PR does / why we need it?  Adds an optional native Ascend `DeepSelect` TopK adapter (`vllm_ascend/ops/deep_select.py`) and wires `glm5_next_lightning_indexer_triton` to dispatch through it when the optional `deep_select` package is installed and input constraints are met, falling back …

### #24373 — [[Refactor] Wire multi-model GDN RecoverSSM framework and Qwen4Exp isolation](https://github.com/vllm-project/vllm-ascend/pull/24373)
- **作者**: zsponly  **时间**: 2026-12-03 01:06 CST
- **摘要**: ## Purpose  Wire multi-model GDN RecoverSSM support (**Qwen3.8 Flash Next / Qwen4Exp**, **Qwen3.6-35B-A3B**, **Qwen3.5-397B-A17B**) with minimal common-layer diff and clean isolation of Qwen4Exp-specific logic inside `vllm_ascend/models/qwen4_exp/`.  - **Minimal common diff (+64/-6 lines across 9 co…

### #24372 — [[Feature][Ops] Add standalone A5 TileLang GDN RecoverSSM kernels](https://github.com/vllm-project/vllm-ascend/pull/24372)
- **作者**: zsponly  **时间**: 2026-12-03 01:06 CST
- **摘要**: ## Purpose  Add standalone Ascend A5 TileLang kernels for GDN RecoverSSM (`verify`, `plan`, `compact`, `commit`) as a pure tensor-only operator module (`vllm_ascend/ops/tilelang_recoverssm/`), decoupled from framework context classes so it can be reviewed and merged independently of the framework in…

### #24370 — [[BugFix][Quantization] Forward compressed-tensors W4A16 group_size to MoE scheme](https://github.com/vllm-project/vllm-ascend/pull/24370)
- **作者**: ApacheWang  **时间**: 2026-12-03 00:54 CST
- **标签**: module:tests, module:quantization
- **摘要**: ### What this PR does / why we need it?  Forward the per-layer `weight_quant.group_size` from `AscendCompressedTensorsConfig._create_scheme_for_layer_type()` into `AscendW4A16FusedMoEMethod`, so compressed-tensors W4A16 checkpoints with non-default group sizes (for example `group_size=128` declared …

### #24369 — [[v0.34.0][Doc][Misc] Prepare v0.34.0rc1 release](https://github.com/vllm-project/vllm-ascend/pull/24369)
- **作者**: weiguihua2  **时间**: 2026-12-03 00:42 CST
- **摘要**: ### What this PR does / why we need it?  Prepare v0.34.0rc1 release information on `releases/v0.34.0` (synced from #23583), aligned with upstream vLLM v0.34.0.  - Add v0.34.0rc1 release notes for **DeepSeek-V4.1-Flash** and **Kimi-K3.1-Pro** in `docs/source/user_guide/release_notes.md`, covering hig…

### #24366 — [[BugFix][KV Offload] Preserve Qwen4 packed cache pages](https://github.com/vllm-project/vllm-ascend/pull/24366)
- **作者**: voidAlex  **时间**: 2026-12-02 23:07 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Qwen4 QSA exposes K and V as separate 128-token kernel-page views. A manager block contains multiple adjacent K/V pairs, so K's 64 KiB payload is not the physical page stride. The generic split-cache path tried to coalesce K alone and failed registration with…

### #24365 — [[BugFix][MoE] Preserve A5 fallback for unquantized MTP experts](https://github.com/vllm-project/vllm-ascend/pull/24365)
- **作者**: kitaikuyo421esfj-hub  **时间**: 2026-12-02 22:50 CST
- **标签**: module:tests, module:ops, module:core
- **摘要**: ### What this PR does / why we need it?  When Model Runner V2 enters an unquantized A5 MTP expert layer with the target model's FUSED_MC2 context, select the ordinary MoE communication method for that layer and keep the forward context in sync. Cap ordinary MC2 to its own dispatch limit. Quantized t…

### #24364 — [[Doc] Refresh Kimi K3.1 Pro 950DT deployment configurations](https://github.com/vllm-project/vllm-ascend/pull/24364)
- **作者**: MAyang38  **时间**: 2026-12-02 22:20 CST
- **标签**: documentation
- **摘要**: ### What this PR does / why we need it?  The A5 (950DT Products) examples in Chapter 5 of the Kimi K3.1 Pro tutorial have drifted from the supplied 0.34 deployment scripts.  - Align the basic and 1M Prefill/Decode templates with the same reference configuration: maximum length 1048576, ReplaySSM, Pr…

### #24363 — [[BugFix] Load quantized Qwen3.5 shared-expert gates on Ascend](https://github.com/vllm-project/vllm-ascend/pull/24363)
- **作者**: Jingluo-nan  **时间**: 2026-12-02 22:18 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it? Ascend ModelSlim checkpoints may store Qwen3.5/Qwen3-Next `shared_expert_gate` as W8A8_DYNAMIC (including MTP), while upstream constructs that linear with `quant_config=None`. This makes weight loading fail on `shared_expert_gate.weight_scale` or `weight_offse…

### #24362 — [[Refactor] Share the Triton indexed-row kernel across Mamba state operations](https://github.com/vllm-project/vllm-ascend/pull/24362)
- **作者**: ShyRa1n  **时间**: 2026-12-02 22:13 CST
- **标签**: module:ops
- **摘要**: ### What does this PR do?  Share one Triton kernel across `gather_ssm_states`, `scatter_ssm_states_`, and `gather_initial_states`. All three operations copy independent tiles of indexed state rows. The wrappers retain their block sizes, launch configuration, dtype handling and CPU fallback where app…
