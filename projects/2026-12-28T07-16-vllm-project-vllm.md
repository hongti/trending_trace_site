# vllm-project/vllm — 动态追踪

> 生成时间: 2026-12-28 15:16 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm** 近期动态的中文摘要。根据您提供的数据，本次更新仅包含 Pull Requests，未涉及 Issue 和 Release。

### Pull Requests (拉取请求)

**1. 核心与编译优化**
*   **修复异步 KV 加载的前缀复用问题** (#78414)：修复了核心调度器中已完成的异步 KV 接收仍被卸载连接器拒绝的问题，确保其被正确标记为已物化，从而支持前缀复用。
*   **修复 Torch Compile 形状推断逻辑** (#78413)：修复了 `@support_torch_compile` 装饰器在未显式指定 `dynamic_arg_dims` 时的推断问题，确保仅在尺寸匹配时共享 token shape_id。

**2. 模型加载与多模态支持**
*   **支持 `model_share` 原位权重重载** (#78411)：**新特性**。此前 `model_share` 仅支持冷启动加载，现在支持从已有引擎中原位（in-place）重载权重，无需重新分配显存。
*   **修复多模态前缀预填充与 CUDA Graphs 冲突** (#78412)：针对 Gemma 3 等需要在图像范围内使用双向注意力的多模态模型，将其前缀预填充排除在 FULL CUDA graphs 之外，避免计算错误。
*   **修复 Mamba-2 prefill 精度丢失** (#78410)：修复了 Triton Mamba-2 chunk scan 在处理块内强衰减时，由于 FP32 `cumsum` 前缀差值计算导致的精度丢失问题。

**3. KV Offload 与 P2P 通信修复**
*   **修复 `_tier_poll_loop` 竞态条件** (#78409)：修复了在获取管理器锁期间未重新检查停止事件的竞态条件，确保停止事件能被及时响应。
*   **修复 P2P 中止排空时的传输状态** (#78408)：修复了 `ServerRole._drain_abort()` 在处理部分中止排空时，对飞行中传输 ID 的错误弹出逻辑。
*   **隔离 ZmqTransport 入站连接错误** (#78407)：防止单个入站连接的错误影响 `ZmqTransport.poll()` 中其他排队的入站对等连接。

**4. 基准测试与示例代码**
*   **RoPE 基准测试更新** (#78406)：为 `benchmark_rope.py` 脚本新增了 `torch.compile` 基线对比。
*   **修复 Streamlit 示例推理错乱** (#78405)：修复了切换不同聊天会话时，由于索引复用导致错误展示其他对话“思考过程”的 Bug。

### Issue (议题)
本次提供的数据中未包含近期 Issue 的相关动态。

### Release (版本发布)
本次提供的数据中未包含近期 Release 的相关动态。

---

## 🔀 Pull Requests

### #78414 — [[Bugfix][Core] Mark completed async KV loads as materialized for prefix reuse](https://github.com/vllm-project/vllm/pull/78414)
- **作者**: danishbhi29  **时间**: 2026-12-28 15:14 CST
- **标签**: bug, kv-connector, kv-cache-manager
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  A completed async KV receive can yield a valid prefix hit that the offloading connector still rejects in the same scheduler step. This addresses the [async reuse case discussed on #78235](https://github.com/vllm-project/vllm/issues/78235#issuecomment-81…

### #78413 — [[Bugfix][Compile] Share inferred token shape_id only at matching sizes](https://github.com/vllm-project/vllm/pull/78413)
- **作者**: he-yufeng  **时间**: 2026-12-28 15:12 CST
- **标签**: bug, torch.compile
- **摘要**: Fixes #78373  ### Motivation  A bare `@support_torch_compile` class has no explicit `dynamic_arg_dims`, so the decorator infers every tensor argument as dynamic dim 0 without a shape ID. Under `dynamic_shapes_config.type="unbacked"`, `input_ids` and `positions` therefore receive independent unbacked…

### #78412 — [[Bugfix][MM] Keep multimodal prefix prefills out of FULL CUDA graphs](https://github.com/vllm-project/vllm/pull/78412)
- **作者**: Banana889  **时间**: 2026-12-28 15:11 CST
- **标签**: bug, nvidia, mrv2
- **摘要**: ### Motivation  A multimodal prefix LM such as Gemma 3 needs bidirectional attention within image spans. In Model Runner V2, `DefaultModelState` collects these spans per request but inherits `AttentionCGSupport.ALWAYS`. With `cudagraph_mode=FULL` and an eligible backend, a prefill can therefore repl…

### #78411 — [[Model Loader][Preload] Support in-place weight reload for model_share](https://github.com/vllm-project/vllm/pull/78411)
- **作者**: fuhefei  **时间**: 2026-12-28 15:11 CST
- **标签**: documentation, ci/build
- **摘要**: ### Motivation  Part of #75542.  Today, `load_format="model_share"` only supports **cold-start loading**: a new engine pulls post-processed weights from a live peer into newly allocated device memory before capturing CUDA graphs.  However, when an already-initialized engine wakes up from level-2 sle…

### #78410 — [[Bugfix][Kernel] Fix Mamba-2 prefill precision loss after strong decay in a chunk](https://github.com/vllm-project/vllm/pull/78410)
- **作者**: amazingljd  **时间**: 2026-12-28 15:05 CST
- **标签**: bug
- **摘要**: ### Motivation  The Triton Mamba-2 chunk scan takes the FP32 `cumsum` of `dt * A` over a chunk and forms every decay factor from differences of that prefix. `dt * A` has no lower bound, and real checkpoints have large `|A|` (up to 2.7e5 in Nemotron-Nano-9B-v2). After a few strong-decay tokens the pr…

### #78409 — [[Bugfix][KV Offload] Recheck stop event under manager lock in _tier_poll_loop()](https://github.com/vllm-project/vllm/pull/78409)
- **作者**: jiuyueQ  **时间**: 2026-12-28 15:05 CST
- **标签**: bug, nixl
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  In `vllm/v1/kv_offload/tiering/manager.py`, `TieringOffloadingManager._tier_poll_loop()` checks `self._tier_poll_stop.is_set()` only **before** calling `self._lock.acquire(timeout=_TIER_POLL_LOCK_TIMEOUT_S)`:  1. When `shutdown()` runs, `_stop_tier_poll…

### #78408 — [[Bugfix][KV Offload][P2P] Settle stopped transfers during partial abort drain](https://github.com/vllm-project/vllm/pull/78408)
- **作者**: jiuyueQ  **时间**: 2026-12-28 15:05 CST
- **标签**: bug, nixl
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  In `vllm/v1/kv_offload/tiering/p2p/session/server.py`, `ServerRole._drain_abort()` cancels an aborted round's inflight transfers in `mode="wait"`, then pops any transfer IDs that the transport confirmed terminal:  1. Suppose round 0 has two independent …

### #78407 — [[Bugfix][KV Offload][P2P] Isolate inbound connection errors in ZmqTransport.poll()](https://github.com/vllm-project/vllm/pull/78407)
- **作者**: jiuyueQ  **时间**: 2026-12-28 15:05 CST
- **标签**: bug, nixl
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  In `vllm/v1/kv_offload/tiering/p2p/control/zmq.py`, `ZmqTransport.poll()` iterates over `self._pending_inbound.items()`, calling `self._open_connection()` for each queued inbound peer and clearing `self._pending_inbound` only after the entire loop compl…

### #78406 — [[Benchmark] Add torch.compile baseline to benchmark_rope.py](https://github.com/vllm-project/vllm/pull/78406)
- **作者**: QiQiGitH  **时间**: 2026-12-28 15:03 CST
- **标签**: performance, torch.compile
- **摘要**: Part of #19817

### #78405 — [[Bugfix][Examples] Keep Streamlit reasoning with its chat](https://github.com/vllm-project/vllm/pull/78405)
- **作者**: chsu-amd  **时间**: 2026-12-28 15:02 CST
- **标签**: bug, documentation
- **摘要**: ### Motivation  Fixes #78404  Revisiting chat A can show chat B’s Thinking Process above A’s answer. Both first replies use index 1. The example switches message lists but looks up reasoning by index alone. The live streams were correct and A’s replayed field matched B’s digest.  [The original autom…
