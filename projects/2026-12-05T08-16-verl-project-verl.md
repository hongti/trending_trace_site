# verl-project/verl — 动态追踪

> 生成时间: 2026-12-05 16:16 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl** 近期动态的中文摘要：

### 🔄 Pull Request (PR) 动态
近期 PR 主要集中在**性能优化、重要 Bug 修复以及依赖升级**：

**🚀 新特性与升级**
*   **依赖与数据流升级 (#9036)**：将 `tensordict` 升级至 0.14.3，清理了旧版本兼容代码，并支持批量恢复已完成的轨迹（trajectories）。
*   **异步数据加载优化 (#9039)**：为 V1 异步数据加载器引入可选的“交错初始预热分发”模式，可通过环境变量控制，提升启动效率。

**🛠️ 重要 Bug 修复**
*   **防止异常数据进入训练 (#9042)**：修复了禁用 partial rollout 时，**权重同步被中止的不完整响应**可能被静默送入奖励计算和训练的严重 Bug。
*   **修复 Qwen3.5 打包样本独立性 (#9038)**：解决 Qwen3.5 / Qwen3.5-MoE 在去 padding 打包批次中，修改样本 A 会导致样本 B 的 logits 发生变化的隔离问题。
*   **修复 Liger TP 容量溢出 (#9043)**：修复 Megatron 动态批处理在 THD padding 后超出 Liger 固定原生容量的问题。
*   **修复量化时 MoE 路由精度 (#9040)**：确保 Mixtral 风格 MoE 模型在量化 refit 时，`block_sparse_moe` 的路由保持为 BF16 精度。
*   **修复 Timer 异常未关闭 (#9044)**：在发生错误或异步任务取消时正确关闭 NVTX 和 MSTX 范围，避免异常导致计时器未关闭。

**⚡ 性能优化**
*   **降低 CPU 收集开销 (#9045)**：重构 `concat_nested_tensors`，直接拼接 CPU 上的打包 jagged buffers，避免了将每个样本解绑为 Python Tensor 视图的高昂开销。
*   **优化 vLLM 单次请求输出 (#9041)**：对于单次补全请求，仅向 vLLM 请求最终输出结果，避免在每一步解码时生成累积输出造成的性能浪费。
*   **优化 FSDP 检查点合并 (#9037)**：重构离线 FSDP 检查点合并逻辑，改为逐参数合并，避免了将所有 rank 分片急切加载到匿名内存中导致的内存浪费。

---

### ⚠️ Issue 动态
*近期未提供相关的 Issue 讨论动态。*

### 🚢 Release 动态
*近期未发布新的 Release 版本。*

---

## 🔀 Pull Requests

### #9045 — [[training_utils, perf] refactor: concatenate packed CPU jagged buffers directly](https://github.com/verl-project/verl/pull/9045)
- **作者**: Frank1E666  **时间**: 2026-12-05 14:52 CST
- **摘要**: ### What does this PR do?  Reduce the CPU cost of collecting packed jagged TensorDict fields from worker shards. `concat_nested_tensors` currently unbinds every sample into a Python Tensor view, then reconstructs an already-packed representation. For canonical CPU jagged inputs this change concatena…

### #9044 — [[perf] fix: close marked timer ranges on errors and cancellation](https://github.com/verl-project/verl/pull/9044)
- **作者**: Frank1E666  **时间**: 2026-12-05 12:43 CST
- **摘要**: ### What does this PR do?  Close NVTX and MSTX ranges when a `marked_timer` block raises or an asynchronous task is cancelled. Previously, an exception propagated out of `yield from _timer(...)` before `mark_end_range()` ran. These contexts wrap the trainer's outer `step` and stages such as `gen`, `…

### #9043 — [[megatron, training_utils] fix: budget padded tokens for Liger TP capacity](https://github.com/verl-project/verl/pull/9043)
- **作者**: yueyiming2009  **时间**: 2026-12-05 11:04 CST
- **摘要**: ### What does this PR do?  Fix Megatron dynamic batching that fits the raw-token budget but exceeds Liger's fixed native capacity after THD padding. With TP=4, 32 sequences of 1,023 tokens plus one of 32 tokens contain 32,768 raw tokens but pack to 32,800 rows. Padding-aware batching splits this exa…

### #9042 — [[rollout, vllm, trainer] fix: prevent weight-sync-aborted responses from entering training](https://github.com/verl-project/verl/pull/9042)
- **作者**: Shtskysmile  **时间**: 2026-12-05 10:53 CST
- **摘要**: ### What does this PR do?  Fix a bug where disabling partial rollout could silently feed **weight-sync-aborted, incomplete responses into reward computation and training**.  `async_training.partial_rollout=false` previously stopped retries in `FullyAsyncLLMServerClient`, but weight synchronization s…

### #9041 — [[vllm, rollout, perf] refactor: request only the final vLLM output for single-completion requests](https://github.com/verl-project/verl/pull/9041)
- **作者**: hxw12219  **时间**: 2026-12-05 06:53 CST
- **摘要**: ### What does this PR do?    `vLLMHttpServer.generate()` leaves `output_kind` at vLLM's default, `CUMULATIVE`, so vLLM creates a new output for every running request after every decode step, but verl uses only the final one.   Creating and handling these intermediate outputs keeps the server's singl…

### #9040 — [[rollout, sglang] fix: keep block_sparse_moe routers in BF16 on quantized refit](https://github.com/verl-project/verl/pull/9040)
- **作者**: 00z5a  **时间**: 2026-12-05 02:08 CST
- **摘要**: ### What does this PR do?  `DEFAULT_IGNORE` (`verl/workers/qat/quant_config.py`) keeps the MoE router in BF16 only under the `mlp.gate` naming. Mixtral-style MoE blocks — Mixtral, MiniMax, Kimi-Linear — name the router `block_sparse_moe.gate`. When `rollout.quantization.linear` is set (e.g. `MXFP8` …

### #9039 — [[trainer] feat: opt-in staggered initial warm-up dispatch for V1 async dataloader](https://github.com/verl-project/verl/pull/9039)
- **作者**: jialei777  **时间**: 2026-12-05 00:37 CST
- **摘要**: ### Summary Adds an opt-in staggered initial warm-up dispatch mode to `StreamingDataloaderAsync` (`verl/trainer/ppo/v1/streaming_dataloader.py`), controlled by two environment variables (both default to `0` = disabled, leaving existing behavior untouched):  - `VERL_INITIAL_DISPATCH_FIRST_STAGGER_S`:…

### #9038 — [[fsdp, model] fix: keep packed Qwen3.5 samples independent in linear attention](https://github.com/verl-project/verl/pull/9038)
- **作者**: ZHAOoops  **时间**: 2026-12-04 21:38 CST
- **摘要**: ### What does this PR do?  When two sequences `[sample_A, sample_B]` are packed into one remove-padding batch on Qwen3.5 / Qwen3.5-MoE and only `sample_A` is modified, `sample_B`'s logits change when `cu_seqlens` is omitted (`max abs(Δlogits_B) = 0.038119` on CPU FP32, `0.038574` on A100 BF16). Thre…

### #9037 — [[ckpt, perf] refactor: merge FSDP checkpoint shards one parameter at a time](https://github.com/verl-project/verl/pull/9037)
- **作者**: ZHAOoops  **时间**: 2026-12-04 21:37 CST
- **摘要**: ### What does this PR do?  Offline FSDP checkpoint merging (`FSDPModelMerger`) currently loads `model_world_size_*_rank_0.pt` twice, reads every rank shard eagerly into anonymous memory, and converts all parameters across all ranks to `.bfloat16()` lists before merging any tensor. The eagerly loaded…

### #9036 — [[trainer, data, misc] feat: upgrade tensordict to 0.14.3 and batch restore finished trajectories](https://github.com/verl-project/verl/pull/9036)
- **作者**: wuxibin89  **时间**: 2026-12-04 21:07 CST
- **摘要**: ### What does this PR do?  1. Upgrade `tensordict` to `0.14.3` across `pyproject.toml`, `uv.lock`, `setup.py`, `requirements.txt`, and `requirements-npu.txt`, and clean up legacy `tensordict <= 0.10` workarounds (`tensordict_utils.contiguous()`, the `>= 0.10` version assertion in `list_of_dict_to_te…
