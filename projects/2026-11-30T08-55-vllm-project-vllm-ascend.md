# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-11-30 16:55 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm-ascend** 近期动态的中文摘要：

### 🚀 Release（发布）
*本期无新版本发布动态。*

### 🐛 Issue（议题）
*本期无新增 Issue 动态。*

### 🔧 Pull Request（拉取请求）
本期共有 10 个 PR，主要围绕**新特性支持、性能与 Bug 修复以及 CI/文档优化**展开：

**🌟 重要新特性**
*   **草稿树推测解码系列引入**（#23877, #23879, #23880）：这是该特性的 5 部分系列 PR 中的前 3 个。为混合 GDN + Full-Attention MTP 模型（如 Qwen3.8-27B）在 llm-ascend 上引入了草稿树推测解码。包含了硬件切片对齐规划器、向量化贪婪接受机制，以及 GDN 树验证、Split-KV 树注意力合并等多个 Triton kernels。
*   **支持 DeepSeek-V4.1 W4A4 检查点**（#23878）：增加了 FP4 打包的 KV cache 支持，修复了 DeepSeek-V4.1 W4A4 检查点（如 Flash-1017-w4a4-mxfp4-a5）在 A5 设备上无法加载和运行的问题。
*   **Step5 A3 算子路径**（#23882）：为 A3 设备的 Step5 indexer/summary kernels 添加了自定义算子路径，解决了 FP8 转换失败和精度模式不兼容的问题。

**🛠️ 关键 Bug 修复**
*   **310P LoRA 性能回归修复**（#23881）：恢复了 310P 芯片上 AscendC bgmv/sgmv kernels 的构建与注册，避免了由于回退到通用 torch LoRA 算子导致的明显吞吐量下降。
*   **Kimi-K3 INT8 NoPE 注意力修复**（#23883）：针对 A3 设备上启用了 MLAPO 的 Kimi-K3 INT8 NoPE 注意力，延迟了 INT8 NZ 转换，修复了 MLA loader 拆分 Q/KV 投影时引发的权重所有权检查问题。

**📚 文档、测试与 CI**
*   **文档修复**（#23885）：修复了 Qwen3-Dense 指南评审中发现的文档问题。
*   **测试回退**（#23884）：回退了此前关于“稳定 AscendStore pooled-layer 单元测试覆盖率”的提交。
*   **CI 试点**（#23876）：在 A2 单节点上试点基于 Recipe 渲染的 Nightly 测试启动流程（使用 Qwen3.8-27B W8A8 模型）。

---

## 🔀 Pull Requests

### #23885 — [[Doc] Fix issues reported in the Qwen3-Dense guide review](https://github.com/vllm-project/vllm-ascend/pull/23885)
- **作者**: U1stRsouland  **时间**: 2026-11-30 16:46 CST
- **标签**: documentation
- **摘要**: ### What this PR does / why we need it?  Fixes the documentation problems reported by the AI review of #23823. That PR only added a test-only copy of this guide, so the same issues exist in the source document:  - **F002**: the High Throughput example passed `weight_prefetch_config` in `--additional…

### #23884 — [Revert "[Test][AscendStore] Stabilize pooled-layer unit test coverage…](https://github.com/vllm-project/vllm-ascend/pull/23884)
- **作者**: lizy124  **时间**: 2026-11-30 16:43 CST
- **标签**: ready-precise
- **摘要**: … (#19700)"  This reverts commit 6171a120b3023245c0128582d8b886ba8c3cbb14.  ### What this PR does / why we need it?  ### Does this PR introduce _any_ user-facing change?  ### How was this patch tested?  ---  ### Checklist  #### Testing  - [ ] **Boundary / edge-case coverage**: I reviewed whether thi…

### #23883 — [[BugFix][Attention] Defer INT8 NZ conversion for Kimi-K3 NoPE MLAPO](https://github.com/vllm-project/vllm-ascend/pull/23883)
- **作者**: dontyougetthere  **时间**: 2026-11-30 16:37 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  On A3 with Kimi-K3 INT8 NoPE attention and MLAPO enabled, the MLA loader splits a combined Q/KV projection. The weight ownership check introduced in #20689 covers the Prolog V3 writer but misses this NoPE path. The quantization loader can therefore pack the c…

### #23882 — [[Feature] Add Step5 A3 operator paths](https://github.com/vllm-project/vllm-ascend/pull/23882)
- **作者**: yeyunu  **时间**: 2026-11-30 16:34 CST
- **标签**: documentation, module:tests, module:ops
- **摘要**: ### What this PR does / why we need it?  Step5's indexer/summary kernels require FP8 conversions that fail on A3, the custom Indexer is registered only for A5, and generic GBSA uses a precision mode rejected by the tested A3 package. This adds explicit A3 operator paths on top of upstream main `625d…

### #23881 — [[BugFix][310P] Restore AscendC LoRA kernels to fix LoRA performance r…](https://github.com/vllm-project/vllm-ascend/pull/23881)
- **作者**: spoon1116  **时间**: 2026-11-30 16:34 CST
- **标签**: module:tests
- **摘要**: …egression  310P used to fall back to the generic torch LoRA ops because the AscendC bgmv/sgmv kernels were neither built nor registered for that SoC, which caused a clear LoRA throughput regression. Enable the direct kernels for 310P:  - CMake: on 310P build only the arch-200 LoRA kernels (bgmv_exp…

### #23880 — [[SpecDecode][Tree] Add Split-KV tree attention merge and single-launch paged KV commit Triton kernels (PR 3/5)](https://github.com/vllm-project/vllm-ascend/pull/23880)
- **作者**: aeytkn  **时间**: 2026-11-30 16:32 CST
- **标签**: documentation, module:tests, module:ops
- **摘要**: ### What this PR does / why we need it?  This is **PR 3/5** of the **Draft-Tree Speculative Decoding** stacked series (stacked on #23877, parallel with #23879 PR 2/5 — zero dependency on GDN kernels).  #### Why we need it - On Ascend NPUs, `npu_fused_infer_attention_score` (TND + paged KV) rejects c…

### #23879 — [[SpecDecode][Tree] Add GDN tree verify, conv1d, and multi-layer commit Triton kernels (PR 2/5)](https://github.com/vllm-project/vllm-ascend/pull/23879)
- **作者**: aeytkn  **时间**: 2026-11-30 16:32 CST
- **标签**: documentation, module:tests, module:ops
- **摘要**: ### What this PR does / why we need it?  This is **PR 2/5** of the **Draft-Tree Speculative Decoding** stacked series (stacked on #23877, independent of PR 3/5).  #### What this PR adds Extends `vllm-ascend`'s GDN RecoverSSM Triton operator suite to support arbitrary ragged DFS draft trees while kee…

### #23878 — [[Feature] Support DeepSeek-V4.1 W4A4 checkpoints with FP4 packed KV cache](https://github.com/vllm-project/vllm-ascend/pull/23878)
- **作者**: lsy0214  **时间**: 2026-11-30 16:26 CST
- **标签**: module:tests, module:core, module:quantization
- **摘要**: ### What this PR does / why we need it?  DeepSeek-V4.1 W4A4 checkpoints (for example the released `DeepSeek-V4.1-Flash-1017-w4a4-mxfp4-a5` checkpoint) do not load and run on main's A5 packed-cache path:  - The checkpoint text config reports `model_type: deepseek_v41_text`, so its `W8A8_MXFP8` linear…

### #23877 — [[SpecDecode][Tree] Add draft-tree topology, hardware-tile-aligned planner, and vectorized greedy accept (PR 1/5)](https://github.com/vllm-project/vllm-ascend/pull/23877)
- **作者**: aeytkn  **时间**: 2026-11-30 16:19 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  This is **PR 1/5** of a stacked series introducing **Draft-Tree Speculative Decoding** for hybrid GDN + Full-Attention MTP models (such as Qwen3.8-27B) on llm-ascend.  #### Why we need it - Standard linear-chain MTP verification wastes draft budget on low-co…

### #23876 — [[CI] Pilot Recipe-rendered single-node Nightly on A2](https://github.com/vllm-project/vllm-ascend/pull/23876)
- **作者**: chaosv598  **时间**: 2026-11-30 16:17 CST
- **标签**: ci/build, module:tests
- **摘要**: ### What this PR does / why we need it?  Pilot Recipe-rendered startup for the existing Qwen3.8-27B W8A8 single-node A2 Nightly case. The Nightly matrix opts in through `run-on-recipe`, and the same SIT YAML selects the model, hardware and variant.  - Use the official renderer's structured `argv` an…
