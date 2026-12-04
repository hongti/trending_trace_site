# vllm-project/vllm — 动态追踪

> 生成时间: 2026-12-04 09:23 CST

## AI 总结

以下是 **vllm-project/vllm** 仓库近期动态的中文摘要。本次更新未包含 Issue 和 Release 活动，仅包含一系列代码提交（PR），主要涵盖性能优化、Bug 修复以及模型加载与调试改进：

### [PR] 性能优化
- **MoE 路由性能提升 (#71718)**：优化了带有偏置的 256 专家 top-8 sigmoid 路由逻辑（通过 `muse_spark_routing`），改进了 `fused_topk_bias` 的计算性能。
- **结构化输出内存拷贝优化 (#71717)**：通过 UVA（统一虚拟寻址）直接读取语法位掩码，消除了结构化输出每步推理中繁琐的固定内存暂存分配，提升了 MRV2 性能。
- **DCP 显存占用控制 (#71716)**：针对 Attention 的 DCP all-to-all LSE 合并操作，引入固定大小的缓冲区进行流式处理，避免了大批次处理时缓冲区无限增长导致的显存问题。
- **ROCm 平台 Kimi-K3.1 加速 (#71710)**：在 ROCm 平台上优化了 Kimi-K3 token-sharded 预填充阶段的 `SPCollectives.rs_chunk` 操作，提升了 reduce-scatter 的执行效率。

### [PR] Bug 修复
- **Speculative Decode 流水线并行修复 (#71719)**：修复了在流水线并行（PP > 1）场景下，草稿模型与目标模型共享输入嵌入层的逻辑，无需逐模型单独开启配置。
- **Speculative Decode 内存分配器修复 (#71715)**：修复了在使用 KV 连接器（如 `--kv-offloading-size`）和 PyTorch 可扩展段配置时，草稿模型未能正确传递 `enable_cumem_allocator` 的问题。
- **Rust 前端默认值修复 (#71714)**：修复了 Rust 前端中未显式提供 `repetition_detection` 参数时默认值未正确生效的问题。
- **Rust 前端工具调用修复 (#71713)**：修复了 `/v1/messages` 接口接收到 `"disable_parallel_tool_use": null` 时错误返回 400 的问题，提升了 API 兼容性。

### [PR] 模型加载与调试增强
- **FastSafetensors 加载优化 (#71712)**：优化了 `fastsafetensors` 加载器，将需要 CPU 卸载的 Engram/PLE 分片直接路由到 CPU，避免将其暂存到 GPU HBM 中导致显存浪费。
- **KV Cache 完整性检查 (#71711)**：在 Model Runner V2 中新增了采样后的 KV Cache 完整性调试检查机制，帮助捕获前向传播之外异常修改（如 RDMA 错误写入或块提前被重用）的问题。

### [Release]
近期无新版本发布。

---

## 🔀 Pull Requests

### #71719 — [[Bugfix][Spec Decode][PP] Share the target input embedding with drafters without per-model opt-in](https://github.com/vllm-project/vllm/pull/71719)
- **作者**: xsxszab  **时间**: 2026-12-04 09:06 CST
- **标签**: bug, documentation, speculative-decoding, ci/build, llama, qwen, deepseek, gpt-oss, mrv2, mistral, kimi, minimax
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  Drafters run on the last PP stage and, as at PP=1, share the target's input embedding through `maybe_share_target_embed`. Under PP the last stage holds that embedding only when the target model opts in: 17 models build it behind `spec_decode_needs_targe…

### #71718 — [[Perf][MoE] Route 256-expert top-8 biased sigmoid with muse_spark_routing](https://github.com/vllm-project/vllm/pull/71718)
- **作者**: sawsa307  **时间**: 2026-12-04 09:00 CST
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  `fused_topk_bias` runs sigmoid + bias routers through `topk_sigmoid`. Rows with a correction bias use the shuffle-butterfly loop in `topkGating`: #62912 added the `redux.sync` path only for rows without a bias. For 256 experts and top-8, the existing `m…

### #71717 — [[Perf][MRV2] Read grammar bitmasks over UVA](https://github.com/vllm-project/vllm/pull/71717)
- **作者**: njhill  **时间**: 2026-12-04 08:57 CST
- **标签**: mrv2
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  `StructuredOutputsWorker.apply_grammar_bitmask` copies the grammar bitmask and its row mapping to GPU buffers every step that has structured-output requests: two pinned staging allocations, two H2D copies on a side stream, and two cross-stream waits. Th…

### #71716 — [[Attention][DCP] Stream the a2a LSE combine through fixed-size buffers](https://github.com/vllm-project/vllm/pull/71716)
- **作者**: nehmathe2  **时间**: 2026-12-04 08:43 CST
- **摘要**: <!-- markdownlint-disable -->  ## Overview  Caps the memory of the DCP all-to-all LSE combine (`dcp_a2a_lse_reduce`). Large batches are streamed through two fixed-size send/recv buffer pairs, instead of allocating buffers that grow with the batch. This fixes the out-of-memory error in `_dcp_a2a_send…

### #71715 — [[Bugfix][Spec Decode] Propagate enable_cumem_allocator to the draft ModelConfig](https://github.com/vllm-project/vllm/pull/71715)
- **作者**: alexiordan  **时间**: 2026-12-04 08:31 CST
- **标签**: bug, speculative-decoding, mrv2
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  With a KV connector (e.g. `--kv-offloading-size`) and `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True`, `VllmConfig` requires `--enable-cumem-allocator`. Passing it lets the target config validate, but a Qwen4Exp server with MTP still fails at startup…

### #71714 — [[Bugfix][Rust Frontend] Default omitted repetition_detection fields](https://github.com/vllm-project/vllm/pull/71714)
- **作者**: Heman10x-NGU  **时间**: 2026-12-04 08:31 CST
- **标签**: bug, rust
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  Python's `RepetitionDetectionParams` (`vllm/sampling_params.py`) defaults `max_pattern_size`, `min_pattern_size`, and `min_count` to `0`, and documents `max_pattern_size=0` as disabling detection. In Rust, `RepetitionDetectionParams` (`rust/src/engine-c…

### #71713 — [[Rust Frontend] Accept null disable_parallel_tool_use on /v1/messages](https://github.com/vllm-project/vllm/pull/71713)
- **作者**: Heman10x-NGU  **时间**: 2026-12-04 08:31 CST
- **标签**: rust
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  On the Rust frontend, `/v1/messages` and `/v1/messages/count_tokens` return a 400 when a request sends `"tool_choice": {"type": "auto", "disable_parallel_tool_use": null}`:  ``` Failed to deserialize the JSON body into the target type: invalid type: nul…

### #71712 — [[Model Loader] Route CPU-offloaded Engram/PLE shards off GPU in fastsafetensors](https://github.com/vllm-project/vllm/pull/71712)
- **作者**: gvlady-modal  **时间**: 2026-12-04 08:16 CST
- **摘要**: ## Purpose  `--load-format fastsafetensors` currently passes every `.safetensors` file to `ParallelLoader(device="cuda:...")`, which stages whole shard files in GPU HBM (`FilesBufferOnDevice`) and clones each tensor in `shuffle()` before broadcasting.  On checkpoints with oversized row-gathered Engr…

### #71711 — [[Debug] Add sampled KV cache integrity check to Model Runner V2](https://github.com/vllm-project/vllm/pull/71711)
- **作者**: njhill  **时间**: 2026-12-04 08:13 CST
- **标签**: mrv2
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  KV cache contents can be changed after they were written by things outside the forward pass: a stray or misdirected RDMA write from a KV connector, or a block freed and reused while another request still references it. Such corruption is silent — the af…

### #71710 — [[ROCm][Kimi-K3.1] Hide rs_chunk's slot sums behind its pushes](https://github.com/vllm-project/vllm/pull/71710)
- **作者**: nehmathe2  **时间**: 2026-12-04 08:12 CST
- **标签**: rocm, kimi
- **摘要**: <!-- Title: [ROCm][Kimi-K3.1] Hide rs_chunk's slot sums behind its pushes --> <!-- Base: vllm-project/vllm k31-amd-tracking. Head: nehmathe2/vllm kk31-amd/sp-rs-chunk-overlap (bb146540e9) --> <!-- markdownlint-disable -->  ## Overview  Speeds up `SPCollectives.rs_chunk`, the reduce-scatter behind th…
