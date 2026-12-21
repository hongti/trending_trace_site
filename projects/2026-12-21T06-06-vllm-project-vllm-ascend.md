# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-12-21 14:06 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm-ascend** 最近动态的中文摘要：

### 📌 Issue 动态
*   **性能优化提议 (#27400)**：提出在开启批次不变模式 (`VLLM_BATCH_INVARIANT=1`) 时，使用单个 3D Triton 内核替代 `bmm_batch_invariant` 中的逐批 Python 循环和 `torch.stack` 操作，以提升推理性能。
*   **日常测试失败告警 (#27397)**：2026-12-21 的 Nightly 测试（包含 MiniMax-M3-BF16-A3 等）运行失败，提示需要排查修复。

### 🔧 Pull Request 动态

**🚀 新特性与支持**
*   **DeepSeek-V4.1 FlashMLA 扩展张量并行 (#27398)**：原生 FlashMLA 现支持 TP 1/2/4/8（原仅限 TP=1），通过 rank-local heads/groups 实现并行验证。
*   **MoE 通信方法自定义 (PR #27394)**：新增 `additional_config.moe_comm_method` 配置项，允许用户在硬件策略中显式覆盖通信方法（支持 `auto` / `allgather` / `alltoall`）。

**⚡ 性能优化**
*   **Qwen4Exp 算子融合 (#27404)**：将 decode shared-expert 的 gate projection 与 sigmoid、mul 算子融合，每层内核启动次数从 3 次降至 1 次（总计减少 82 次启动），大幅提升执行效率。
*   **批次不变模式 Triton 内核替换 (PR #27401)**：实现 Issue #27400 的提议，用 3D Triton 内核替换原逐批循环逻辑。
*   **MTP 隐藏缓冲区拷贝延迟 (PR #27393)**：将 MTP hidden buffer 的切片拷贝操作移出 `torch.compile` 范围，以减少编译与执行开销。
*   **GLM-5.3 EP 传输优化 (PR #27395)**：在 950PR 设备上为 GLM-5.3 引入 UB 域分组 EP 传输，优化通信路径。

**🐛 Bug 修复**
*   **W8A8 量化输出维度修复 (PR #27402)**：修复了动态 W8A8 线性层在处理 2D 融合 INT8 输入时，因使用 scale 维度判断导致输出维度（rank）异常的问题。

**📖 文档与教程**
*   **PD 分离教程更新 (PR #27403)**：简化 Step-5-Preview 教程中的 KV cache pool 配置，改用共享的 `mmc-local.conf` 并设置 `PYTHONHASHSEED`。
*   **Qwen3.8 脚本标准化 (PR #27399)**：统一 `Qwen3.8-Flash-Next.md` 中所有 A3 和 950DT 部署脚本，强制使用 W4A8C8 checkpoints。
*   **支持矩阵页面完善 (PR #27396)**：修复支持矩阵主页空白问题，并补充指向各子页面的链接。

### 📦 Release 动态
*   本周期内无新版本发布。

---

## 🐛 Issues

### #27400 — [[Performance]: Replace per-batch Python loop and torch.stack in bmm_batch_invariant with a single 3D Triton kernel](https://github.com/vllm-project/vllm-ascend/issues/27400)
- **作者**: bupt-lxc  **时间**: 2026-12-21 13:06 CST
- **摘要**: ### Proposal to improve performance  #### Background and problem  When batch-invariant inference mode is enabled (`VLLM_BATCH_INVARIANT=1`), [`enable_batch_invariant_mode()`](https://github.com/vllm-project/vllm-ascend/blob/5d301383df9c615a1c8ffed5c8acff4493370fad/vllm_ascend/batch_invariant.py#L166…

### #27397 — [Daily test failure on 2026-12-21 12:00 - run 50724917490 - please check](https://github.com/vllm-project/vllm-ascend/issues/27397)
- **作者**: github-actions[bot]  **时间**: 2026-12-21 12:40 CST
- **摘要**: <!-- vllm-ascend-daily:50724917490 -->  ## Schedule Daily Tests  [Run #50724917490](https://github.com/vllm-project/vllm-ascend/actions/runs/50724917490)  <!-- daily-section:UT:end -->  ## Nightly  <!-- daily-failure:6aa73477194fe4e6e1b03d65eda7af3604a12ee2c55d40ee6918b98840d8a8ba --> - [MiniMax-M3-…

## 🔀 Pull Requests

### #27404 — [[Performance][Qwen4Exp] Fuse decode shared-expert gate projection with sigmoid and mul](https://github.com/vllm-project/vllm-ascend/pull/27404)
- **作者**: pbhfcycssjlmm  **时间**: 2026-12-21 13:46 CST
- **标签**: module:tests, module:ops
- **摘要**: ### Core Mechanism at a Glance  ```mermaid flowchart LR   subgraph B["Before: 3 Separate Kernels / Layer (x41 Layers = 123 Launches)"]     direction TB     B1["F.linear(x, gate_weight)<br/>M x H -> M x 1"] --> B2["F.sigmoid(gate_out)"] --> B3["mul(scale, shared_out)<br/>(+ routed_out)"]   end   subg…

### #27403 — [[doc][main] Modify the Step-5-Preview tutorial and recipe to use a shared mmc-local.conf and set PYTHONHASHSEED](https://github.com/vllm-project/vllm-ascend/pull/27403)
- **作者**: chenzhh69  **时间**: 2026-12-21 13:29 CST
- **标签**: documentation, recipe
- **摘要**: ### What this PR does / why we need it?  Update the Step-5-Preview tutorial (Section 5.3, PD separation with KV cache pool) and the corresponding Ascend recipe overlay to simplify the KV pool client configuration:  - **Use one shared `mmc-local.conf` on all six engine nodes.** Remove the   per-node …

### #27402 — [[BugFix][Quantization] Preserve dynamic W8A8 linear output rank for 2D fused inputs](https://github.com/vllm-project/vllm-ascend/pull/27402)
- **作者**: jijiwawa  **时间**: 2026-12-21 13:27 CST
- **标签**: module:tests, module:quantization
- **摘要**: ### What this PR does / why we need it?  A fused activation may have 2D INT8 data and one scale per token stored as a column. The dynamic W8A8 linear method used the rank of the scale to decide whether to reinsert an axis after matmul. With `[32, 128]` data and `[32, 1]` scales the old code changed …

### #27401 — [[Performance][Batch Invariance] Replace per-batch loop in bmm_batch_invariant with a 3D Triton kernel](https://github.com/vllm-project/vllm-ascend/pull/27401)
- **作者**: bupt-lxc  **时间**: 2026-12-21 13:08 CST
- **标签**: documentation, module:tests, module:ops, module:core
- **摘要**: ### What this PR does / why we need it?  In batch-invariant mode (`VLLM_BATCH_INVARIANT=1`), `enable_batch_invariant_mode()` in `vllm_ascend/batch_invariant.py` binds `aten::bmm` (Batched Matrix Multiplication, BMM) on the Neural Processing Unit (NPU) dispatch key to `bmm_batch_invariant()` in `vllm…

### #27399 — [[Doc] Use W4A8C8 checkpoints for all A3/950DT scripts in Qwen3.8-Flash-Next](https://github.com/vllm-project/vllm-ascend/pull/27399)
- **作者**: dypforever  **时间**: 2026-12-21 13:02 CST
- **标签**: documentation
- **摘要**: ### What this PR does / why we need it?  Standardize `docs/source/tutorials/models/Qwen3.8-Flash-Next.md` so all A3 and 950DT deployment scripts use W4A8C8 checkpoints (`Eco-Tech/Qwen3.8-Flash-Next-w4a8c8` on A3 and `Eco-Tech/Qwen3.8-Flash-Next-w4a8c8-mxfp` on 950DT), while keeping the W4A8 / W4A8-M…

### #27398 — [[Feature][Attention] Support TP 1/2/4/8 for DeepSeek-V4.1 native FlashMLA](https://github.com/vllm-project/vllm-ascend/pull/27398)
- **作者**: xxzz1105  **时间**: 2026-12-21 12:42 CST
- **标签**: module:tests
- **摘要**: Problem: native FLASHMLA_MEGA_ATTN_DSV41 is restricted to TP=1.   Fix: allow TP in {1,2,4,8} with rank-local heads/groups, validate local sink layout, and keep the fused DeepGEMM Wo   path for TP=1 only.   Validation: CPU unit tests pass; A5 device validation pending the new flash-mla-ascend wheel. …

### #27396 — [[Doc] Fill support matrix index page with links to subpages](https://github.com/vllm-project/vllm-ascend/pull/27396)
- **作者**: yangly0754  **时间**: 2026-12-21 12:29 CST
- **标签**: documentation
- **摘要**: ### What this PR does / why we need it?  This PR fixes the documentation feedback in #19466.  The issue reported that the support matrix landing page is empty:  `/en/latest/user_guide/support_matrix/`  In `docs/source/user_guide/support_matrix/index.md`, the page previously contained only:  ```md # …

### #27395 — [perf(moe): UB-domain grouped EP transport for GLM-5.3 on 950PR](https://github.com/vllm-project/vllm-ascend/pull/27395)
- **作者**: weixuezheng0126  **时间**: 2026-12-21 12:25 CST
- **标签**: module:ops, module:core
- **摘要**: ### What this PR does / why we need it?  Opt-in `additional_config.enable_glm53_ep16_transport` dispatcher for GLM-5.3 grouped domain EP on 950PR. The EP group (DP*PCP*TP ranks) is split into four-rank UB domains ("islands") that exchange tokens over same-lane PCIe ("lane") packet all-to-all, and th…

### #27394 — [feat(moe): restore explicit additional_config.moe_comm_method override](https://github.com/vllm-project/vllm-ascend/pull/27394)
- **作者**: weixuezheng0126  **时间**: 2026-12-21 12:25 CST
- **标签**: module:core
- **摘要**: ### What this PR does / why we need it?  Adds a `moe_comm_method` key (`auto` / `allgather` / `alltoall`) to `additional_config` and honors an explicit value on every hardware policy in `select_moe_comm_method`. Previously the A5 CAPACITY_AND_WORLD_SIZE selector always returned MC2 for decode-sized …

### #27393 — [[Performance][Qwen4Exp] Defer MTP hidden buffer slice copy outside torch.compile](https://github.com/vllm-project/vllm-ascend/pull/27393)
- **作者**: pbhfcycssjlmm  **时间**: 2026-12-21 12:24 CST
- **标签**: module:tests
- **摘要**: ### Core Idea  ```mermaid flowchart LR     subgraph Before["Before: slice copy INSIDE @support_torch_compile"]         A1["multi_hidden [T, 8192]"] --> A2["buf[:T].copy_(multi_hidden)\ninside AOTAutograd"]         A2 --> A3["aten::slice_scatter [8960, 8192]\n147 MB alloc + copy"]         A3 --> A4["…
