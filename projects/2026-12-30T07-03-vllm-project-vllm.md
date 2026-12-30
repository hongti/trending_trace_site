# vllm-project/vllm — 动态追踪

> 生成时间: 2026-12-30 15:03 CST

## AI 总结

以下是 **vllm-project/vllm** 仓库近期动态的中文摘要：

### 🚀 Release (发布)
本批次动态中未包含版本发布信息。

### 💬 Issue (议题)
本批次动态中未包含 Issue 动态。

### 🔧 Pull Request (拉取请求)
近期的 PR 主要围绕 **性能优化、关键 Bug 修复以及测试/基础设施解耦** 展开：

*   **性能优化**
    *   **Gemma4 模板渲染加速 (#78964)：** 修复了 `gemma4` 工具聊天模板在长对话（多轮工具调用）中渲染时间呈二次方增长的问题，避免触发 `VLLM_CHAT_TEMPLATE` 超时。
    *   **Rust 前端解析加速 (#78962)：** 优化了 Completions 请求中 token ID 数组的解析性能，避免了 Serde 反序列化时的重复缓冲开销。
    *   **Mooncake KV Connector 优化 (#78958)：** 将多个 GPU 块打包进单个 Store key 中，大幅减少了长上下文（如百万 token）下创建 Store 对象带来的开销。

*   **重要 Bug 修复**
    *   **异步 HTTP URL 编码修复 (#78963)：** 修复了在异步路径获取远程媒体时，直接传递原始 URL 导致 `aiohttp` 破坏百分号编码（percent-encoded）的问题。
    *   **Llama4 MoE 路由修复 (#78960)：** 修复了 Llama4 在传给 FlashInfer MoE-EP 之前，未正确应用 top-1 路由权重的问题。
    *   **量化配置匹配修复 (#78959)：** 修复了 `--quantization humming` 错误读取第一个包含 "Linear" 的 compressed-tensors 分组的问题，现在能按层正确匹配混合正则目标。
    *   **EPD Profiling 修复 (#78955)：** 修复了 EPD 示例代理中的 3 个性能分析 Bug（包括无 body 请求返回 HTTP 500 错误，以及 worker 停止逻辑异常）。

*   **测试与基础设施改进**
    *   **Metrics 增强 (#78956)：** 允许向 `get_metrics_snapshot` 传入自定义的 Prometheus registry，支持 NeMo RL 多前端共享引擎时的指标聚合。
    *   **测试清理与解耦 (#78961, #78957)：** 移除了 `test_engine_core_tp` 中过时的断言；将剩余的调度器和 KV 连接器测试与 `block_pool` 彻底解耦，对齐了相关 RFC 架构规范。

---

## 🔀 Pull Requests

### #78964 — [[Bugfix][Perf] Break out of forward scans in Gemma4 tool chat template (quadratic render time)](https://github.com/vllm-project/vllm/pull/78964)
- **作者**: guslcho1010-cmyk  **时间**: 2026-12-30 14:59 CST
- **标签**: bug, documentation
- **摘要**: ### Motivation  `examples/tool_chat_template_gemma4.jinja` renders in time quadratic in the number of messages, so long agentic conversations (many tool call / tool result turns) hit `VLLM_CHAT_TEMPLATE_RENDER_TIMEOUT` (30s by default) and fail with HTTP 500.  Root cause: inside the outer loop over …

### #78963 — [[Bugfix] Preserve percent-encoded URLs in async HTTPConnection (aiohttp)](https://github.com/vllm-project/vllm/pull/78963)
- **作者**: HowieYin  **时间**: 2026-12-30 14:58 CST
- **标签**: bug
- **摘要**: ### Motivation  When fetching remote media over the async path (`HTTPConnection.get_async_response` -> `aiohttp.ClientSession.get`), passing a raw `str` URL causes `aiohttp` to construct `yarl.URL(url, encoded=False)` by default. `yarl` decodes and re-normalizes percent-encoded characters in both th…

### #78962 — [[Rust Frontend][Perf] Speed up parsing of token ID arrays in completions](https://github.com/vllm-project/vllm/pull/78962)
- **作者**: reidliu41  **时间**: 2026-12-30 14:52 CST
- **标签**: rust
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  <!-- Concisely state the problem and its cause (for features and refactors, the motivation; for performance, the bottleneck). For bug fixes, give the root-cause analysis here: what caused the problem and how it was identified. Link relevant issues and P…

### #78961 — [[CI][Test] Drop stale num_cpu_blocks assertion from test_engine_core_tp](https://github.com/vllm-project/vllm/pull/78961)
- **作者**: chaojun-zhang  **时间**: 2026-12-30 14:48 CST
- **摘要**: ### Motivation  `tests/v1/engine/test_engine_core.py::test_engine_core_tp` fails with `assert all(x is not None for x in num_cpu_blocks)`. Nothing in `main` assigns `cache_config.num_cpu_blocks` any more, so it stays `None`. Seen in https://buildkite.com/vllm/ci/builds/113874 (job `:intel: (BMG) V1 …

### #78960 — [[Bugfix][MoE] Apply input routing weights before passthrough experts](https://github.com/vllm-project/vllm/pull/78960)
- **作者**: adenzhou1350  **时间**: 2026-12-30 14:45 CST
- **标签**: bug, documentation
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  Llama4 applies its top-1 routing weight before the first expert projections. The passthrough prepare path forwards the original input and non-unit weights to FlashInfer MoE-EP, where weighting occurs before FC2. Moving the multiplication across SiLU is …

### #78959 — [[Bugfix][Quantization] Match Humming compressed-tensors groups per layer](https://github.com/vllm-project/vllm/pull/78959)
- **作者**: adenzhou1350  **时间**: 2026-12-30 14:45 CST
- **标签**: bug, documentation, quantization
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  `--quantization humming` reads the first compressed-tensors group containing the literal `Linear`, rather than the group matching each layer. Mixed regex-targeted checkpoints can therefore select the wrong weight schema and fail to load. On the publishe…

### #78958 — [[Draft][KV Connector][Mooncake] Pack multiple GPU blocks into one Store key](https://github.com/vllm-project/vllm/pull/78958)
- **作者**: justadogistaken  **时间**: 2026-12-30 14:44 CST
- **标签**: documentation, kv-connector, mooncake
- **摘要**: <!-- markdownlint-disable --> <!-- Suggested title: [KV Connector][Mooncake] Pack multiple GPU blocks into one Store key -->  ### Motivation  The rank-local `MooncakeStoreConnector` creates one Store object per physical KV block for each cache group and layer range. With 64-token blocks, a 1,048,576…

### #78957 — [[Test][KV Cache] Decouple remaining scheduler and connector tests from block_pool](https://github.com/vllm-project/vllm/pull/78957)
- **作者**: 6Riemann9  **时间**: 2026-12-30 14:44 CST
- **标签**: kv-connector, scheduler, nixl
- **摘要**: ### Motivation  Follow-up to #78601 and aligned with RFC #72875 / PR #72882: several remaining scheduler and KV connector tests still accessed `kv_cache_manager.block_pool` / `manager.block_pool` directly even though public `KVCacheManager` APIs already cover those operations.  This PR migrates thos…

### #78956 — [[Metrics] Allow passing a Prometheus registry to `get_metrics_snapshot`](https://github.com/vllm-project/vllm/pull/78956)
- **作者**: ShuoleiWang  **时间**: 2026-12-30 14:34 CST
- **标签**: documentation
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  `get_metrics_snapshot()` always reads from the module-level `REGISTRY`. When multiple HTTP frontends share an engine, NeMo RL replaces `reader.REGISTRY` to read their combined metrics. This also changes what other callers of `get_metrics_snapshot()` see…

### #78955 — [[Bugfix][EPD] Fix profiling requests and stop the same workers](https://github.com/vllm-project/vllm/pull/78955)
- **作者**: calvin0327  **时间**: 2026-12-30 14:34 CST
- **标签**: bug, documentation, kv-connector
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  This PR fixes **three profiling bugs** in the EPD example proxy. All three affect both static and dynamic routing.  1. **Bodyless profiling requests fail with HTTP 500.** `vllm bench serve --profile` sends POST requests to `/start_profile` and `/stop_pr…
