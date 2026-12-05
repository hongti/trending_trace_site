# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-12-05 16:17 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm-ascend** 近期动态的中文摘要：

### 📋 Issue 动态
近期暂无公开的 Issue 动态。

### 🔧 Pull Request (PR) 动态
近期 PR 主要集中在向 `releases/v0.34.0` 分支合入修复（Cherry-pick/Backport），以及针对昇腾硬件的性能优化与测试：

*   **Bug 修复 (主要面向 v0.34.0)**:
    *   **KV Pool 与存储**: 修复预读取期间保持 Mooncake GET 会话开启的问题；为独立的 Mooncake 存储启用 SSD 预取。
    *   **模型与解码逻辑**: 修复 GLM-5.3-Flash 的 topk buffer 初始化问题（用 -1 填充）；在启用 SuperKernel 时排除多流区域以保留重叠功能；修复 GDN 投机解码在短查询场景下原生循环检查点异常的问题；移除 eager MTP 模拟运行时的 uniform DP 提示。
*   **性能与核心优化**:
    *   **MoE 性能提升 (#24742)**: 针对 Ascend 950，为 MXFP8 共享 gate-up 权重使用转置的 NZ 格式，从而能够选择 AIV 辅助的混合矩阵乘法模板，提升 MoE 派发重叠时的性能。
    *   **分布式算子对齐 (#24738)**: 使 Ascend 分布式自定义算子更好地符合 PyTorch 更严格的图语义验证，修复 FakeTensor 行为不一致的问题。
    *   **MoE 张量并行修复 (#24735)**: 将共享专家排除在细粒度稠密 MLP 张量并行之外，防止其错误降级至 dense MLP 选择器。
*   **测试更新 (#24737)**: 为 DeepSeek V4 Flash A5 的每日构建固定 prefill 和 decode 的 NPU masks 分配，以在专用八卡运行器上测试固定的设备分配。

### 🚀 Release 动态
*   **v0.30.0.post1 (发布于 2026-12-04)**
    *   **版本亮点**: 这是 vLLM Ascend v0.30.0 的首个补丁版本。该版本主要聚焦于提供错误修复、硬件适配支持以及依赖项更新，以提升系统的稳定性和兼容性。

---

## 🔀 Pull Requests

### #24744 — [[BugFix][v0.34.0] init GLM-5.3-Flash topk buffer padding with -1](https://github.com/vllm-project/vllm-ascend/pull/24744)
- **作者**: underfituu  **时间**: 2026-12-05 16:14 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Backport #23323 to `releases/v0.34.0` (base `62f83105c`). Original commit: `3a096dcead15fcb19ebd8aadf8d6c5e1120ba871`; original author: liuhanhui <1114603590@qq.com>.  Initialize GLM-5.3-Flash top-k index buffers with -1 so TP padding columns remain invalid i…

### #24743 — [[BugFix][v0.34.0][KV Pool] Keep Mooncake GET sessions open during prefetched reads](https://github.com/vllm-project/vllm-ascend/pull/24743)
- **作者**: underfituu  **时间**: 2026-12-05 16:14 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Backport #24418 to `releases/v0.34.0` (base `62f83105c`). Original commit: `5cbd8476cc6e81a7c5927d94b8cdfa54cd922b9e`; original author: Deniz Özcan <66875687+do420@users.noreply.github.com>.  Serialize Mooncake ranged GET reads with session cleanup so a layer…

### #24742 — [[Performance][MoE] Use transposed NZ weights for MXFP8 shared gate-up](https://github.com/vllm-project/vllm-ascend/pull/24742)
- **作者**: EricJQ  **时间**: 2026-12-05 16:14 CST
- **标签**: module:tests, module:quantization
- **摘要**: ### What this PR does / why we need it?  During MXFP8 shared-expert/MoE-dispatch overlap on Ascend 950, a contiguous `[K, N]` NZ gate/up weight can select an AIV-assisted mixed matmul template. The shared-expert GMM1 then competes for vector resources with dispatch.  Store the eligible shared-expert…

### #24741 — [[BugFix][v0.34.0] Drop uniform DP hints for eager MTP dummy runs](https://github.com/vllm-project/vllm-ascend/pull/24741)
- **作者**: underfituu  **时间**: 2026-12-05 16:14 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Backport #24207 to `releases/v0.34.0` (base `62f83105c`). Original commit: `69ab8e4b260a9108576709916cd289d862caeddb`; original author: zmc1997 <40617288+zmc1997@users.noreply.github.com>.  Clear the target uniform query-length hint for eager MTP dummy batche…

### #24740 — [[BugFix][v0.34.0][KV Pool] Enable SSD prefetch for standalone Mooncake storage](https://github.com/vllm-project/vllm-ascend/pull/24740)
- **作者**: underfituu  **时间**: 2026-12-05 16:14 CST
- **标签**: documentation, module:tests
- **摘要**: ### What this PR does / why we need it?  Backport #22197 to `releases/v0.34.0` (base `62f83105c`). Original commit: `71c339c5e63738798f724b1f82825c4f24c98838`; original author: ckeyever <ckey_ever@163.com>.  Enable SSD prefetch for standalone Mooncake requesting clients even when they own no local S…

### #24739 — [[Cherry-pick][releases/v0.34.0][BugFix] Preserve multistream overlap with SuperKernel enabled (from #23353)](https://github.com/vllm-project/vllm-ascend/pull/24739)
- **作者**: vllm-ascend-ci  **时间**: 2026-12-05 16:10 CST
- **标签**: module:ops, ready-precise
- **摘要**: Cherry-pick of PR #23353 onto `releases/v0.34.0`.  Original PR: #23353 Original author: @faceItCalmly  --- Exclude switch-controlled multistream regions from SuperKernel during capture.  ### What this PR does / why we need it?  Preserve multistream overlap in the indexer and shared expert paths when…

### #24738 — [[BugFix][Cherry-pick] Align Ascend distributed custom ops with graph semantics](https://github.com/vllm-project/vllm-ascend/pull/24738)
- **作者**: ZT-AIA  **时间**: 2026-12-05 16:10 CST
- **标签**: module:tests, module:ops
- **摘要**: What this PR does / why we need it? Stricter graph validation can reject Ascend custom ops when their schemas disagree with runtime or FakeTensor behavior. This surfaced while investigating the PyTorch and TorchNPU upgrade in https://github.com/vllm-project/vllm-ascend/pull/22603.  Register the LoRA…

### #24737 — [[Test] Pin prefill and decode NPU masks for the DeepSeek V4 Flash A5 nightly](https://github.com/vllm-project/vllm-ascend/pull/24737)
- **作者**: LXX1122  **时间**: 2026-12-05 15:57 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Use the single-node DeepSeek V4 Flash A5 prefill/decode YAML from #24718 to exercise a fixed device allocation on the dedicated eight-NPU runner. Prefill (TP1 × PCP4) gets `0,1,2,3` and decode (TP1 × DP4) gets `4,5,6,7`.  The YAML declares both masks in `pd_s…

### #24736 — [[Cherry-pick][releases/v0.34.0][BugFix][GDN] Preserve native recurrent checkpoints for short speculative queries (from #24605)](https://github.com/vllm-project/vllm-ascend/pull/24736)
- **作者**: Jingluo-nan  **时间**: 2026-12-05 15:53 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Backport #24605 to `releases/v0.34.0`. Near `max_model_len`, a GDN speculative query can be shorter than the previous accepted count. For example, with K=3, the final query in a 19-request batch can have length 2 while its previous accepted count is 3. Flatte…

### #24735 — [[BugFix] Keep shared experts out of fine-grained dense MLP TP](https://github.com/vllm-project/vllm-ascend/pull/24735)
- **作者**: yangwei-7252  **时间**: 2026-12-05 15:42 CST
- **标签**: module:tests, module:ops
- **摘要**: ### What this PR does / why we need it?  When `mlp_tensor_parallel_size` is greater than 1, shared-expert projections can fall through to the dense MLP selector. This affects model and draft prefixes that the layer-index-based MoE detector does not recognize. The fused W8A8 shared-expert runner read…

## 🚀 Releases

### [v0.30.0.post1](https://github.com/vllm-project/vllm-ascend/releases/tag/v0.30.0.post1)
- **作者**: zzzzwwjj  **时间**: 2026-12-04 19:45 CST
- **摘要**: ## v0.30.0.post1 - 2026.12.04  This is the first post release of vLLM Ascend v0.30.0. It includes the bug fixes, hardware enablement, dependency updates, and documentation updates merged into the v0.30.0 release branch after the v0.30.0 tag. vLLM stays at v0.30.0; CANN 9.2.1, torch_npu 2.10.0.post7,…
