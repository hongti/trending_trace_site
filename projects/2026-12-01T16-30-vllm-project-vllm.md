# vllm-project/vllm — 动态追踪

> 生成时间: 2026-12-02 00:30 CST

## AI 总结

以下是 **vllm-project/vllm** 仓库近期动态的中文摘要。根据提供的数据，近期活动主要集中在 Pull Requests 方面，暂无 Issue 与 Release 信息。

### ⚙️ Pull Requests (代码合并请求)

近期的 PR 主要围绕 **Rust 前端重构、ROCm 硬件性能优化、多模态功能增强及多项重要 Bug 修复**展开：

**1. Rust 前端与 gpt-oss 支持**
*   **统一解析器** (#71095): 重构 Rust 前端，使用统一的 Harmony 解析器处理 gpt-oss 输出，并移除了原有的 `oss-harmony` 依赖。
*   **原生提示词渲染** (#71094): Rust 前端现在使用原生 token writer 渲染 gpt-oss 提示词，通过内置的 tiktoken 词表进行分词。

**2. 硬件支持与性能优化**
*   **ROCm (AMD) 优化**:
    *   为 GLM-5.3-Flash 添加了 Triton KDA ReplaySSM 支持，启用了单次递归的推测解码验证 (#71096)。
    *   针对 RDNA gfx1100 显卡进行了 5 项服务端优化（如跳过权重填充、混合批次注意力等），使 Mistral-Small-24B 输出吞吐量提升 **6.1%** (#71090)。
*   **MoE 性能** (#71093): 在 SM12x 架构（如 RTX PRO 6000）上，针对 gpt-oss MXFP4 MoE 自动选择更快的 Humming 内核，取代原先的 Marlin。

**3. 新特性**
*   **多模态图像缩放** (#71092): 图像加载器新增可选的 `resize_long_edge` 设置，允许在模型预处理前按长边限制图像尺寸并保持宽高比，有效控制输入大小。
*   **DCP 支持** (#71091): 在 FlashMLA sparse 上支持 DCP ShardQ，惠及 DeepSeek-V3.2 和 GLM-5.x 等模型。

**4. 关键 Bug 修复**
*   **前端/容错性** (#71097): 当 `EngineCore` 或 TP Worker 进程意外死亡（如 GPU OOM 或被 SIGKILL）时，API 服务器现在会以非零退出码退出，增强了 RL 工作负载的容错性。
*   **Mistral Large 4 修复** (#71088, #71089): 修复了该模型无法加载 compressed-tensors 检查点的回归问题（跳过 KV-cache 量化参数检查）；并修复了 DSpark 推测解码无法从压缩张量构建草稿模型的问题。

### 📝 Issue (问题反馈)
*   *当前提供的数据中未包含 Issue 相关动态。*

### 🚀 Release (版本发布)
*   *当前提供的数据中未包含新的 Release 版本信息。*

---

## 🔀 Pull Requests

### #71097 — [[Bugfix][Frontend] Exit API server with non-zero code when engine dies](https://github.com/vllm-project/vllm/pull/71097)
- **作者**: aoshen02  **时间**: 2026-12-02 00:27 CST
- **标签**: bug, frontend
- **摘要**: ## Summary  Part of RFC #69590 (Fault Tolerance for RL Workloads in vLLM).  When an `EngineCore` or partial TP worker dies (e.g., `SIGKILL` on `Worker_TP1`, GPU XID/OOM), `watchdog_loop()` or the request error handler calls `terminate_if_errored(server, engine)` in `vllm/entrypoints/launchers/launch…

### #71096 — [[ROCm][GLM-5.3-Flash] Triton KDA ReplaySSM verify and prefix materializer](https://github.com/vllm-project/vllm/pull/71096)
- **作者**: olka-amd  **时间**: 2026-12-02 00:22 CST
- **标签**: rocm, glm
- **摘要**: ## Overview  Adds ROCm Triton ReplaySSM support (`--use-replayssm`) for GLM-5.3-Flash KDA layers (`vllm/models/glm5next/amd/kda_replayssm.py`), enabling speculative decoding verification with one recurrent-state block plus one ring block per request (`num_speculative_blocks = 1`) instead of `1 + num…

### #71095 — [[Rust Frontend] Parse gpt-oss output with a Harmony unified parser and drop `oss-harmony`](https://github.com/vllm-project/vllm/pull/71095)
- **作者**: BugenZhao  **时间**: 2026-12-02 00:17 CST
- **标签**: gpt-oss, rust
- **摘要**: ## Overview  The Rust frontend parses gpt-oss output with a dedicated `HarmonyChatOutputProcessor`. It feeds token IDs to `oss-harmony`'s `StreamableParser` and bypasses the unified parser framework, so gpt-oss gets no parser-owned output grammar and every cross-cutting output feature has to be adde…

### #71094 — [[Rust Frontend] Render gpt-oss Harmony prompts with a native token writer](https://github.com/vllm-project/vllm/pull/71094)
- **作者**: BugenZhao  **时间**: 2026-12-02 00:17 CST
- **标签**: gpt-oss, rust
- **摘要**: ## Overview  The Rust frontend renders gpt-oss prompts by lowering the request into `oss-harmony`'s `Message`/`Conversation` types and letting the crate tokenize them with its own embedded tiktoken vocabulary. This PR replaces that with a native token writer, in the same style as the other native re…

### #71093 — [[Perf][MoE] Prefer Humming over Marlin for gpt-oss MXFP4 MoE on SM12x](https://github.com/vllm-project/vllm/pull/71093)
- **作者**: hclsys  **时间**: 2026-12-02 00:06 CST
- **标签**: documentation, gpt-oss
- **摘要**: ## Overview  On SM12x (RTX PRO 6000, DGX Spark), gpt-oss MXFP4 MoE auto-selects Marlin. Humming is faster at the same or better accuracy, so put it right ahead of Marlin there. Part of Phase 2 of #65560.  ## Claims  - SM12x family, gpt-oss MXFP4 MoE, `--moe-backend auto`: Humming instead of Marlin. …

### #71092 — [[Multimodal] Add opt-in image downscaling by long edge](https://github.com/vllm-project/vllm/pull/71092)
- **作者**: f1052063  **时间**: 2026-12-02 00:04 CST
- **标签**: documentation, multi-modality
- **摘要**: ## Overview  Add an optional `resize_long_edge` setting to the Python image loader. Operators can cap image dimensions before model preprocessing while preserving the aspect ratio. Refs #70840, item 4.  ## Claims  - Set `--media-io-kwargs '{"image":{"resize_long_edge":512}}'` to fit images within 51…

### #71091 — [[DCP] Support DCP ShardQ on FlashMLA sparse](https://github.com/vllm-project/vllm/pull/71091)
- **作者**: cjackal  **时间**: 2026-12-02 00:03 CST
- **摘要**: > **Merge after #69465**. With this PR alone, `DeepseekV32Attention` models (DeepSeek-V3.2, GLM-5.x) served with `--kv-cache-dtype fp8_ds_mla` and DCP == TP would start taking DCP ShardQ steps and crash in `shard_q`, as they already do on FlashInfer today. #69465 fixes that path. The two PRs touch d…

### #71090 — [[ROCm][RDNA][Perf] gfx1100 serving fixes: weight-pad skip, TRITON_ATTN mixed batches, QuickReduce on gfx11, prefix_prefill unroll](https://github.com/vllm-project/vllm/pull/71090)
- **作者**: mstankov-amd  **时间**: 2026-12-01 23:06 CST
- **标签**: rocm, nvidia
- **摘要**: ## Overview  Five small, independent ROCm/RDNA fixes, one commit each, found while profiling Mistral-Small-24B serving on Radeon PRO W7900 (gfx1100). Together they give **+6.1 %** output throughput on `vllm bench throughput` at TP=2 with the default backend and no flags, and accuracy is unchanged. R…

### #71089 — [[Bugfix][Mistral] Build quantized Mistral Large 4 DSpark drafts from compressed-tensors](https://github.com/vllm-project/vllm/pull/71089)
- **作者**: afierka-intel  **时间**: 2026-12-01 23:02 CST
- **标签**: bug, quantization, mistral, dflash
- **摘要**: ## Overview  DSpark speculative decoding cannot load the in-checkpoint draft of [RedHatAI/Mistral-Large-4-1T-A52B-MXFP4xFP8](https://huggingface.co/RedHatAI/Mistral-Large-4-1T-A52B-MXFP4xFP8), which quantizes the draft (block-FP8 `joint_proj`, `target_projection`, attention `wq`/`wo`; MXFP4 FFN). Th…

### #71088 — [[Bugfix][Mistral] Skip KV-cache quantization params in the Mistral Large 4 loader check](https://github.com/vllm-project/vllm/pull/71088)
- **作者**: afierka-intel  **时间**: 2026-12-01 23:02 CST
- **标签**: bug, quantization, mistral
- **摘要**: ## Overview  Regression: Mistral Large 4 no longer loads compressed-tensors checkpoints without a KV-cache scheme, e.g. [RedHatAI/Mistral-Large-4-1T-A52B-MXFP4xFP8](https://huggingface.co/RedHatAI/Mistral-Large-4-1T-A52B-MXFP4xFP8). Since #63097 compressed-tensors attaches its KV-cache method to `ML…
