# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-12-22 14:59 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm-ascend** 最近动态的中文摘要：

### 🚀 Release
*   **v0.35.0rc1 (2026.12.22)**
    *   **版本亮点**：这是 vLLM Ascend v0.35.0 的首个候选发布版本，主要与上游 vLLM v0.35.0 版本对齐，并同步升级了验证技术栈。

### 🔧 Pull Requests (PR)
本次合并的 PR 主要涵盖 Bug 修复、性能优化及大量文档/CI 维护：

*   **核心 Bug 修复**
    *   **MRV2/Triton 排名异常** (#27676)：修复了当选中的 logit 为 `-inf` 时，词表填充通道会导致选中 token 的排名异常虚高的问题。
    *   **MRV2 缓冲区覆盖** (#27675)：修复了 target 和 draft 图捕获时因共享 PCP 缓冲区，导致 draft 预热阶段覆盖 target 缓冲区数据的问题。
    *   **QFA 静态 Kernel 捕获** (#27673)：在静态 Kernel 算子收集期间隔离 INT8 步缓存，防止其复用 `AscendMetadata` 引发数据污染。
*   **性能优化**
    *   **KV Pool 内存优化** (#27672)：移除了共享 MemCache DCP 分片之间原有的 2 MiB 内存填充，改为连续打包分片，有效提升了内存利用效率。
*   **文档与指南更新**
    *   细化并澄清了多款 Atlas 硬件（800I A2/A3、300I Duo 等）上的模型部署指南，特别针对 310P 设备的 FP16 失败问题提供了 W8A8 部署的正确配置说明（#27681, #27678）。
    *   清理了 Qwen3.5 A5 PD 预设中继承的无用环境变量（#27679）。
    *   自动翻译了 47 个文档文件（#27677），并收紧了 release-note 的质量把控标准（#27674）。
*   **CI 维护**
    *   将剩余的 A5 单节点每日构建 Runner 标签统一为 `a5-fed-8`，并同步至 `releases/v0.35.0rc` 分支（#27680）。

### ❗ Issue
*   *本次提供的数据中未包含近期的 Issue 动态。*

---

## 🔀 Pull Requests

### #27681 — [[Doc] Use BF16 mamba cache dtype and clarify 310P-only FP16 guidance](https://github.com/vllm-project/vllm-ascend/pull/27681)
- **作者**: 744570676  **时间**: 2026-12-22 14:56 CST
- **标签**: documentation
- **摘要**: ### What this PR does / why we need it?  Clarify the Qwen3.5-27B/Qwen3.6-27B W8A8 deployment guidance for Atlas 800I A2/A3 versus Atlas 300I Duo (310P), addressing the FP16 failure reported in #12907:  - Explicitly add `--mamba-ssm-cache-dtype bfloat16` to both A2/A3 W8A8 startup commands (`Qwen3.5-…

### #27680 — [[CI] Unify the remaining A5 single-node nightly runner labels to a5-fed-8](https://github.com/vllm-project/vllm-ascend/pull/27680)
- **作者**: CuixyHW  **时间**: 2026-12-22 14:51 CST
- **摘要**: ## Description  Sync #27372 (merged to main as b44046fa5) to `releases/v0.35.0rc`: two remaining A5 single-node nightly entries are still pinned to the `linux-aarch64-a5-8` (Suzhou) label while all other A5 single-node cases on this branch already run on the `linux-aarch64-a5-fed-8` pool. This PR mi…

### #27679 — [[Doc][Recipe] Remove inherited environment overrides for Qwen3.5 A5 PD](https://github.com/vllm-project/vllm-ascend/pull/27679)
- **作者**: kitaikuyo421esfj-hub  **时间**: 2026-12-22 14:49 CST
- **标签**: recipe
- **摘要**: ### What this PR does / why we need it?  Remove inherited VLLM_DEEP_GEMM_WARMUP, VLLM_USE_DEEP_GEMM and VLLM_SSM_CONV_STATE_LAYOUT from the Qwen3.5-397B-A17B 950DT standard W4A8C8 PD preset for both roles using the recipe schema's remove_env field.  ### Does this PR introduce _any_ user-facing chang…

### #27678 — [[Doc] Clarify Qwen3.8-27B Atlas 800I A2 SKU requirements](https://github.com/vllm-project/vllm-ascend/pull/27678)
- **作者**: 744570676  **时间**: 2026-12-22 14:46 CST
- **标签**: documentation
- **摘要**: ### What this PR does / why we need it?  Clarify the Atlas 800I A2 hardware scope of the Qwen3.8-27B tutorial so A2-series SKUs such as Ascend 910B2 and 910B4 are handled correctly:  - Add an A2 SKU / HBM note in Section 3.1: the documented A2 examples target an 8-NPU node with 64GB HBM per NPU (e.g…

### #27677 — [[Doc] Translated Doc files 2026-12-22](https://github.com/vllm-project/vllm-ascend/pull/27677)
- **作者**: vllm-ascend-ci  **时间**: 2026-12-22 14:45 CST
- **标签**: documentation
- **摘要**: ## Auto-Translation Summary  Translated **47** file(s) using `deepseek-v4.1-flash`:  - <code>/home/runner/_work/vllm-ascend/vllm-ascend/docs/source/locale/zh_CN/LC_MESSAGES/community/slash-commands.po</code> - <code>/home/runner/_work/vllm-ascend/vllm-ascend/docs/source/locale/zh_CN/LC_MESSAGES/comm…

### #27676 — [[BugFix][MRV2][Triton] Exclude vocabulary padding from selected token ranks](https://github.com/vllm-project/vllm-ascend/pull/27676)
- **作者**: wzk-jazk  **时间**: 2026-12-22 14:40 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Related to #27461, Section 5, and vllm-project/vllm#72744.  When the selected logit is `-inf`, padded lanes tie it and can inflate the reported rank beyond the vocabulary size. The Ascend MRV2 kernel now subtracts the tail count after reduction only for that …

### #27675 — [[BugFix][MRV2] Order PCP input reuse between target and draft graph capture](https://github.com/vllm-project/vllm-ascend/pull/27675)
- **作者**: lijiahang226  **时间**: 2026-12-22 14:37 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Target and draft capture use different streams but share the PCP buffers for query offsets and sequence lengths. Draft warmup can overwrite those buffers while the last target batch still reads them.  Make the caller stream wait for the target capture stream …

### #27674 — [[Doc] Tighten release-note quality bar and guard fragment archival](https://github.com/vllm-project/vllm-ascend/pull/27674)
- **作者**: wangxiyuan  **时间**: 2026-12-22 14:36 CST
- **标签**: documentation, ai-review
- **摘要**: ### What this PR does / why we need it?  An audit of the `v0.35.0rc1` archive (165 fragments) and the pending `release_notes/fragments/` (39) found that the 2026-11 quality bar is followed well where it is written, but seven classes of problems passed review because no rule covered them — and one fr…

### #27673 — [[BugFix][QFA] Isolate the INT8 step cache during Static Kernel capture](https://github.com/vllm-project/vllm-ascend/pull/27673)
- **作者**: Jingluo-nan  **时间**: 2026-12-22 14:31 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Static Kernel operator collection records a temporary ACL graph and discards it without replay. QFA INT8 can reuse the same `AscendMetadata` for collection and the live forward. Caching lengths, slot indices or paged metadata during collection can therefore h…

### #27672 — [[Performance][KV Pool] Remove 2 MiB padding between shared MemCache DCP shards](https://github.com/vllm-project/vllm-ascend/pull/27672)
- **作者**: hechengkai  **时间**: 2026-12-22 14:30 CST
- **标签**: documentation, module:tests
- **摘要**: ### What this PR does / why we need it?  Pack DCP shards consecutively in a shared layerwise MemCache object. For a group with `B = sum(group_block_len[group_id])` bytes per rank, request `B * dcp_size` bytes and keep the existing rank offset calculation. This saves the padding between each payload …

## 🚀 Releases

### [v0.35.0rc1](https://github.com/vllm-project/vllm-ascend/releases/tag/v0.35.0rc1)
- **作者**: lcfenglinwan  **时间**: 2026-12-22 12:47 CST
- **摘要**: ## v0.35.0rc1 - 2026.12.22  This is the first release candidate of vLLM Ascend v0.35.0, aligned with upstream vLLM v0.35.0. The verified stack moves to PyTorch 2.13.0 / torch_npu 2.13.0.post1+dev20261216 with CANN 9.3.0_20261203200000. The release is model-driven on 950DT products: **DeepSeek-V4.1-F…
