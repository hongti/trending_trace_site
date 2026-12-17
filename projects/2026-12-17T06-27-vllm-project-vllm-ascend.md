# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-12-17 14:27 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm-ascend** 近期动态的中文摘要：

### 📋 Issue 摘要
1. **MoE LoRA 与专家并行（EP）兼容性问题** (#26677)：
   指出 Fused MoE LoRA 结合 EP 时，未能正确拒绝非线性专家放置，存在与上游 vLLM 代码不一致的 Bug。
2. **KV 缓存静默损坏问题** (#26675)：
   在 AscendStore Memcache 池同步批量加载路径下，当处于驱逐压力时，会出现读取到过期且状态全零的外来 KV 缓存，导致静默数据损坏。

### 🔧 PR 摘要
**【Bug 修复】**
1. **MoE LoRA EP 专家放置限制** (#26679)：适配上游 vLLM 修复，在 EP 下拒绝非线性专家放置（修复 #26677）。
2. **KV 池同步加载防错** (#26676)：在同步批量加载 KV 时引入“读租约”机制固定 Memcache 池的 blobs，防止读取到过期数据（修复 #26675）。
3. **细粒度 TP 组 Rank 布局修复** (#26674)：从全局 Rank 布局重新构建细粒度张量并行（TP）组，修复配置错误。
4. **Runtime Guard 路径安全修复** (#26671)：修复客户端传入的 `req_id` 直接拼接为文件路径导致的目录越界安全隐患。
5. **Qwen4 TextGR 格式与算子修复**：
   - #26670：在 `torch.compile` 下保持 `FRACTAL_NZ` 分发动态化，避免内存过度占用。
   - #26668：为非 16 行倍数的 TextGR down 权重进行 Padding，修复 `FRACTAL_NZ` 格式转换报错。

**【新特性与性能优化】**
1. **CANN 基础镜像升级** (#26672, #26673)：将 `releases/v0.30.0` 分支的 CANN 基础镜像从 9.2.1 升级至 9.2.5。
2. **Qwen4Exp 性能优化** (#26678)：使用 Triton 向量化 PLE n-gram 上下文 gather 操作，提升执行效率。
3. **EPLB（专家负载均衡）特性** (#26667)：在 Model Runner V2 上实现跨层分配专家副本。通过 STAIR 负载采样动态选择 per-rank 预算，避免冷 MoE 层白白预留内存。

### 🚀 Release 摘要
近期暂无发布版本动态。

---

## 🐛 Issues

### #26677 — [[Bug]: Fused MoE LoRA with EP does not reject non-linear expert placement](https://github.com/vllm-project/vllm-ascend/issues/26677)
- **作者**: wei-yubo  **时间**: 2026-12-17 14:23 CST
- **摘要**: ### Your current environment  Code-level parity issue on `vllm-ascend` `main` (vLLM `v0.35.0` and verified `main`), corresponding to upstream vLLM PR https://github.com/vllm-project/vllm/pull/62797 (fixing vllm-project/vllm#62801).  ### 🐛 Describe the bug  Upstream vLLM PR #62797 updated `FusedMoEWi…

### #26675 — [[Bug]: Silent KV-cache corruption on the AscendStore Memcache pool synchronous bulk-load path: foreign stale KV read with all-zero per-key status under eviction pressure](https://github.com/vllm-project/vllm-ascend/issues/26675)
- **作者**: Mr-qiji  **时间**: 2026-12-17 14:17 CST
- **摘要**: <details> <summary>The output of `python collect_env.py`</summary>  ```text Collecting environment information... PyTorch version: 2.10.0+cpu Is debug build: False  OS: openEuler 24.03 (LTS-SP4) (aarch64) GCC version: (GCC) 12.3.1 (openEuler 12.3.1-110.oe2403sp4) Clang version: 17.0.6 ( 17.0.6-67.oe…

## 🔀 Pull Requests

### #26679 — [[BugFix][LoRA] Reject non-linear expert placement with EP](https://github.com/vllm-project/vllm-ascend/pull/26679)
- **作者**: wei-yubo  **时间**: 2026-12-17 14:25 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Adapt upstream vLLM PR https://github.com/vllm-project/vllm/pull/62797 to vLLM Ascend so that MoE LoRA with expert parallelism (EP) rejects non-linear expert placement strategies (such as `round_robin`) before adapter weights are allocated.  - **Why Ascend ne…

### #26678 — [[Performance][Qwen4Exp] Vectorize PLE n-gram context gather with Triton](https://github.com/vllm-project/vllm-ascend/pull/26678)
- **作者**: Yunt1  **时间**: 2026-12-17 14:23 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  In `Qwen4ExpModelState._prepare_ngram_context`, gathering the `(num_reqs_padded, ngram_context_len)` PLE n-gram context from `all_token_ids.gpu` (`(max_num_reqs, max_model_len)`) lowers to 7 ops including an `Index` operator on `AI_CPU` (~182-196 us per decod…

### #26676 — [[BugFix][KV Pool] Pin Memcache pool blobs with a read lease during synchronous bulk KV load](https://github.com/vllm-project/vllm-ascend/pull/26676)
- **作者**: Mr-qiji  **时间**: 2026-12-17 14:17 CST
- **标签**: documentation, module:tests
- **摘要**: Fixes #26675  ### What this PR does / why we need it?  **Problem.** On the AscendStore KV pool synchronous bulk-load path (`load_async=false`), `KVPoolWorker.start_load_kv` fetches a request's full key set with a single `m_store.get(...)` (memcache `batch_get_into_layers`, G2L DMA, host-blocking). W…

### #26674 — [[BugFix] Build the fine-grained TP groups from the global rank layout](https://github.com/vllm-project/vllm-ascend/pull/26674)
- **作者**: alex7092  **时间**: 2026-12-17 14:15 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Fix the rank layout of the fine-grained TP groups used by `finegrained_tp_config` (`oproj_tensor_parallel_size`, `lmhead_tensor_parallel_size`, `embedding_tensor_parallel_size`, `mlp_tensor_parallel_size`, `shared_expert_tensor_parallel_size`).  `init_ascend_…

### #26673 — [[Feature] Bump CANN base image in Dockerfiles to 9.2.5](https://github.com/vllm-project/vllm-ascend/pull/26673)
- **作者**: Notics-L  **时间**: 2026-12-17 14:10 CST
- **摘要**: ## What this PR does / why we need it?  将 `releases/v0.30.0` 的 CANN 基础镜像从 `9.2.1` 升级到 `9.2.5`：  ``` 9.2.1-<soc>-<os>-py3.12 -> 9.2.5-<soc>-<os>-py3.12 ```  本 PR **仅修改 Dockerfile**，不涉及 `.github/` 下的 CI 配置，用于与全量修改 版本分批提交、错开门禁。基于 `releases/v0.30.0` 最新节点 `83c114674`。  ## 修改文件（8）  - `Dockerfile`（910B，Ubu…

### #26672 — [[Feature] Bump CANN base image to 9.2.5](https://github.com/vllm-project/vllm-ascend/pull/26672)
- **作者**: Notics-L  **时间**: 2026-12-17 14:04 CST
- **标签**: ci/build
- **摘要**: ## What this PR does / why we need it?  将 `releases/v0.30.0` 的 CANN 基础镜像从 `9.2.1` 升级到 `9.2.5`：  ``` 9.2.1-<soc>-<os>-py3.12 -> 9.2.5-<soc>-<os>-py3.12 ```  本 PR 基于 `releases/v0.30.0` 最新节点 `83c114674`。与 main/0.34 不同， 0.30.0 使用 quay 正式版本 tag（而非内部 swr 时间戳 tag），因此可直接按 `9.2.1 -> 9.2.5` 替换。  同步 CI 侧引用同一批镜…

### #26671 — [[Bugfix] keep Runtime Guard req_id paths inside dump_root and report_dir](https://github.com/vllm-project/vllm-ascend/pull/26671)
- **作者**: Xinqiangxu  **时间**: 2026-12-17 13:54 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Runtime Guard joins client-controlled `req_id` directly into filesystem directory and file paths. In vLLM, `req_id` can carry client strings verbatim (the OpenAI `X-Request-Id` header becomes `chatcmpl-<id>`, and the Responses endpoint takes `request_id` stra…

### #26670 — [[Bugfix] Keep Qwen4 TextGR FRACTAL_NZ dispatch dynamic under torch.compile](https://github.com/vllm-project/vllm-ascend/pull/26670)
- **作者**: pbhfcycssjlmm  **时间**: 2026-12-17 13:27 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it  On Qwen4-Exp (`AscendTextGatedResidual`), `prepare_model_textgr_weights()` pre-converts all 81 backbone + 3 MTP TextGR layers to `ACL_FORMAT_FRACTAL_NZ` (~726 MiB of HBM), and `_hc_decomposed_scope_active()` explicitly returns `True` when `torch.compiler.is_co…

### #26668 — [[BugFix][Qwen4Exp] Pad combined TextGR down weight to 16-row multiple for FRACTAL_NZ](https://github.com/vllm-project/vllm-ascend/pull/26668)
- **作者**: pbhfcycssjlmm  **时间**: 2026-12-17 12:41 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it  `AscendTextGatedResidual.prepare_textgr_nz_weights()` currently rejects `down` weights whenever `down.shape[0] % 16 != 0`. While Qwen4 `MergedColumnParallelLinear(..., padding_size=pad_size)` pads combined weights to 16 rows in the default AMD/Ascend path, any…

### #26667 — [[Feature][EPLB] Allocate expert replicas across layers on Model Runner V2](https://github.com/vllm-project/vllm-ascend/pull/26667)
- **作者**: sokosad  **时间**: 2026-12-17 12:38 CST
- **标签**: documentation, module:tests, module:core, module:quantization
- **摘要**: ### What this PR does / why we need it?  A uniform replica count reserves memory even on cold MoE layers. This opt-in path uses STAIR load samples to choose a per-rank budget across layers. Hot layers can receive more replicas and cold layers can receive none. Users set `additional_config.eplb_confi…
