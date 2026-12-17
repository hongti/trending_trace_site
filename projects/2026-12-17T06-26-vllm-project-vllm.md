# vllm-project/vllm — 动态追踪

> 生成时间: 2026-12-17 14:26 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm** 近期动态的中文摘要：

### 📋 Issue 动态
本期未提供相关 Issue 动态。

### 🚀 Release 动态
本期未提供相关 Release 动态。

### 🔧 Pull Request 动态
近期共有 10 个 PR 合入，主要涵盖**性能优化**、**新模型特性支持**以及多项**核心 Bug 修复**。

**✨ 新特性与支持**
*   **Kimi K3.1 推测解码支持** (#75159)：为 Kimi-K3.1-Pro 引入 DFlash2 MLA drafts 支持，兼容标准解码和低延迟专用解码路径。
*   **Rust 前端负载上报** (#75160)：Rust 前端新增 ORCA `endpoint-load-metrics` 头部支持，允许后端在每次响应中向负载均衡器上报负载状态。

**⚡ 性能优化**
*   **SM90 Q8KV8 稀疏 MLA 预填充** (#75164)：针对 GLM-5.3 等 64 头模型在 TP8 环境下的布局，新增可选的 SM90 Q8KV8 sparse MLA prefill 支持。
*   **调度器快速跳过冗余查找** (#75158)：当队首请求因 GPU KV 块耗尽无法被接纳时，快速跳过冗余的 prefix/connector 查询，提升调度效率。

**🐞 Bug 修复**
*   **核心与调度修复**：
    *   修复异步 KV 加载恢复失败时未释放未写入尾块的问题 (#75157)。
    *   修复 R-SWA 模型在 gap blocks 被驱逐时可恢复会话的重置问题 (#75156)。
    *   修复异步可恢复会话在提前停止（如遇到 EOS）时未重置 Mamba 状态块的问题 (#75155)。
*   **API 与输出修复**：
    *   修复 `pop_prompt_logprobs()` 在 `flat_logprobs=True` 时错误重置类型导致后续 DELTA 步骤返回 list 的问题 (#75163)。
    *   修复 `GuidanceBackend` 在并发编译语法时 `serialized_grammar` 的数据竞争问题 (#75162)。
    *   修复混合精度 MoE 检查点基准测试中，错误采用 W8 输出头组大小而非 W4 专家组大小的问题 (#75161)。

---

## 🔀 Pull Requests

### #75164 — [[Perf][Attention] Add opt-in SM90 Q8KV8 sparse MLA prefill after Shard-Q](https://github.com/vllm-project/vllm/pull/75164)
- **作者**: leoxlhan  **时间**: 2026-12-17 14:23 CST
- **标签**: documentation, ci/build, deepseek
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  GLM-5.3 has 64 query heads, or eight per rank with TP8. Shard-Q already exchanges queries so each participating rank gets all 64 heads for its subset of tokens. That layout fits an SM90 FP8 sparse MLA kernel directly. Quantizing at this point keeps the …

### #75163 — [[Bugfix][V1] Preserve FlatLogprobs type in pop_prompt_logprobs](https://github.com/vllm-project/vllm/pull/75163)
- **作者**: kaitzu868  **时间**: 2026-12-17 14:22 CST
- **标签**: bug
- **摘要**: ## Purpose  `pop_prompt_logprobs()` always resets `self.prompt_logprobs = []` even when `flat_logprobs=True`. After the first pop, later `DELTA` steps return a `list` instead of an empty `FlatLogprobs`, and subsequent `_update_prompt_logprobs()` calls stop using `FlatLogprobs`.  Reset it to `FlatLog…

### #75162 — [[Bugfix][Structured Output] Avoid data race on serialized_grammar in GuidanceBackend](https://github.com/vllm-project/vllm/pull/75162)
- **作者**: kaitzu868  **时间**: 2026-12-17 14:17 CST
- **标签**: bug, structured-output
- **摘要**: ## Purpose  `StructuredOutputManager` compiles grammars concurrently across a `ThreadPoolExecutor` on a shared `GuidanceBackend` instance, but `GuidanceBackend.compile_grammar` stores the per-request serialized grammar on `self.serialized_grammar` (referenced nowhere else) before passing it to `llgu…

### #75161 — [[Bugfix][Benchmark] Select the W4A16 group size for mixed-precision MoE checkpoints](https://github.com/vllm-project/vllm/pull/75161)
- **作者**: twu3202  **时间**: 2026-12-17 14:15 CST
- **标签**: bug, documentation, performance
- **摘要**: ### Motivation  `benchmark_moe.py --dtype int4_w4a16` takes the first group size it finds. A W8 output head listed before W4 experts can silently change which workload the benchmark tunes.  Some checkpoints even have two different INT4 expert group sizes. Reversing `config_groups` in [this Qwen4-35B…

### #75160 — [[Rust Frontend] Report ORCA `endpoint-load-metrics` headers](https://github.com/vllm-project/vllm/pull/75160)
- **作者**: BugenZhao  **时间**: 2026-12-17 14:15 CST
- **标签**: rust
- **摘要**: ### Motivation  ORCA (Open Request Cost Aggregation, the xDS load-report format) lets a backend tell a load balancer its load on every response instead of being scraped. The Python frontend has supported it since #24905: a request that sends `endpoint-load-metrics-format: TEXT` or `JSON` gets an `en…

### #75159 — [[Spec Decode][Kimi K3.1] Support DFlash2 MLA drafts with stock and latency-specialized decode](https://github.com/vllm-project/vllm/pull/75159)
- **作者**: roborluo  **时间**: 2026-12-17 14:14 CST
- **标签**: speculative-decoding, needs-rebase, mrv2, dflash, kimi
- **摘要**: ## Purpose  Kimi-K3.1-Pro can use the v1 [DFlash2 Preview](https://huggingface.co/RadixArk/Kimi-K3.1-Dflash2-Preview) draft with either target decode path. The checkpoint needs causal multi-head latent attention (MLA) and the target's attention residual (AttnRes) mixture. Specialized decode previous…

### #75158 — [[Perf][Scheduler] Fast-skip redundant head-of-line prefix/connector lookups](https://github.com/vllm-project/vllm/pull/75158)
- **作者**: Biodog06  **时间**: 2026-12-17 14:06 CST
- **标签**: scheduler
- **摘要**: ### Motivation  When the waiting-queue head in `Scheduler.schedule()` (`self.waiting` or `self.async_kv_waiting`) cannot be admitted because GPU KV blocks are exhausted (`allocate_slots()` returns `None`) or because a cross-step async KV load limit is saturated (`not self._admits_inflight_kv_load()`…

### #75157 — [[Bugfix][Core] Free unwritten tail blocks on failed async KV load recovery](https://github.com/vllm-project/vllm/pull/75157)
- **作者**: Ggboy001  **时间**: 2026-12-17 13:49 CST
- **标签**: bug, scheduler, kv-cache-manager
- **摘要**: Fixes #75151.  ### Motivation  When `recompute_kv_load_failures=True` and `needs_kv_cache_zeroing=True`, reporting a shared block `B` in `KVConnectorOutput.invalid_block_ids` evicts `B` from the prefix cache and preempts sync-loading requests, while async-loading requests (`WAITING_FOR_REMOTE_KVS`) …

### #75156 — [[Bugfix][Core] Reset R-SWA resumable sessions with evicted gap blocks](https://github.com/vllm-project/vllm/pull/75156)
- **作者**: Ggboy001  **时间**: 2026-12-17 13:48 CST
- **标签**: bug, scheduler, kv-cache-manager
- **摘要**: Fixes #75150.  ### Motivation  For Reference Sliding Window Attention (R-SWA) models, `RSWAManager.remove_skipped_blocks()` frees gap blocks between Turn 1's prompt tail and the active decode window (`[cdiv(P1, B), (processed - rswa_window) // B)`) and replaces them with `null_block` (ID `0`, all-ze…

### #75155 — [[Bugfix][Core] Reset Mamba state blocks on async resumable turn stop](https://github.com/vllm-project/vllm/pull/75155)
- **作者**: Ggboy001  **时间**: 2026-12-17 13:48 CST
- **标签**: bug, scheduler
- **摘要**: Fixes #75149.  ### Motivation  When a resumable streaming-input session (`resumable=True`) stops Turn 1 (e.g., on EOS or `stop_token_ids` before `max_tokens`) under the default `AsyncScheduler` (`async_scheduling=True`), an async speculative decode step is already in flight (`request.num_in_flight_t…
