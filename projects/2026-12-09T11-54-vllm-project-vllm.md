# vllm-project/vllm — 动态追踪

> 生成时间: 2026-12-09 19:54 CST

## AI 总结

以下是 **vllm-project/vllm** 仓库近期动态的中文摘要：

### 🐛 Issue 动态
- **Triton MXFP4 量化器 Bug (#73074)**：发现 `mxfp4_utils.py` 中存在严重的数值精度问题。在量化过程中，`.ftz` 标志会错误地将正常范围的 BF16 数据（`[2^-126, 2^-125]`）清零，并且直接丢弃 NaN 值而不发出标准的 E8M0 `0xFF` 信号。

### 🔧 Pull Request 动态

**新特性与性能优化**
- **MoE 性能大幅提升 (#73079)**：在 SM121 架构上，针对 128x128 block-FP8 MoE 优先使用 Humming 内核，使 Qwen4-35B 的端到端吞吐量提升了 **8.5% 到 46.2%**。
- **ROCm 专属优化**：为 MI355X 上的 Qwen4-35B-A3B 模型引入 prefill CUDA graphs 和概率性 MTP drafts，大幅优化代理流量的首字延迟 (#73077)；为 MI350P 引入 TP1 下的 Qwen4Exp 专用解码（`--monokernel`）(#73076)。
- **Qwen4Exp 内存优化 (#73081)**：在开启 CPU 卸载时，将前导 PLE 行保留在 GPU 内存中，改善了内存受限主机的兼容性。
- **LoRA 易用性改进 (#73075)**：使用 `--enable-tower-connector-lora` 时将自动启用 LoRA，用户无需再额外指定 `--enable-lora`。

**重要 Bug 修复**
- **内核修复**：修复了 MiniMax-M3 稀疏注意力中因空行和 -1 top-k 导致的 NaN 异常 (#73073)；修复了闪电注意力（Lightning Attention）解码时未正确处理填充行和头大小的问题 (#73072)。
- **LoRA 兼容性修复 (#73078)**：修复了无法在小于词汇表大小的 embedding 层（如 BERT 风格 `token_type_embeddings`）上使用 LoRA 的问题。
- **Intel XPU 修复 (#73080)**：补充了 Intel Arc Pro B60/B70 fused-MoE 配置中缺失的必填参数 `GROUP_SIZE_M` 并重新调优。
- **CI 修复 (#73071)**：将 OmniEVIE 测试移至独立模块，修复了导致夜跑测试报错的设置问题。

### 🚀 Release 动态
**v0.35.0 版本发布**
- **版本规模**：包含了来自 571 位贡献者（其中 193 位为新加入成员）的 1709 次提交。
- **核心亮点**：重磅支持新模型 **Kimi K3.1 Pro**，现已全面可供推理服务使用。

---

## 🐛 Issues

### #73074 — [[Bug]: Triton MXFP4 quantizer wipes normal BF16 [2^-126, 2^-125] to zero via .ftz and drops NaN without emitting E8M0 0xFF](https://github.com/vllm-project/vllm/issues/73074)
- **作者**: gn008-canva  **时间**: 2026-12-09 18:06 CST
- **标签**: quantization
- **摘要**: ### Describe the bug  In `vllm/model_executor/layers/quantization/utils/mxfp4_utils.py` (`_compute_quant_and_scale` / `_downcast_to_mxfp`, verified at `8860e18ced8b8d5ce7b914333a7d3a6672c96904`), two numeric defects corrupt valid BF16 blocks:  1. **Normal BF16 values in `[2^-126, 2^-125]` are wiped …

## 🔀 Pull Requests

### #73081 — [[Feature][Qwen4Exp] Keep leading PLE rows in GPU memory when the table is CPU-offloaded](https://github.com/vllm-project/vllm/pull/73081)
- **作者**: abhiram1809  **时间**: 2026-12-09 19:20 CST
- **标签**: documentation, ci/build, qwen
- **摘要**: ### Motivation  With `--engram-config.cpu_offload`, a Qwen4Exp PLE table is pinned in host memory as a whole and looked up through UVA. On a host that cannot lock that much memory (a memory-limited container, or a node shared with other pods), the only remaining option is `disk_offload`, which is mu…

### #73080 — [[Bugfix][XPU][MoE] Fix missing GROUP_SIZE_M and re-tune Intel Arc Pro B60/B70 fused-MoE configs](https://github.com/vllm-project/vllm/pull/73080)
- **作者**: pmanczak  **时间**: 2026-12-09 19:18 CST
- **标签**: bug, intel-gpu
- **摘要**: ## Purpose  The 24 Intel Arc Pro B60/B70 fused-MoE config files added in #46871 have no `GROUP_SIZE_M` in any entry. `GROUP_SIZE_M` is a required `tl.constexpr` of `fused_moe_kernel`, and tuned configs are passed to the kernel unchanged (`**config`), so every lookup that resolves to one of these fil…

### #73079 — [[Quantization][MoE] Prefer Humming for 128x128 block-FP8 MoE on SM121](https://github.com/vllm-project/vllm/pull/73079)
- **作者**: TimRen01  **时间**: 2026-12-09 18:54 CST
- **标签**: quantization
- **摘要**: ## Overview  Single-node (TP=1) and dual-node (TP=2) NVIDIA DGX Spark (SM121, GB10, 128 GB UMA) end-to-end output throughput **+8.5% to +46.2%** across standard and MTP (k=3) decoding on Qwen/Qwen4-35B-A3B-FP8, while reducing Cold-L2 MoE relative L2 quantization error **10.8x (6.78% -> 0.63%)**, by …

### #73078 — [[Bugfix][LoRA] Support LoRA on embeddings smaller than the vocab](https://github.com/vllm-project/vllm/pull/73078)
- **作者**: hmellor  **时间**: 2026-12-09 18:50 CST
- **标签**: bug, intel-gpu
- **摘要**: ### Motivation  LoRA adapters on an embedding smaller than the vocab, such as BERT-style `token_type_embeddings`, can't be served. The task adapters of `jinaai/jina-embeddings-v3-hf` all target that layer. There are three causes:  1. The Transformers modeling backend registers only the input (word) …

### #73077 — [[Recipe][ROCm] Qwen4-35B-A3B: prefill CUDA graphs and probabilistic MTP drafts for agentic traffic on MI355X](https://github.com/vllm-project/vllm/pull/73077)
- **作者**: ZhengGong-amd  **时间**: 2026-12-09 18:48 CST
- **标签**: rocm, qwen, nvidia, recipe
- **摘要**: ### Motivation  On MI355X TP1 an eager prefill step of this model is bound by host launch overhead, not GPU compute: time to first token for one request is about 90 ms from 768 to 4096 new tokens. Agentic multi-turn traffic adds such a short prefill on top of a cached prefix every turn, and while it…

### #73076 — [[ROCm][Perf][Qwen4Exp] Specialized decode (--monokernel) at TP1 on MI350P](https://github.com/vllm-project/vllm/pull/73076)
- **作者**: mjkvaak-amd  **时间**: 2026-12-09 18:16 CST
- **标签**: rocm, needs-rebase, ci/build, qwen
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  `--monokernel` for Qwen3.8-Flash-Next (#65188 at TP2, #67706 at TP1) only runs on MI355X: its persistent kernels assume 256 CUs and refuse other platforms. MI350P (gfx950, 128 CUs) serves this model at TP1. There the decode step is the bottleneck up to …

### #73075 — [[LoRA] Automatically enable LoRA with --enable-tower-connector-lora](https://github.com/vllm-project/vllm/pull/73075)
- **作者**: linitra24  **时间**: 2026-12-09 18:07 CST
- **标签**: documentation
- **摘要**: ### Motivation  `--enable-tower-connector-lora` now enables LoRA automatically, so users can omit `--enable-lora` when starting the server. The same behavior applies to `enable_tower_connector_lora=True` in Python.  LoRA remains disabled by default. Explicitly disabling LoRA while enabling tower and…

### #73073 — [[Bugfix][Kernel] Guard empty rows and -1 top-k in MiniMax-M3 sparse attention](https://github.com/vllm-project/vllm/pull/73073)
- **作者**: yhna940  **时间**: 2026-12-09 18:03 CST
- **标签**: bug, minimax
- **摘要**: ### Motivation  Fixes #73058. Two `-inf - (-inf) = NaN` / sentinel bugs in `vllm/models/minimax_m3/common/ops/sparse_attn.py`.  - `_merge_topk_attn_out_kernel`: in FULL CUDA-graph decode, padded request rows have `seq_len = 0`, so `_gqa_sparse_decode_kernel` stores `o = 0` and `lse = -inf` for every…

### #73072 — [[Bugfix][Kernel] Fix padded rows and head sizes in lightning attention decode](https://github.com/vllm-project/vllm/pull/73072)
- **作者**: yhna940  **时间**: 2026-12-09 18:03 CST
- **标签**: bug
- **摘要**: ### Motivation  Fixes #72985.  `linear_decode_forward_triton` (the Bailing linear-attention decode path) has three problems:  - `_linear_attn_decode_kernel` returns on `PAD_SLOT_ID` rows without writing its output block. The output comes from `torch.empty_like(q)`, so padded rows keep whatever the a…

### #73071 — [[CI] Move the OmniEVIE tests into their own module so the ColQwen3.5 …](https://github.com/vllm-project/vllm/pull/73071)
- **作者**: stefankoncarevic  **时间**: 2026-12-09 18:02 CST
- **标签**: ready, multi-modality, qwen, pooling
- **摘要**: ### Motivation  Since #71616, the two OmniEVIE engine tests in `tests/models/multimodal/pooling/test_colqwen3_5.py` error at setup in every nightly `Multimodal Models (Extended Pooling)` run ([CI run](https://buildkite.com/vllm/ci/builds/109377/list?jid=01a259b4-f9d5-4677-afcf-f7ad31ca54d5&tab=outpu…

## 🚀 Releases

### [v0.35.0](https://github.com/vllm-project/vllm/releases/tag/v0.35.0)
- **作者**: khluu  **时间**: 2026-12-08 19:07 CST
- **摘要**: # v0.35.0  ## Highlights  This release features 1709 commits from 571 contributors (193 new)!  * **New models**: Kimi K3.1 Pro is now fully servable across NVIDIA Blackwell and AMD MI355X with specialized decode, DCP, P/D disaggregation, and GQA DSpark drafts (#66037, #66532, #65685, #66027, #68701)…
