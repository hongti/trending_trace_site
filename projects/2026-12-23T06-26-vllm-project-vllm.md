# vllm-project/vllm — 动态追踪

> 生成时间: 2026-12-23 14:26 CST

## AI 总结

以下是 **vllm-project/vllm** 仓库近期动态的中文摘要：

### 📌 Issue 动态
1. **Mooncake 混合连接器端口冲突导致启动挂起 (#77110)**
   - **问题**：在非 MoE 模型且数据并行（DP > 1）的场景下，`MooncakeHybridConnector` 的辅助通道会派生出相同的握手端口，导致进程冲突并使启动挂起。
2. **ROCm 平台 Muse Glimmer 1.5 30B 及 DFlash2 适配进度追踪 (#77109)**
   - **提案**：旨在追踪 Muse Glimmer 1.5 30B 检查点及其 DFlash2 助手在 RDNA 3 / 3.5 / 4 架构 Radeon GPU 上的测试和启用情况，明确各组件的组合兼容性。

### 🚀 PR 动态
**安全与修复**
- **Mooncake 安全限制 (#77108)**：修复安全漏洞，将 Mooncake 引导查询限制在已配置的源内，防止 worker 盲目信任请求元数据中的 `remote_bootstrap_addr`。
- **Mamba 混合模型状态缓存修复 (#77104)**：修复带有前缀缓存和投机解码的混合（Mamba/GDN）模型在 3 个及以上流水线阶段时，可能错误缓存旧的递归状态并引发静默错误的问题。
- **MiniMax-M3 内存峰值限制 (#77106)**：通过分块执行 vision tower 的前向传播，解决多模态启动时因视频批次过大导致的峰值激活内存溢出问题。

**新特性与功能增强**
- **插件实时修改引擎状态 (#77107)**：允许外部控制器通过 `vllm.general_plugins` 在引擎核心进程中运行实时更改，无需直接打补丁修改 `EngineCore`。
- **Rust 前端动态格式选择 (#77105)**：优化 `--chat-template-content-format auto` 模式，Rust HF 渲染器现在能基于每条消息的角色和媒体类型单独选择最合适的内容格式。

**性能与内核优化**
- **多 LoRA 解码性能优化 (#77102)**：避免在单 ID 检查时重复构建适配器注册表和复制缓存，提升多 LoRA 解码效率。
- **ROCm FlyDSL NVFP4 MoE 内核 (#77101，WIP)**：为 RDNA 3 / 3.5 添加仅权重的 W4A16 MoE 专家网络路径，替代需软件解码的 Triton fallback 方案，提升性能。
- **HiSparse 注意力 KV 准备共享 (#77100)**：在 sparse MLA 和 Qwen4 QSA 之间共享 KV 准备逻辑，优化混合 HiSparse 批次下的 GPU 缓存读取效率。

**构建与工程**
- **FlashMLA 与 Torch 链接优化 (#77099)**：移除原生模块中不必要的 Torch 链接，并整合 FlashMLA 扩展，减少不必要的依赖耦合。
- **CODEOWNERS 规则聚焦 (#77103)**：调整审查规则，使构建系统维护者的审查请求聚焦于打包和构建，避免收到无关的日常 CI 和测试变更请求。

### 📦 Release 动态
- 最近周期内无新版本发布记录。

---

## 🐛 Issues

### #77110 — [[Bug]: MooncakeHybridConnector: non-MoE models with DP>1 bind the same handshake port, hanging startup](https://github.com/vllm-project/vllm/issues/77110)
- **作者**: syntheticfeather  **时间**: 2026-12-23 14:23 CST
- **标签**: bug
- **摘要**: ### Your current environment  <details> <summary>The output of <code>python collect_env.py</code></summary>  ```text Collecting environment information... ==============================         System Info ============================== OS                           : openEuler 24.03 (LTS-SP4) (aarch…

### #77109 — [[RFC]: [ROCm] Track Muse Glimmer 1.5 30B and DFlash2 enablement on RDNA 3, 3.5 and 4](https://github.com/vllm-project/vllm/issues/77109)
- **作者**: big-yellow-duck  **时间**: 2026-12-23 14:20 CST
- **摘要**: ### Motivation  The official Muse Glimmer 1.5 30B checkpoints and their DFlash2 assistants need several pieces to work together on Radeon GPUs. Users need to know which combinations have been tested, and contributors need a place to coordinate changes to weight loading, dense linear kernels and atte…

## 🔀 Pull Requests

### #77108 — [[Security] Restrict Mooncake bootstrap queries to configured origins](https://github.com/vllm-project/vllm/pull/77108)
- **作者**: HDTX-code  **时间**: 2026-12-23 14:09 CST
- **标签**: documentation, kv-connector, mooncake
- **摘要**: ### Motivation  On the Mooncake decode path, `remote_bootstrap_addr` is supplied through request transfer metadata and reaches `MooncakeConnectorWorker._connect_to_prefiller_bootstrap`. The worker previously appended `/query` and issued an HTTP GET without checking the destination, allowing an admit…

### #77107 — [[Core][Plugins] Run plugin-registered live changes in the engine core under a keep-pause](https://github.com/vllm-project/vllm/pull/77107)
- **作者**: kimseunghyun-kr  **时间**: 2026-12-23 14:05 CST
- **标签**: documentation, ci/build
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  A controller outside vLLM cannot change a running engine today without a patch to `EngineCore`. A `vllm.general_plugins` package already loads in the engine core process, but it has no supported way to:  - run code in the engine core on request, - hold …

### #77106 — [[Bugfix][MiniMax-M3] Chunk eager vision tower forward to bound peak activation memory](https://github.com/vllm-project/vllm/pull/77106)
- **作者**: khluu  **时间**: 2026-12-23 14:00 CST
- **标签**: bug, minimax
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  After #67353, vLLM's multimodal startup encoder profiling sizes dummy video batches to fill `MiniMaxM3VLProcessingInfo.get_max_video_tokens(65536)` (60,840 tokens, derived from `detail="high"` 2184×2184 × 20 frames) using default `detail="auto"` dummy v…

### #77105 — [[Rust Frontend] Choose chat content format per message in `auto` mode](https://github.com/vllm-project/vllm/pull/77105)
- **作者**: BugenZhao  **时间**: 2026-12-23 13:54 CST
- **标签**: rust
- **摘要**: ### Motivation  With `--chat-template-content-format auto` (the default), the Rust HF renderer probes once per template which roles and media types it renders as content parts. It then chose one format for the whole request: parts only if every message could be rendered as parts, otherwise strings f…

### #77104 — [[Bugfix][Core] Keep PP stages stepping until they save the last Mamba state](https://github.com/vllm-project/vllm/pull/77104)
- **作者**: XiaoyuanWang111  **时间**: 2026-12-23 13:52 CST
- **标签**: bug, scheduler
- **摘要**: ### Motivation  A hybrid (Mamba/GDN) model with prefix caching, speculative decoding and three or more pipeline stages can cache an old recurrent state. A later request that hits this block silently continues from it.  When a verify step crosses a Mamba block boundary, each stage saves the state at …

### #77103 — [[Build] Focus Harry Chen’s CODEOWNERS reviews on build and packaging](https://github.com/vllm-project/vllm/pull/77103)
- **作者**: Harry-Chen  **时间**: 2026-12-23 13:47 CST
- **标签**: ready, ci/build
- **摘要**: ### Motivation  My review work focuses on the build system and packaging. The directory-wide Buildkite rule sends me review requests for routine CI and test changes across the project, making it harder to keep up with build reviews.  ### Modifications  Remove me from the directory-wide `/.buildkite`…

### #77102 — [[Perf][LoRA] Avoid rebuilding the adapter registry for single-ID checks](https://github.com/vllm-project/vllm/pull/77102)
- **作者**: jiabaoTang  **时间**: 2026-12-23 13:40 CST
- **摘要**: ### Motivation  During multi-LoRA decode, each worker checks every requested adapter ID against a freshly materialized set of all registered IDs. Constructing that set also copies the cache into a dict. With K requested and N registered adapters the membership checks alone cost O(KN) per step, even …

### #77101 — [[ROCm][Kernel] Add FlyDSL NVFP4 W4A16 MoE experts for RDNA 3 and 3.5 (WIP)](https://github.com/vllm-project/vllm/pull/77101)
- **作者**: big-yellow-duck  **时间**: 2026-12-23 13:39 CST
- **标签**: documentation, performance, rocm, ci/build, quantization
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  **WIP draft.** On RDNA 3 and 3.5, the upstream Triton NVFP4 MoE fallback emulates activation quantization and decodes expert weights in software. This PR adds a weight-only path for workloads that can use BF16 activations. It targets routed experts inde…

### #77100 — [[HiSparse][Attention] Share KV preparation across sparse MLA and Qwen4 QSA](https://github.com/vllm-project/vllm/pull/77100)
- **作者**: ZJY0516  **时间**: 2026-12-23 13:33 CST
- **标签**: qwen, nvidia, hisparse
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  In a mixed HiSparse batch, decode can read from the hot cache while prefill needs KV staged from host. When all pages are resident, the same queries can read one GPU cache. Four sparse MLA paths and Qwen4 QSA each decided when to split the batch and whe…

### #77099 — [[Build] Remove unnecessary Torch linkage and consolidate FlashMLA extensions](https://github.com/vllm-project/vllm/pull/77099)
- **作者**: Harry-Chen  **时间**: 2026-12-23 13:27 CST
- **标签**: ready, ci/build
- **摘要**: ### Motivation  Implements Phase 1 of #77084, following #76895. Two build decisions currently tie native modules together unnecessarily.  - `define_extension_target` links Torch into every extension. Even the CPU polling helper `spinloop` has 21 direct shared-library dependencies in the audited ROCm…
