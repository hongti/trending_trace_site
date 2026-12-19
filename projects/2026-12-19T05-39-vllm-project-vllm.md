# vllm-project/vllm — 动态追踪

> 生成时间: 2026-12-19 13:39 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm** 近期动态的中文摘要：

### 📋 Issue 动态
本期共有 3 个活跃 Issue，主要涉及共享前缀性能优化及连接器 Bug：
* **性能与架构优化建议**：提出在多候选评分/多问题分类场景下，将文档及其已知短后缀在 `EngineCore` 的因果池化阶段保持在一起（#75753），并在标准注意力基准测试中引入可选的共享前缀布局以跨请求组共享 KV 页面（#75750），旨在提升短查询的注意力性能。
* **连接器 Bug 报告**：指出 `MultiConnector.get_finished_count()` 在子连接器返回 `None` 时会静默返回 `None` 的缺陷（#75748）。

### 🔧 Pull Request 动态
本期共有 10 个 PR，主要聚焦于 KV 传输/P2P 连接修复、模型加载健壮性以及底层性能优化：

**重要修复：**
* **KV 传输与 P2P 修复**：修复 NIXL push 模式下并行采样子请求未通过自身 transfer ID 正确配对的问题（#75756）；清理 P2P 长连接会话中 `_kv_to_session` 防止无限增长（#75755），并为被拒绝的 P2P 握手增加重连退避机制以避免频繁重连风暴（#75754）；修复 `MultiConnector` 返回 `None` 的 Bug 并规范化 `world_size`（#75751，修复 #75748）。
* **模型加载修复**：使 Run:ai streamer 拒绝缺失权重的 checkpoint，避免参数保持初始值导致输出静默出错（#75745）。
* **工具解析修复**：修复 Muse Glimmer 模型中 ATEM 转义参数名的解码问题（#75744）。

**新特性与优化：**
* **MoE 性能加速**：使用 CuTe DSL 加速 EPLB（专家并行负载均衡）单副本路由，通过本地合并线程块更新来减少全局计数器竞争（#75752）。
* **ROCm 生态改进**：将 ROCm Docker 镜像的 `AMD_KERNELS_TAG` 升级至新版本，引入 10 个上游合并 PR（#75747）；在 ROCm 回退至 Triton decode 内核时，增加未使用自定义 paged attention 内核的具体原因日志（#75746）。
* **代码审查工具**：新增可重现的独立智能体审查工具，便于贡献者本地运行审查（#75749）。

### 🚀 Release 动态
近期无新的 Release 版本发布。

---

## 🐛 Issues

### #75753 — [[RFC]: Group short suffixes by document for shared-prefix scoring with causal pooling](https://github.com/vllm-project/vllm/issues/75753)
- **作者**: Gwatermelon  **时间**: 2026-12-19 13:08 CST
- **标签**: pooling
- **摘要**: ### Motivation  Can we keep a document and its short, known suffixes together all the way through causal pooling in EngineCore?  This came up in JEV-style multi-question classification. Given several unrelated documents, each with many short queries, we need the last hidden state of each `document +…

### #75750 — [[Performance] Benchmark short-query attention with shared KV pages across groups of requests](https://github.com/vllm-project/vllm/issues/75750)
- **作者**: Gwatermelon  **时间**: 2026-12-19 12:49 CST
- **摘要**: ### Proposal  I'd like to add an opt-in shared-prefix layout to the standard (non-MLA) runner in `benchmarks/attention_benchmarks`.  In multi-candidate scoring, several independent documents can be ready at once. Each document has many short continuations. Within a group, the continuations read the …

### #75748 — [[Bug]: MultiConnector.get_finished_count() silently returns None when one child returns None](https://github.com/vllm-project/vllm/issues/75748)
- **作者**: hhb  **时间**: 2026-12-19 12:22 CST
- **摘要**: ### Describe the bug  In `vllm/distributed/kv_transfer/kv_connector/v1/multi_connector.py`, `MultiConnector.get_finished_count()` currently does:  ```python child_counts = [     connector.get_finished_count() for connector in self._connectors ] if any(count is None for count in child_counts):     re…

## 🔀 Pull Requests

### #75756 — [[Bugfix][NIXL] Pair push mode parallel sampling children by their own transfer id](https://github.com/vllm-project/vllm/pull/75756)
- **作者**: lkhun9311  **时间**: 2026-12-19 13:33 CST
- **标签**: bug, documentation, kv-connector, rust, nixl
- **摘要**: ### Motivation  Fixes #72947.  NIXL push mode pairs a prefill (P) request with its decode (D) request only by the router's `transfer_id`. With parallel sampling (`n > 1`) every child carries the same `transfer_id`. When the children's D registrations reach P before the matching prefill blocks are re…

### #75755 — [[Bugfix][KV Offload][P2P] Clear _kv_to_session entries when outbound rounds finish](https://github.com/vllm-project/vllm/pull/75755)
- **作者**: AdamAlhousiki  **时间**: 2026-12-19 13:32 CST
- **标签**: bug, nixl
- **摘要**: ## Purpose  Prevent unbounded growth of `P2PSecondaryTierManager._kv_to_session` on long-lived P2P peer sessions.  `_poll_once` previously added every non-empty `FetchMsg` `kv_request_id` to `_kv_to_session`, and only removed entries in `on_request_finished` (prefiller-side), on a terminal empty `Fe…

### #75754 — [[Bugfix][KV Offload][P2P] Apply reconnect backoff on rejected peer handshakes](https://github.com/vllm-project/vllm/pull/75754)
- **作者**: AdamAlhousiki  **时间**: 2026-12-19 13:26 CST
- **标签**: bug, nixl
- **摘要**: ## Purpose  Stop rejected P2P peer handshakes from reconnecting and churning every poll cycle.  When `P2PSession._on_connect` rejects an incompatible peer (`block_len`, `config_fingerprint`, `hash_seed`, `transport_compat`, or `ConnectMsg.validate` failures), `data_plane_fault` stays `None`. As a re…

### #75752 — [[MoE][EPLB] Accelerate single-replica routing with CuTe DSL](https://github.com/vllm-project/vllm/pull/75752)
- **作者**: Heisenberg-Yin  **时间**: 2026-12-19 12:58 CST
- **摘要**: ### Motivation  When EPLB records expert load, many tokens can contend on the same global counters. With a single physical replica per expert, a thread block can combine its updates locally. When recording is disabled, the same CUDA graph still needs to remap IDs.  **Draft dependency** — This builds…

### #75751 — [[Bugfix][KV Connector] Normalize world_size in MultiConnector.get_finished_count()](https://github.com/vllm-project/vllm/pull/75751)
- **作者**: hhb  **时间**: 2026-12-19 12:50 CST
- **标签**: bug, kv-connector
- **摘要**: ## Purpose Fixes #75748.  `KVOutputAggregator` applies a single expected completion report count to `finished_sending` and `finished_recving` alike, where `None` (or `0`) means every worker reports (`world_size`).  Previously, `MultiConnector.get_finished_count()` returned `None` whenever any child …

### #75749 — [[Tools] Add reproducible independent agent review](https://github.com/vllm-project/vllm/pull/75749)
- **作者**: FireHorseAutumn  **时间**: 2026-12-19 12:43 CST
- **标签**: documentation, ci/build, agents
- **摘要**: ### Motivation  In [#59665](https://github.com/vllm-project/vllm/issues/59665#issuecomment-6073145241), @vadiklyutiy proposed a contributor-run reviewer with a local vLLM checkout, fresh context, and real GPU correctness checks. This PR implements that direction.  The missing piece is a reproducible…

### #75747 — [[ROCm][Docker] Bump AMD_KERNELS_TAG to v20261219.04+092b402](https://github.com/vllm-project/vllm/pull/75747)
- **作者**: benenzhu  **时间**: 2026-12-19 12:22 CST
- **标签**: rocm, ci/build
- **摘要**: ### Motivation  `docker/Dockerfile.rocm` pins `AMD_KERNELS_TAG` to `v20261215.01+4e5d7fd`. This PR moves the pin to `v20261219.04+092b402` (`Inferact/amd-kernels@092b402`), which brings in 10 merged PRs of gfx950 kernel optimizations and new op-entry features (fused EP shared expert, sorted/ring-pla…

### #75746 — [[ROCm] Log why the custom paged attention kernel is not used](https://github.com/vllm-project/vllm/pull/75746)
- **作者**: SRKRZ23  **时间**: 2026-12-19 12:05 CST
- **标签**: rocm
- **摘要**: ### Motivation  On ROCm, `chunked_prefill_paged_decode` falls back to the Triton decode kernel when the custom paged attention kernel cannot be used, and logs only:  ``` Cannot use ROCm custom paged attention kernel, falling back to Triton implementation. ```  `use_rocm_custom_paged_attention()` has…

### #75745 — [[Bugfix][Model Loader] Reject checkpoints with missing weights in the Run:ai streamer](https://github.com/vllm-project/vllm/pull/75745)
- **作者**: yezhengli-Mr9  **时间**: 2026-12-19 11:41 CST
- **标签**: bug
- **摘要**: ﻿### Motivation  Fixes #75730.  With `--load-format runai_streamer`, a checkpoint missing a model parameter loads without any error. The parameter keeps its initial value and the outputs silently change. With `auto`, the same checkpoint fails with `Following weights were not initialized from checkpo…

### #75744 — [[Bugfix][Tool Parser] Decode escaped Muse ATEM parameter names](https://github.com/vllm-project/vllm/pull/75744)
- **作者**: theBestCastle97  **时间**: 2026-12-19 11:39 CST
- **标签**: bug, tool-calling
- **摘要**: ### Motivation  The [Muse Glimmer 1.5 template](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/blob/main/chat_template.jinja) escapes ATEM parameter names in `esc_attr`. Both Muse parsers use the encoded name as the argument key. Given a string property named `a&b`, the parser engine return…
