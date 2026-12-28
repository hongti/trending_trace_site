# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-12-28 15:17 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm-ascend** 近期动态的中文摘要：

### 🐛 Issue 动态
1. **Qwen4 模型报错 (Bug #28952)**：在 8 卡 Ascend 910B4 环境下，Qwen4-35B-A3B 使用 w4a8c8 的 1P1D 部署方案并开启 `pinned_mem_register:True` 时，Prefill 阶段触发 507035 错误。
2. **MXFP4 导致 KV cache 失效 (Bug #28950)**：MXFP4 量化方案检测改变了 worker 的模型哈希值，导致 layerwise KV cache 在 Kimi K3.1 Pro 运行时无法命中已预热的前缀。
3. **流水线并行架构讨论 (RFC #28945)**：提议为长上下文推理场景引入针对 DeepSeek-V4.1-Flash（CED 架构）的分层流水线并行支持。

### 🔧 PR 动态

**🚀 新特性与重要修复**
- **修复 MXFP4 哈希变化 (#28953)**：解决因 MXFP4 方案检测改变模型哈希，进而导致 KV cache 未命中的问题（对应 Issue #28950）。
- **修复 HiSparse 跨节点超时 (#28944)**：修复了 HiSparse Decode 在跨节点 TP 组初始化 MemFabric 主机池时发生的超时问题。
- **支持 Engram 大模型加载 (#28941)**：放开了 Engram 配置校验限制，允许在 Ascend Engram 部署中使用 `bigtensorloader` 加载格式。

**⚡ 性能优化**
- **DeepSeek-V4.1 提效**：避免共享 indexer 输出被重复复制 (#28949)；在 PCP prefill 阶段跳过未使用的本地 C2 token 元数据 (#28947)；并在 eager embedding 交换中重用对齐的 token IDs 以减少冗余拷贝 (#28946)。
- **Engram 通信优化 (#28940)**：在 `dp=1, tp>1` 且使用 Host-UVA Engram 时，将 TP `all_gather` 操作进行批处理，大幅减少冗余的通信算子启动。

**🧪 测试与 CI**
- **Kimi-K3 测试补充 (#28954)**：增加测试覆盖，验证 Kimi-K3 在 Ascend 950 上通过未打包 NPU IPC 直接重载 MXFP8 权重的正确性。
- **Nightly CI 增强 (#28948)**：在 Nightly 流水线中启用命名的 A2 多节点 PD Recipe 运行，修复此前因未指定调用者而选错运行环境的问题。
- **降低 CPU 测试开销 (#28951)**：优化 CPU 单元测试，减少重复的解释器启动和源代码解析开销。

*(注：本期暂无 Release 动态)*

---

## 🐛 Issues

### #28952 — [[Bug]: Qwen4-35B-A3B A2 5.3 1P1D (w4a8c8) hits 507035 with official pinned_mem_register:True](https://github.com/vllm-project/vllm-ascend/issues/28952)
- **作者**: wangyuanfei-9527  **时间**: 2026-12-28 15:03 CST
- **标签**: bug
- **摘要**: ### Your current environment  <details> <summary>Environment (manual; the model container is currently stopped, so collect_env.py output is not included)</summary>  - Hardware: 8 x Ascend 910B4-1 (64 GB each), 256 CPU, 1 TiB RAM - OS: openEuler 22.03 LTS-SP4, kernel `5.10.0-293.0.0.196.oe2203sp4.aar…

### #28950 — [[Bug]: MXFP4 scheme detection changes the worker model hash and causes layerwise KV cache misses](https://github.com/vllm-project/vllm-ascend/issues/28950)
- **作者**: hechengkai  **时间**: 2026-12-28 14:55 CST
- **摘要**: ### Your current environment  Kimi K3.1 Pro, compressed-tensors MXFP4, Ascend 950, TP1/PP7/PCP4/DCP4, layerwise Memcache. Observed with vLLM-Ascend `5bbed92c` (#28330) and vLLM `cd32c411`.  ### 🐛 Describe the bug  Warm a prefix, then send a second request with the same prefix. The second request rep…

### #28945 — [[RFC]: Layered Pipeline Parallelism for DeepSeek-V4.1-Flash on Ascend](https://github.com/vllm-project/vllm-ascend/issues/28945)
- **作者**: Zhou248  **时间**: 2026-12-28 14:38 CST
- **标签**: RFC
- **摘要**: ### Motivation.  We would like to discuss **Layered Pipeline Parallelism (Layered PP)** for long-context serving on Ascend. Our first workload is DeepSeek-V4.1-Flash with its CED architecture.  An equal layer count can give the two pipeline stages very different amounts of work. In our 40-layer conf…

## 🔀 Pull Requests

### #28954 — [[Test][RLHF] Cover Kimi-K3 MXFP8 direct reload over unpacked NPU IPC](https://github.com/vllm-project/vllm-ascend/pull/28954)
- **作者**: EliasKaslan  **时间**: 2026-12-28 15:09 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  **Purpose.** Cover MXFP8 weight updates for Kimi-K3 on Ascend 950 as part of #28096. A successful transfer can still leave decode using old weights or scales. This test checks two different payloads against independent cold loads.  **Implementation.** Reuse t…

### #28953 — [[BugFix][Quantization] Keep MXFP4 scheme detection from changing the model hash](https://github.com/vllm-project/vllm-ascend/pull/28953)
- **作者**: hechengkai  **时间**: 2026-12-28 15:04 CST
- **标签**: module:tests, module:quantization
- **摘要**: ### What this PR does / why we need it?  Fixes #28950.  Kimi K3.1 Pro missed warmed Memcache prefixes because the scheduler and workers computed different `@layout` digests. [Upstream vLLM](https://github.com/vllm-project/vllm/blob/15ed2a49b51113cbb94e5f10b1c2ad35ef31a034/vllm/model_executor/model_l…

### #28951 — [[Test] Reduce CPU UT overhead in import checks and expert graph failure handling](https://github.com/vllm-project/vllm-ascend/pull/28951)
- **作者**: zonggao7-art  **时间**: 2026-12-28 14:59 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  **Purpose.** Reduce repeated interpreter startup and source parsing in four CPU unit test files. These tests cover Ascend-specific import and callback behavior.  **Implementation.** Check candidate Triton paths before parsing suspicious files. Exercise the re…

### #28949 — [[Performance][DeepSeek-V4.1] Avoid copying shared indexer output twice](https://github.com/vllm-project/vllm-ascend/pull/28949)
- **作者**: YujianGuo  **时间**: 2026-12-28 14:51 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  - Purpose. DeepSeek V4.1 QLI postprocessing writes chronological Top-K indices into the shared buffer used by later attention layers. The caller currently copies the same view back into itself. - Implementation. Reuse the exact view passed to select_projected…

### #28948 — [[CI] Enable named A2 multi-node PD Recipe runs in Nightly](https://github.com/vllm-project/vllm-ascend/pull/28948)
- **作者**: chaosv598  **时间**: 2026-12-28 14:50 CST
- **标签**: ci/build
- **摘要**: ### What this PR does / why we need it?  **Purpose**  The [#28639 A2 run](https://github.com/vllm-project/vllm-ascend/actions/runs/51913373922/job/160563735292) selected SIT because the caller omitted `run_on_recipe`.  **Implementation**  Forward the matrix flag, select the A2B3 controller for Recip…

### #28947 — [[Performance][PCP] Skip unused local C2 token metadata in DeepSeek V4.1 prefill](https://github.com/vllm-project/vllm-ascend/pull/28947)
- **作者**: delabench  **时间**: 2026-12-28 14:46 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  **Purpose**  Related to #27567. DeepSeek V4.1 PCP prefill builds C2 compressor state for both local chunks and the global batch. Local pooling only reads the ring. The cache writer uses the global source positions and RoPE tables. Computing both sets of token…

### #28946 — [[Performance][PCP] Reuse aligned token IDs in eager embedding exchange](https://github.com/vllm-project/vllm-ascend/pull/28946)
- **作者**: ShawnZL  **时间**: 2026-12-28 14:43 CST
- **标签**: module:tests, module:ops, first-time-contributor
- **摘要**: ### What this PR does / why we need it?  **Purpose**  PCP model forward gives each rank token IDs padded to the same exchange span. Applying zero-width padding before AllGather still copies these IDs. Avoid this allocation and copy for eager embedding exchange.  **Implementation**  Reuse contiguous …

### #28944 — [[BugFix][HiSparse] Avoid cross-node TP timeouts during MemFabric host pool initialization](https://github.com/vllm-project/vllm-ascend/pull/28944)
- **作者**: LifeOfCoffee  **时间**: 2026-12-28 14:36 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  **Purpose** — When a HiSparse Decode TP group spans hosts, the shared MemFabric allocator starts a loopback store on TP rank 0. Ranks on other hosts connect to their own loopback addresses and time out. A per-rank fallback avoids the timeout but duplicates th…

### #28941 — [[Feature] Allow bigtensorloader load format with Ascend Engram configurations](https://github.com/vllm-project/vllm-ascend/pull/28941)
- **作者**: yzchang-plus  **时间**: 2026-12-28 14:21 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  The Engram configuration validation rejected `--load-format bigtensorloader`, so deployments using Ascend Engram could not select the BigTensorLoader snapshot load path. This PR adds `bigtensorloader` to the accepted load formats in `_validate_engram_config` …

### #28940 — [[Performance][Engram] Batch TP all_gather across Host-UVA Engram layers when dp=1, tp>1](https://github.com/vllm-project/vllm-ascend/pull/28940)
- **作者**: Eurasia32  **时间**: 2026-12-28 14:18 CST
- **标签**: module:tests, first-time-contributor
- **摘要**: ### What this PR does / why we need it?  1. **Purpose**: Reduce redundant TP `all_gather` collective launches in `DeepseekV41Model.prepare_engram` when running Host-UVA Engram (`--engram-config '{"cpu_offload":true}'`, `reader is None`) with `dp_size == 1, tp_size > 1` (e.g., 8-card TP8 serving of D…
