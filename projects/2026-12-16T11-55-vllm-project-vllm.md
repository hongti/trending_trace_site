# vllm-project/vllm — 动态追踪

> 生成时间: 2026-12-16 19:55 CST

## AI 总结

以下是 **vllm-project/vllm** 仓库近期动态的中文摘要：

### 📋 Issue 动态
* **功能请求**：建议为 pooling 引擎挂载进程检查点生命周期相关的端点（如 `/checkpoint/prepare` 等），以完善相关机制（#74947）。
* **性能优化提案**：提议针对 AMD MI355X (gfx950) 硬件环境，优化 `MiniMax-M3.1-Flash` 模型在 vLLM 上的性能表现（#74945）。

### 🔧 PR 动态
**新特性与架构改进**
* **基准测试增强**：`bench serve` 新增支持 per-request 的 `max_itl`（Token 间延迟）SLO 指标，因相同的平均 TPOT 在不同间隔下用户体验差异巨大，该特性能更精准评估服务性能（#74944）。
* **前端路由重构**：按预期调用者（客户端推理、内部探测、实例控制等）对 Python HTTP 路由进行分类，便于通过 URL 前缀区分并提升安全性（#74942）。
* **多模态整合**：将多模态预处理设置统一整合至 renderer 中（#74936）。

**重要 Bug 修复**
* **DeepSeek-V4.1 权重加载**：修复在快速启动模式下，通过预处理权重加载 DeepSeek-V4.1 时的兼容性问题（#74939）。
* **gpt_oss 模型离线推理**：注册 `HarmonyRenderer`，修复 `gpt_oss` 模型在离线 `LLM.chat()` 中未正确使用 Harmony 渲染器的问题（#74943）。
* **前端安全与健壮性**：增强对 `/abort_requests` 和 scale 请求体的 JSON 字段校验，拒绝格式错误的请求（#74940）。
* **基准测试修复**：修复 `openai-audio` 后端在 `--extra-body` 设置为非空字典时导致请求全部失败的问题（#74937）。
* **P2P/ZMQ 连接**：为每个控制连接分配独立的 ZMQ routing id，修复测试中 P2P 会话状态间歇性异常的问题（#74946）。
* **文档修复**：修正 CI 失败复现命令的路径指南错误（#74941）。

**测试增强**
* 为 GDN 模型上使用 ngram 投机解码时，加入单 token prompt 场景增加测试覆盖（#74948）。

### 🚀 Release 动态
* 本次提供的数据中无 Release 相关信息。

---

## 🐛 Issues

### #74947 — [[Feature]: Process-checkpoint lifecycle endpoints for pooling engines](https://github.com/vllm-project/vllm/issues/74947)
- **作者**: lidoraz  **时间**: 2026-12-16 19:40 CST
- **标签**: pooling
- **摘要**: ### What  The process-checkpoint lifecycle added in #62570 — `POST /checkpoint/prepare`, `GET /checkpoint/status`, `POST /checkpoint/resume`, and `--checkpoint-prepare-on-startup` — is only mounted for generate engines. A pooling server (embed / classify / token_embed / token_classify) started with …

### #74945 — [[ROCm][AMD] MiniMax-M3.1-Flash gfx950 / MI355X Performance Optimization (vLLM)](https://github.com/vllm-project/vllm/issues/74945)
- **作者**: vorapolsiloai  **时间**: 2026-12-16 19:25 CST
- **标签**: rocm, minimax
- **摘要**: ### Proposal to improve performance  Tracker for the MI355X (gfx950) optimizations of [`amd/MiniMax-M3.1-Flash-Quark-MXFP4`](https://huggingface.co/amd/MiniMax-M3.1-Flash-Quark-MXFP4) on vLLM: text and image input, TP2, NVFP4 KV and indexer caches, with and without DSpark speculative decoding. It li…

## 🔀 Pull Requests

### #74948 — [[Test][Spec Decode] Cover one-token prompts joining a running ngram decode on GDN](https://github.com/vllm-project/vllm/pull/74948)
- **作者**: lkhun9311  **时间**: 2026-12-16 19:49 CST
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  Follow-up to #69887, as @YaoleWu asked there, for the GDN regression @tanpinsiang reported in that thread. With ngram speculative decoding on a hybrid GDN model, a one-token prompt that joins a running decode got placeholder draft tokens. It then ran as…

### #74946 — [[Bugfix][KV Offload][P2P] Give each control connection its own ZMQ routing id](https://github.com/vllm-project/vllm/pull/74946)
- **作者**: orozery  **时间**: 2026-12-16 19:29 CST
- **标签**: bug, ready, nixl
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  Fixes #63740: `TestBidirectionalManager::test_lookup_expiry_allows_zmq_reconnect` fails intermittently with `P2P session did not reach the expected state` (e.g. [110997](https://buildkite.com/vllm/ci/builds/110997#01a2796c-8e7d-48e5-8196-1bdc06bd7bd9), …

### #74944 — [[Feature][Benchmark] Support a per-request max_itl SLO in bench serve](https://github.com/vllm-project/vllm/pull/74944)
- **作者**: theBestCastle97  **时间**: 2026-12-16 19:21 CST
- **标签**: documentation, performance
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  Two streams can have identical TTFT, TPOT and end-to-end latency but feel different to a user. With one token per output, gaps of 10 and 90 ms give the same 50 ms TPOT as gaps of 50 and 50 ms. Only the second stream stays within a 50 ms gap limit. Aggre…

### #74943 — [[Bugfix][Frontend] Register HarmonyRenderer so offline LLM.chat() uses Harmony for gpt_oss models](https://github.com/vllm-project/vllm/pull/74943)
- **作者**: kexinoh  **时间**: 2026-12-16 19:17 CST
- **标签**: bug, frontend, gpt-oss
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  For `gpt_oss` models, vLLM's online OpenAI serving stack (`OnlineRenderer` in `vllm/renderers/online_renderer.py`) and the Rust frontend (`HarmonyChatRenderer` in `rust/src/chat/src/renderer/selection.rs`) render chat conversations through Harmony (`ope…

### #74942 — [[Frontend] Classify Python HTTP routes by intended caller](https://github.com/vllm-project/vllm/pull/74942)
- **作者**: liaopinghua  **时间**: 2026-12-16 19:16 CST
- **标签**: documentation, frontend, cohere
- **摘要**: ### Motivation  Refs #74656, implementation step 1. The Python frontend registers client operations, probes and instance controls together. A URL prefix cannot distinguish client inference from trusted rendering, and endpoint plugins can replace just one method of a route. We need to record who shou…

### #74941 — [[Doc] Fix CI failure reproduction commands](https://github.com/vllm-project/vllm/pull/74941)
- **作者**: zydo  **时间**: 2026-12-16 19:13 CST
- **标签**: documentation, ci/build
- **摘要**: ### Motivation  The CI failure guide tells contributors to run the cleaning and rerun helpers from the repository root, but the scripts live under `.buildkite/scripts/`, so both commands fail with "no such file or directory". The rerun example also passes `test_kv_cache_events[True-tcp]`, a stale pa…

### #74940 — [[Bugfix][Frontend] Reject malformed abort and scale request bodies](https://github.com/vllm-project/vllm/pull/74940)
- **作者**: zydo  **时间**: 2026-12-16 19:12 CST
- **标签**: bug, frontend
- **摘要**: ### Motivation  Two JSON handlers trust the shape of fields past their outer `isinstance(body, dict)` check.  `POST /abort_requests` on the dev RL router reads `request_ids = body.get("request_ids")` and passes it straight to `engine.abort`, which only accepts a string or an iterable of strings. An …

### #74939 — [[Bugfix][Fast Start] Fix DeepSeek-V4.1 pre-processed weight loading compatibility](https://github.com/vllm-project/vllm/pull/74939)
- **作者**: Isotr0py  **时间**: 2026-12-16 19:08 CST
- **标签**: bug, deepseek
- **摘要**: ### Motivation  Loading DeepSeek-V4.1 from pre-processed weights via `build_model_from_processed_weights` (`--load-format model_share` and `--load-format ipc_cache` / `WeightCacheDaemon`) initializes the model under `torch.device("meta")`, installs the peer/daemon's post-processed parameters and buf…

### #74937 — [[Bugfix][Benchmark] Send dict --extra-body fields as JSON for openai-audio](https://github.com/vllm-project/vllm/pull/74937)
- **作者**: maximenewman  **时间**: 2026-12-16 19:03 CST
- **标签**: bug, performance
- **摘要**: ### Motivation  `vllm bench serve --backend openai-audio` fails every request when `--extra-body` sets `vllm_xargs` to a non-empty dict, for example `{"vllm_xargs": {"demo_key": "demo_value"}}`.  Audio requests are sent as multipart forms, and `async_request_openai_audio` converts every field with `…

### #74936 — [[Renderer][Entrypoint] Consolidate multimodal preprocessing settings in the renderer](https://github.com/vllm-project/vllm/pull/74936)
- **作者**: noooop  **时间**: 2026-12-16 19:01 CST
- **标签**: frontend
- **摘要**: ### Motivation    ### Modifications  <!-- Concisely describe the changes contained in the PR, referencing specific components/files as appropriate. Often, a clear bulleted list is best for this. Keep the description short. If needed, more detail can be included in the "details" section and reference…
