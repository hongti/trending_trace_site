# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-12-26 14:32 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm-ascend** 近期动态的中文摘要：

### 📋 Issue 动态
近期 Issue 主要聚焦于**提升 `AscendStore` 相关模块的单元测试覆盖率**，开发者指出了多处目前缺乏直接测试的纯 Python 逻辑：
* **#28619**: 呼吁为 MemCache 配置和 session-placement 辅助函数补充单元测试。
* **#28617**: 呼吁为 `RequestTransferState` 元数据（如 `from_legacy_fields()` 等分支）补充单元测试。

### 🔨 Pull Request 动态
PR 活动涵盖了新特性支持、性能优化、Bug修复以及测试补全：

* **✨ 新特性**
  * **#28612 [MoE]**: 支持 CANN WeightNzV2 用于路由 W4A8 GMM1。允许路由 W4A8 专家使用 CANN 的 17 参数 WeightNzV2 工作区 API，优化了首个分组矩阵乘法、SwiGLU 和量化过程。

* **🚀 性能优化**
  * **#28623 [HY4 Flash]**: 在 A5 上针对扩展窗口预填充阶段，重用查询投影缓冲区，减少了临时张量的内存分配和拼接开销。
  * **#28622 [Spec Decode]**: 针对 DFlash 解码消费者，压缩解码 KV 组并共享 MXFP8 验证计划，以提升解码性能。

* **🐛 Bug 修复**
  * **#28625**: 修复了当环境变量 `HCCL_RDMA_TIMEOUT` 为空或纯空白字符时，`get_transfer_timeout_value()` 崩溃抛出 `ValueError` 的问题。
  * **#28624**: 修复了 JSONC 解析器中的边缘 Bug，现在会明确拒绝未终止的块注释，并避免 token 被错误拼接。
  * **#28616 [AscendStore]**: 修复了空块情况下 `query_block_hits` 结果异常的问题，并添加了相关辅助测试。

* **🧪 测试与重构**
  * **#28620 / #28618 / #28614**: 直接响应了上述 Issue，为 AscendStore 的 MemCache 配置、`RequestTransferState` 元数据以及缓存配置拓扑推断等纯 Python 逻辑补充了 CPU 环境的单元测试。
  * **#28621 [Weight Transfer]**: 推进权重传输测试的第 5 阶段（5/N），跨 IPC 和 HCCL 共享 Target 更新轮次和冷加载检查逻辑。

### 🚀 Release 动态
* 近期无新版本发布。

---

## 🐛 Issues

### #28619 — [[Test][AscendStore] Add unit coverage for MemCache config and session-placement helpers](https://github.com/vllm-project/vllm-ascend/issues/28619)
- **作者**: xieyuantao7  **时间**: 2026-12-26 14:11 CST
- **摘要**: `vllm_ascend/distributed/kv_transfer/kv_pool/ascend_store/backend/memcache_backend.py` contains pure-Python configuration and session-placement helpers that are currently not directly covered by `tests/ut/distributed/ascend_store/`:  - `read_memcache_local_settings()`: missing env/file, comments/mal…

### #28617 — [[Test][AscendStore] Add unit coverage for RequestTransferState metadata](https://github.com/vllm-project/vllm-ascend/issues/28617)
- **作者**: xieyuantao7  **时间**: 2026-12-26 14:10 CST
- **摘要**: `vllm_ascend/distributed/kv_transfer/kv_pool/ascend_store/transfer_metadata.py` (`RequestTransferState`) currently has no direct unit tests.  Uncovered branches include: - `from_legacy_fields()` sequence normalization/copying and empty-list defaults. - `from_tracker()` empty vs non-empty GVA arrays …

## 🔀 Pull Requests

### #28625 — [[Bugfix] Handle empty/whitespace env vars in get_transfer_timeout_value](https://github.com/vllm-project/vllm-ascend/pull/28625)
- **作者**: tahffo68hk-hash  **时间**: 2026-12-26 14:30 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it? In `vllm_ascend/distributed/kv_transfer/utils/utils.py`, `get_transfer_timeout_value()` previously crashed with an opaque `ValueError` when `HCCL_RDMA_TIMEOUT=""`, `HCCL_RDMA_RETRY_CNT=""`, or `ASCEND_TRANSFER_TIMEOUT="   "` (e.g., `export VAR=` in container/d…

### #28624 — [[Bugfix] Reject unterminated block comments and avoid token gluing in JSONC parser](https://github.com/vllm-project/vllm-ascend/pull/28624)
- **作者**: tahffo68hk-hash  **时间**: 2026-12-26 14:29 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it? Fixes two edge-case bugs in `_strip_jsonc()` / `loads_jsonc()` (`vllm_ascend/observability/runtime_config/config.py`): 1. **Unterminated block comments silently accepted**: `loads_jsonc('{"a": 1} /* unclosed')` and `loads_jsonc('{"a": 1, /* unclosed')` previou…

### #28623 — [[Performance][HY4 Flash] Reuse the query projection buffer for expanded-window prefill on A5](https://github.com/vllm-project/vllm-ascend/pull/28623)
- **作者**: ShySummer  **时间**: 2026-12-26 14:26 CST
- **标签**: module:tests, module:ops, module:core
- **摘要**: ### What this PR does / why we need it?  **Purpose.** HY4 Flash's expanded sliding-window prefill packs the 192 non-rotary Q columns into a temporary tensor and later concatenates them with 64 rotated columns. At 4,096 tokens and 64 heads, those two BF16 outputs occupy 96 MiB and 128 MiB respectivel…

### #28622 — [[Performance][Spec Decode] Compact DFlash decode KV groups and share MXFP8 verification plans](https://github.com/vllm-project/vllm-ascend/pull/28622)
- **作者**: kitaikuyo421esfj-hub  **时间**: 2026-12-26 14:22 CST
- **标签**: documentation, module:tests, module:core
- **摘要**: ### What this PR does / why we need it?  This draft targets **decode-only DFlash consumers**. It is independent of the prefill work in #28540. It does not include changes to the target decoder, prefill projection, Mooncake transport or graph-update locking.  * Mixed MXFP8 target, BF16 draft and recu…

### #28621 — [[5/N][Test][Weight Transfer] Share Target update rounds and cold-load checks across IPC and HCCL](https://github.com/vllm-project/vllm-ascend/pull/28621)
- **作者**: Liccol  **时间**: 2026-12-26 14:19 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Phase 5 of #27539. This draft builds on the test entries in #27814 and the shared synthetic weight sources in #27263. The [Phase 5 comparison](https://github.com/Liccol/vllm-ascend/pull/3/files) isolates the round-handling changes while the prerequisites are …

### #28620 — [[Test][AscendStore] Add unit coverage for MemCache config and session-placement helpers](https://github.com/vllm-project/vllm-ascend/pull/28620)
- **作者**: xieyuantao7  **时间**: 2026-12-26 14:11 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it? Fixes #28619.  Adds CPU-only unit coverage for pure-Python MemCache configuration and session-placement helpers in `vllm_ascend/distributed/kv_transfer/kv_pool/ascend_store/backend/memcache_backend.py`:  - `read_memcache_local_settings()` and `memcache_meta_pr…

### #28618 — [[Test][AscendStore] Add unit coverage for RequestTransferState metadata](https://github.com/vllm-project/vllm-ascend/pull/28618)
- **作者**: xieyuantao7  **时间**: 2026-12-26 14:10 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it? Fixes #28617.  Adds CPU-only unit coverage for `RequestTransferState` in `vllm_ascend/distributed/kv_transfer/kv_pool/ascend_store/transfer_metadata.py`:  - `from_legacy_fields()` sequence normalization/copying and empty-list defaults. - `from_tracker()` empty…

### #28616 — [[BugFix][AscendStore] Fix empty-block query_block_hits results and add helper tests](https://github.com/vllm-project/vllm-ascend/pull/28616)
- **作者**: xieyuantao7  **时间**: 2026-12-26 14:09 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it? Fixes #28615.  Adds CPU-only unit coverage for the batch result helpers in `vllm_ascend/distributed/kv_transfer/kv_pool/ascend_store/backend/base.py`:  - `query_block_hits()`: empty input, multi-shard blocks, partial hits, `max_transfer_blocks` batching, and m…

### #28614 — [[Test][AscendStore] Add unit coverage for cache config topology and family inference](https://github.com/vllm-project/vllm-ascend/pull/28614)
- **作者**: xieyuantao7  **时间**: 2026-12-26 14:06 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it? Fixes #28613.  Adds CPU-only unit coverage for pure-Python logic in `vllm_ascend/distributed/kv_transfer/kv_pool/ascend_store/cache_config.py`, which is currently not directly covered by `tests/ut/distributed/ascend_store/`:  - `infer_tp_mismatch_info` peer-ke…

### #28612 — [[Feature][MoE] Support CANN WeightNzV2 for routed W4A8 GMM1](https://github.com/vllm-project/vllm-ascend/pull/28612)
- **作者**: zsponly  **时间**: 2026-12-26 14:01 CST
- **标签**: module:tests, module:core, module:quantization
- **摘要**: ### What this PR does / why we need it?  **Purpose.** Allow the routed W4A8 experts to use CANN's 17-argument WeightNzV2 workspace API for the first grouped matmul, SwiGLU and quantization. The existing 18-argument API has an additional `swigluLimit` argument. Looking up the same symbol through a di…
