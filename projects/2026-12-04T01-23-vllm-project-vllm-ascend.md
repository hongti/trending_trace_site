# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-12-04 09:23 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm-ascend** 近期动态的中文摘要：

### 🚀 Release 动态
*   **v0.34.0rc1 发布 (2026-12-03)**
    *   **版本亮点**：这是 vLLM Ascend v0.34.0 的首个候选发布版本，与上游 vLLM v0.34.0 版本对齐。官方强调这是一个“以模型为中心”的发布版本。

### 📝 Issue 动态
*   **新模型支持请求 (#24559)**
    *   用户请求在 Ascend 950DT 上支持 Amazon 的 **Ergo MXFP4** 模型及其 DSpark draft 草稿模型。

### 🔧 PR 动态

**1. Bug 修复**
*   **#24560 前缀缓存对齐同步**：修复了将 EngineCore 解析的 `hash_block_size` 和 `cache_hit_alignment_tokens` 从 `KVCacheConfig` 同步到 Ascend worker 的问题，确保 KV 缓存初始化前的配置正确。
*   **#24557 XModelConfig 兼容性修复**：修复了因 `XModelConfig` 未声明 `index_kpool` 字段而导致在 `xlite.py` 中读取报错的兼容性问题。

**2. 新特性**
*   **#24558 Engram 配置与部署统一**：引入统一的 Engram 配置，清晰区分本地存储、serving-worker 资源池以及独立 owner 服务，完善了 offload 机制。

**3. 性能优化 - 针对 Ascend A3 平台**
*(注：以下为一组归档于 v0.30.0 冻结状态下的性能优化草稿 PR，已在特定版本验证过性能与精度)*
*   **#24550 ACLGraph 优化**：在静态 FULL replay 时跳过空参数同步，减少开销。
*   **#24551 Mamba 状态对齐优化**：将异步 Mamba 状态对齐推迟到前向传播提交之后执行。
*   **#24552 GLM-5.3-Flash 优化**：融合 decode 阶段的元数据准备操作。
*   **#24553 KDA 算子融合**：将卷积、递归和门控 RMSNorm 融合在一起。
*   **#24554 SFA 注意力优化**：添加 NoPE-512 稀疏注意力，并在 Ascend A3 上实现 C8 KV 存储打包。
*   **#24555 KeyPool 缓存优化**：在 Ascend A3 上融合压缩与缓存写入操作。
*   **#24556 SFA 索引重叠**：在 NoPE C8 decode 期间重叠执行 KeyPool 索引器，提升执行效率。

---

## 🐛 Issues

### #24559 — [[New Model]: Support Amazon Ergo MXFP4 on Ascend 950DT](https://github.com/vllm-project/vllm-ascend/issues/24559)
- **作者**: huangxinV587  **时间**: 2026-12-04 07:48 CST
- **摘要**: ### The model to consider.  [Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo) and its [DSpark draft](https://huggingface.co/Amazon-FMR/Ergo-dspark).  ### The closest model vllm already supports.  The existing Ascend DSpark and ACLGraph implementations provide the starting points for the draf…

## 🔀 Pull Requests

### #24560 — [[BugFix] Sync resolved prefix cache alignment to Ascend workers](https://github.com/vllm-project/vllm-ascend/pull/24560)
- **作者**: iKeybot-code  **时间**: 2026-12-04 09:05 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it  Sync EngineCore's resolved `hash_block_size` and `cache_hit_alignment_tokens` from `KVCacheConfig` into the Ascend worker's cache config before initializing KV cache and attention metadata. When prefix matching uses a finer granularity, stale worker values can…

### #24558 — [[Feature][Engram] Unify offload configuration and pool deployment](https://github.com/vllm-project/vllm-ascend/pull/24558)
- **作者**: jamesjxliu  **时间**: 2026-12-04 06:23 CST
- **标签**: documentation, module:tests, module:ops, module:core, ci-run
- **摘要**: ### What this PR does / why we need it?  Continue #23117 with a unified Engram configuration that distinguishes local storage, serving-worker pools, and independent owner services. This branch includes the MemFabric integration from #23117 because that PR has not merged; the configuration migration …

### #24557 — [[BugFix] Fix XModelConfig index_kpool compatibility](https://github.com/vllm-project/vllm-ascend/pull/24557)
- **作者**: haidiniao  **时间**: 2026-12-04 03:52 CST
- **标签**: module:tests, ci-run
- **摘要**: ### What this PR does / why we need it?  #23352 added three reads of `XModelConfig.index_kpool` in `vllm_ascend/xlite/xlite.py`, but `XModelConfig` did not declare that field itself. When checked against xlite stubs whose native `ModelConfig` predates the inherited field, mypy fails with `attr-defin…

### #24556 — [[Perf][SFA] Overlap the KeyPool indexer with NoPE C8 decode](https://github.com/vllm-project/vllm-ascend/pull/24556)
- **作者**: zmc1997  **时间**: 2026-12-04 02:28 CST
- **标签**: module:tests, module:core
- **摘要**: > **Draft / Reference PR**: `releases/v0.30.0` is feature-frozen for new optimizations. This draft archives the standalone implementation, test setup, and verified performance/accuracy results on `releases/v0.30.0` (`c85f2c0d2`) for community reference and future porting.  ### What this PR does / wh…

### #24555 — [[Perf][KeyPool] Fuse compression and cache writes on Ascend A3](https://github.com/vllm-project/vllm-ascend/pull/24555)
- **作者**: zmc1997  **时间**: 2026-12-04 02:28 CST
- **标签**: module:tests, module:ops, module:core
- **摘要**: > **Draft / Reference PR**: `releases/v0.30.0` is feature-frozen for new optimizations. This draft archives the standalone implementation, test setup, and verified performance/accuracy results on `releases/v0.30.0` (`c85f2c0d2`) for community reference and future porting.  ### What this PR does / wh…

### #24554 — [[Perf][SFA] Add NoPE-512 sparse attention and packed C8 KV stores on Ascend A3](https://github.com/vllm-project/vllm-ascend/pull/24554)
- **作者**: zmc1997  **时间**: 2026-12-04 02:28 CST
- **标签**: module:tests, module:core
- **摘要**: > **Draft / Reference PR**: `releases/v0.30.0` is feature-frozen for new optimizations. This draft archives the standalone implementation, test setup, and verified performance/accuracy results on `releases/v0.30.0` (`c85f2c0d2`) for community reference and future porting.  ### What this PR does / wh…

### #24553 — [[Perf][KDA] Fuse convolution, recurrence, and gated RMSNorm on Ascend A3](https://github.com/vllm-project/vllm-ascend/pull/24553)
- **作者**: zmc1997  **时间**: 2026-12-04 02:28 CST
- **标签**: module:tests, module:ops, module:core
- **摘要**: > **Draft / Reference PR**: `releases/v0.30.0` is feature-frozen for new optimizations. This draft archives the standalone implementation, test setup, and verified performance/accuracy results on `releases/v0.30.0` (`c85f2c0d2`) for community reference and future porting.  ### What this PR does / wh…

### #24552 — [[Perf][GLM-5.3-Flash] Fuse decode metadata preparation on Ascend A3](https://github.com/vllm-project/vllm-ascend/pull/24552)
- **作者**: zmc1997  **时间**: 2026-12-04 02:28 CST
- **标签**: module:tests, module:ops, module:core
- **摘要**: > **Draft / Reference PR**: `releases/v0.30.0` is feature-frozen for new optimizations. This draft archives the standalone implementation, test setup, and verified performance/accuracy results on `releases/v0.30.0` (`c85f2c0d2`) for community reference and future porting.  ### What this PR does / wh…

### #24551 — [[Perf][Worker] Defer asynchronous Mamba state alignment until after forward submission](https://github.com/vllm-project/vllm-ascend/pull/24551)
- **作者**: zmc1997  **时间**: 2026-12-04 02:28 CST
- **标签**: module:tests, module:core
- **摘要**: > **Draft / Reference PR**: `releases/v0.30.0` is feature-frozen for new optimizations. This draft archives the standalone implementation, test setup, and verified performance/accuracy results on `releases/v0.30.0` (`c85f2c0d2`) for community reference and future porting.  ### What this PR does / wh…

### #24550 — [[Perf][ACLGraph] Skip empty parameter synchronization on static FULL replay](https://github.com/vllm-project/vllm-ascend/pull/24550)
- **作者**: zmc1997  **时间**: 2026-12-04 02:28 CST
- **标签**: module:tests, module:core
- **摘要**: > **Draft / Reference PR**: `releases/v0.30.0` is feature-frozen for new optimizations. This draft archives the standalone implementation, test setup, and verified performance/accuracy results on `releases/v0.30.0` (`c85f2c0d2`) for community reference and future porting.  ### What this PR does / wh…

## 🚀 Releases

### [v0.34.0rc1](https://github.com/vllm-project/vllm-ascend/releases/tag/v0.34.0rc1)
- **作者**: weiguihua2  **时间**: 2026-12-03 22:07 CST
- **摘要**: ## v0.34.0rc1 - 2026.12.03  This is the first release candidate of vLLM Ascend v0.34.0, aligned with upstream vLLM v0.34.0. This model-focused release brings performance and serving improvements for **DeepSeek-V4.1-Flash** on A2, A3, and 950DT products, and adds support for **Kimi-K3.1-Pro** on A3 a…
