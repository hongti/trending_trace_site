# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-12-29 15:36 CST

## AI 总结

以下是 **vllm-project/vllm-ascend** 仓库近期动态的中文摘要：

### 📋 Issue 活动归纳
* **EPLB 路线图规划**：提出了关于 2027 年第一季度 EPLB（Expert Parameter Load Balancing）路线图的 RFC（#29238），作为 vLLM Ascend 整体规划的一部分，旨在提前布局下一阶段的负载均衡能力。

### 🔧 PR 活动归纳
近期 PR 主要集中在**性能优化、模型重构、新特性支持以及缺陷修复**，重点围绕 Qwen3/3.5/4、DeepSeek-V4.1-Flash 及 GLM-5.3-Flash 展开：

* **性能优化**
  * **KV Cache / Attention 优化**：引入可选的 DFlash 单池压缩与全块前缀匹配（#29245）；避免冗余的 MXFP8 V-scale 页面重填（#29244）；批量处理 MXFP8 QFA 验证表并共享单步计划（#29243）。
  * **算子融合**：针对 Qwen4Exp，将 QSA 输出的 `sigmoid_mul` 与 `DynamicQuant` 融合，以优化 W8A8 `o_proj` 的性能并减少 HBM 读写（#29239）。
* **新特性支持**
  * **Attention 后端路由**：支持在 A3 硬件上将 dense Qwen3 路由至 FA3，在 A5 硬件上路由至 CANN FlashAttn（#29241）。
  * **MoE 计算**：支持为 GLM-5.3-Flash 的 W8A8 MXFP8 模式使用 DeepGEMM MegaMoE（#29235）。
* **架构重构**
  * **Qwen3.5 注册机制优化**：重构 Qwen3.5 模型注册方式，直接注册 Ascend 模型和 Qwen GDN，摒弃了原先通过 patch workers 替换共享类方法的做法，解决了行为依赖导入顺序且易掩盖上游变更的问题（#29242）。
* **Bug 修复**
  * **KV Pool 对齐问题**：修复了 Qwen4-35B-A3B 中 Decode 阶段使用全局流水线尺寸切片导致发送空描述符的问题，将 Decode 写回与每个缓存组的 Prefill PP ranks 对齐（#29240）。
* **测试与文档**
  * **夜间性能测试**：新增 A5 N10 环境下 DeepSeek-V4.1-Flash 的三层 mooncake 性能 nightly 测试（#29237）。
  * **文档补充**：在 DeepSeek-V4.1-Flash A3 单节点预设方案中补充了 HCCL NIC 环境变量的配置说明（#29236）。

### 🚀 Release 活动
* 本期动态中暂无新版本发布信息。

---

## 🐛 Issues

### #29238 — [[RFC]: EPLB Roadmap Q1 2027](https://github.com/vllm-project/vllm-ascend/issues/29238)
- **作者**: freyfwt  **时间**: 2026-12-29 15:19 CST
- **标签**: RFC, advanced-features, eplb
- **摘要**: ### Motivation.  This RFC proposes the Q1 2027 EPLB roadmap for vLLM Ascend, tracked under the overall [vLLM Ascend Roadmap Q1 2027 (#26546)](https://github.com/vllm-project/vllm-ascend/issues/26546) and continuing from [EPLB Roadmap Q4 2026 (#20602)](https://github.com/vllm-project/vllm-ascend/issu…

## 🔀 Pull Requests

### #29245 — [[Performance][KV Cache] Add opt-in DFlash single-pool compaction and full-block prefix matching](https://github.com/vllm-project/vllm-ascend/pull/29245)
- **作者**: kitaikuyo421esfj-hub  **时间**: 2026-12-29 15:34 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Extract the single-pool experiment from #28878. This is an alternative to the separate physical pools in #29010.  - On eligible Qwen3.5 MXFP8 consumers, `VLLM_ASCEND_DFLASH_GROUP_WIDTH=1` enables narrow groups with a shared physical page pitch, 2560-token tar…

### #29244 — [[Performance][Attention] Avoid redundant MXFP8 V-scale page refills](https://github.com/vllm-project/vllm-ascend/pull/29244)
- **作者**: kitaikuyo421esfj-hub  **时间**: 2026-12-29 15:33 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Split the shared-page refill optimization out of #28878. When several bound layers write complete pages to the same exact view, retain the final writer in the original order. Different shapes, strides, types and offsets remain distinct. Expand small block lis…

### #29243 — [[Performance][Attention] Batch MXFP8 QFA verification tables and share per-step plans](https://github.com/vllm-project/vllm-ascend/pull/29243)
- **作者**: kitaikuyo421esfj-hub  **时间**: 2026-12-29 15:33 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Split QFA verification out of #28878. Keep writable slot mappings, block tables and K-scale indices local to each group.  - Set `VLLM_ASCEND_SHARE_VERIFY_PLAN=1` to share plans within one metadata build. Eligible FULL batches can expand homogeneous int32 bloc…

### #29242 — [[Refactor][Qwen3.5] Register Ascend models and Qwen GDN instead of patching workers](https://github.com/vllm-project/vllm-ascend/pull/29242)
- **作者**: Wangbei25  **时间**: 2026-12-29 15:33 CST
- **标签**: module:tests, module:core
- **摘要**: ### What this PR does / why we need it?  **Purpose**   Importing the Qwen3.5 worker patch replaces methods on shared vLLM classes. That makes behavior depend on import order and hides upstream changes to attention and speculative decoding. This refactor keeps the Ascend implementation local to the m…

### #29241 — [[Feature][Attention] Route dense Qwen3 to FA3 on A3 and CANN FlashAttn on A5](https://github.com/vllm-project/vllm-ascend/pull/29241)
- **作者**: U1stRsouland  **时间**: 2026-12-29 15:31 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  #### Background  On `main`, the FA3 (`flash_attention_v3`) and CANN FlashAttn (`fa_v1`) backends are already implemented and selected for speculative Qwen3 dense deployments, but both selectors require a speculative draft config. A standalone (non-speculative…

### #29240 — [[BugFix][KV Pool] Align Decode writeback with Prefill PP ranks per cache group](https://github.com/vllm-project/vllm-ascend/pull/29240)
- **作者**: FORFuture37  **时间**: 2026-12-29 15:26 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Fixes #29175  Decode used global pipeline stage sizes to slice each cache group's descriptors. On Qwen4-35B-A3B with two Prefill stages this could send an empty layer list to MemCache at the first 1152-token boundary.  During registration, project Prefill sta…

### #29239 — [[Performance][Qwen4Exp] Fuse QSA output sigmoid_mul with DynamicQuant for W8A8 o_proj](https://github.com/vllm-project/vllm-ascend/pull/29239)
- **作者**: Yunt1  **时间**: 2026-12-29 15:25 CST
- **标签**: documentation, module:tests, module:ops, first-time-contributor
- **摘要**: ### What this PR does / why we need it?  In `AscendQwen4ExpQSAAttention.forward`, after QSA attention completes, `qwen4_exp_ascend_qsa_sigmoid_mul_` writes the BF16/FP16 gated output back to HBM, and then W8A8 dynamic `o_proj` (`AscendRowParallelLinear` + `AscendW8A8DynamicLinearMethod`) immediately…

### #29237 — [[Test] Add A5 N10 DSV4.1-Flash three-tier mooncake perf nightly](https://github.com/vllm-project/vllm-ascend/pull/29237)
- **作者**: lizy124  **时间**: 2026-12-29 15:18 CST
- **标签**: module:tests, nightly-failure
- **摘要**: ## Summary  Add the A5 N10 nightly case on a fresh PR based on current main, carrying N10 only. Old PR #24804 and #27474 are left untouched.  - **Model / topology**: `deepseek-ai/DeepSeek-V4.1-Flash-1017`, single A5 node, DP8 x TP1 / EP8 via `DPVllmRunner`, DSpark5 speculative decoding, Engram CPU o…

### #29236 — [[Doc][Recipe] Add HCCL NIC env vars to the DeepSeek-V4.1-Flash A3 single-node preset](https://github.com/vllm-project/vllm-ascend/pull/29236)
- **作者**: YickelFuboo  **时间**: 2026-12-29 15:18 CST
- **标签**: recipe
- **摘要**: [Doc][Recipe] Add HCCL NIC env vars to the DeepSeek-V4.1-Flash A3 single-node preset  The `ascend_a3_w4a8_colocated` preset (strategy `single_node_dep`, DP4 x TP4) renders no HCCL NIC variables. HCCL still builds communicators across the 16 local dies on one node, so the engine needs a reachable NIC…

### #29235 — [[Feature] Support DeepGEMM MegaMoE for GLM-5.3-Flash W8A8 MXFP8](https://github.com/vllm-project/vllm-ascend/pull/29235)
- **作者**: zzzzzz198  **时间**: 2026-12-29 15:15 CST
- **标签**: documentation, module:tests, module:ops, module:quantization, merge-conflicts
- **摘要**: <!--  Thanks for sending a pull request!  BEFORE SUBMITTING, PLEASE READ https://docs.vllm.ai/projects/ascend/en/latest/developer_guide/contribution/  --> ### What this PR does / why we need it? <!-- - Please clarify what changes you are proposing. The purpose of this section is to outline the chang…
