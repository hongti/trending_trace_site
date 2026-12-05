# vllm-project/vllm — 动态追踪

> 生成时间: 2026-12-05 16:17 CST

## AI 总结

以下是 **vllm-project/vllm** 仓库近期动态的中文摘要：

### 🐛 Issue
* **NIXL 解码实例报错 `KeyError` (#72053)**：在使用 NIXL 和 UCX 后端的 PD 分离部署场景下，当某次 `/checkpoint/prepare` 操作后紧接着处理 remote-prefill 请求时，解码实例会因 `KeyError` 崩溃。

### 🔧 Pull Request
**性能优化与新特性**
* **NVFP4 聚合服务加速 (#72056)**：针对 Nemotron Shortcut 模型，在其模型文件夹内优化了 NVFP4 聚合服务的推理速度。
* **Blackwell 架构内核支持 (#72055)**：在 Blackwell (SM10x) 架构上，使 NVFP4 (W4A4) 和 MXFP8 线性层能够运行在 FlashInfer 的 batch-invariant GEMM 上。
* **Spec Decode (推测解码) 性能优化 (#72049)**：通过引入从右到左的提前退出和动态 grid 机制，优化了 `NgramGPUSpeculator` 中的 Triton 扫描内核，解决了原先的 $O(N^2)$ 复杂度瓶颈。

**Bug 修复**
* **Spec Decode DP 协调修复 (#72058)**：修复了当跳过数据并行 (DP) 协调时，未能正确丢弃 `skip_drafts` 投票的问题。
* **Rust 前端修复 (#72059, #72051)**：修复了不同请求的 sample logprobs 宽度处理问题，并解决了显式将 `repetition_penalty` 设置为 `0.0` 时被错误地当作未设置处理的问题。
* **GLM-5.3-Flash 启动失败回退 (#72054)**：修复了 GLM-5.3-Flash 在 Hopper 架构且禁用 EP 时，因 DSA indexer 聚类无法启动导致的错误，并增加了回退机制。
* **LoRA 专家选择修复 (#72050)**：修复了 MoE 分区不均（如 5 个专家分配在 2 张 GPU 上）时，LoRA 加载专家偏移量计算错误的问题。

**文档与 CI**
* **K8s 部署文档更新 (#72057)**：为 `/health` 存活探针添加了 `timeoutSeconds` 设置，避免因默认 1 秒超时导致误判。
* **CI 修复 (#72052)**：修复了 B200 Nightly 测试在 Pod 隔离环境下 Mooncake PD 和 Qwen3 EPLB 步骤变红的问题。

### 🚀 Release
* 本次提供的动态中未包含版本发布信息。

---

## 🐛 Issues

### #72053 — [[Bug]: NIXL decode instance dies with `KeyError` when a remote-prefill request arrives after an in-place `/checkpoint/prepare`](https://github.com/vllm-project/vllm/issues/72053)
- **作者**: BeichenHuang  **时间**: 2026-12-05 15:25 CST
- **标签**: kv-connector
- **摘要**: ### Your current environment  <details> <summary>The output of <code>python collect_env.py</code></summary>  ```text Collecting environment information... uv is set ==============================         System Info ============================== OS                           : Alibaba Cloud Linux re…

## 🔀 Pull Requests

### #72059 — [[Rust Frontend] Cut sample logprobs rows to each request's width in the engine-core client](https://github.com/vllm-project/vllm/pull/72059)
- **作者**: BugenZhao  **时间**: 2026-12-05 16:16 CST
- **标签**: rust
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  When requests that ask for different numbers of sample logprobs share a batch, the Rust frontend returns a narrow request as many candidates as the widest request asked for. For example, a `logprobs: 1` request batched with `logprobs: 8` requests gets u…

### #72058 — [[Bugfix][Spec Decode] Drop the skip_drafts vote when DP coordination is skipped](https://github.com/vllm-project/vllm/pull/72058)
- **作者**: alex7092  **时间**: 2026-12-05 16:03 CST
- **标签**: bug, mrv2
- **摘要**: ### Motivation  `DPSyncState` promises that every field is identical on every DP rank, so callers can branch on it without disagreeing about whether to run a collective:  ```python class DPSyncState:     """What a `dispatch_cg_and_sync_dp` call agreed across DP ranks.      Every field is identical o…

### #72057 — [[Doc] Set a liveness probe timeout in the Kubernetes guide](https://github.com/vllm-project/vllm/pull/72057)
- **作者**: chalshik  **时间**: 2026-12-05 15:57 CST
- **标签**: documentation
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  Both `/health` liveness probe examples in `docs/deployment/k8s.md` leave `timeoutSeconds` unset, so Kubernetes uses its default of 1 s. The Python API server answers `/health` on the same asyncio event loop that runs the output handler (`AsyncLLM._run_o…

### #72056 — [[Perf][Nemotron Shortcut] NVFP4 aggregated serving](https://github.com/vllm-project/vllm/pull/72056)
- **作者**: danielafrimi  **时间**: 2026-12-05 15:55 CST
- **标签**: nvidia
- **摘要**: ## Purpose  This PR speeds up NVFP4 aggregated serving of the Nemotron Shortcut model, inside the model folder only (`vllm/models/nemotron_shortcut/`, `tests/models/nemotron_shortcut/`; no core file changes).  It builds on #71276 (merged) and on the SDSA NVFP4 decode PR #71618, whose commit this bra…

### #72055 — [[Kernel][Batch Invariance] Run NVFP4 and MXFP8 linears on FlashInfer's batch-invariant GEMM on Blackwell](https://github.com/vllm-project/vllm/pull/72055)
- **作者**: aoshen02  **时间**: 2026-12-05 15:51 CST
- **标签**: documentation, nvidia, batch-invariance
- **摘要**: ## Overview  Depends on #68239 (its commit is the first one here; review the second). Under `VLLM_BATCH_INVARIANT=1` on SM10x, NVFP4 (W4A4) and MXFP8 linear layers now run FlashInfer's batch-invariant classes (`mm_fp4` / `mm_mxfp8` with `batch_invariant=True`) instead of CUTLASS NVFP4 and MXFP8 emul…

### #72054 — [[Bugfix][GLM-5.3-Flash] Fall back when the fused indexer cluster cannot launch](https://github.com/vllm-project/vllm/pull/72054)
- **作者**: positive666  **时间**: 2026-12-05 15:43 CST
- **标签**: bug, glm
- **摘要**: ### Motivation  GLM-5.3-Flash can select specialized decode by default on Hopper with TP4 and EP disabled. Its DSA indexer groups 128 key rows into a single thread-block cluster, eight rows per CTA. This requires 16 CTAs. On an NVIDIA H20, CUDA reports a maximum of 12 on the tested device, and CUTLA…

### #72052 — [[CI] Fix B200 nightly Mooncake PD and Qwen3 EPLB under pod isolation](https://github.com/vllm-project/vllm/pull/72052)
- **作者**: khluu  **时间**: 2026-12-05 15:16 CST
- **标签**: ci/build, qwen, kv-connector, mooncake
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  Claude Code here, opening this on behalf of @khluu.  Two optional B200 nightly steps have been red since the b200-k8s pods were isolated (ci-infra#960, 2026-12-01). That change turned off host networking for job pods. ci-infra#972 moved NCCL and UCX to …

### #72051 — [[Bugfix][Rust Frontend] Stop treating an explicit zero repetition_penalty as unset](https://github.com/vllm-project/vllm/pull/72051)
- **作者**: Woolgathererer  **时间**: 2026-12-05 15:07 CST
- **标签**: bug, rust
- **摘要**: ### Motivation  #71653 made `presence_penalty` and `frequency_penalty` optional so that an explicit zero survives the wire. `repetition_penalty` keeps the older shape: a plain `float` whose `0.0` is treated as "unset". The gRPC conversion drops it:  ```rust if d.repetition_penalty != 0.0 {     param…

### #72050 — [[Bugfix][LoRA] Fix expert selection for uneven MoE partitions](https://github.com/vllm-project/vllm/pull/72050)
- **作者**: guan404ming  **时间**: 2026-12-05 15:05 CST
- **标签**: bug
- **摘要**: ### Motivation  - With five experts on two GPUs, LoRA rank 1 loads experts `[2, 3]` instead of `[3, 4]`. - #42737 added per-rank loading. Its start offset assumes equal expert counts.  ### Modifications  - Use the base model’s expert range when loading and packing LoRA weights. - Cover uneven splits…

### #72049 — [[Spec Decode][Perf] Optimize ngram_gpu Triton scan with right-to-left early exit and dynamic grid](https://github.com/vllm-project/vllm/pull/72049)
- **作者**: zhengshuomm  **时间**: 2026-12-05 14:41 CST
- **标签**: speculative-decoding, mrv2
- **摘要**: <!-- markdownlint-disable -->  ### Motivation  `NgramGPUSpeculator` (`vllm/v1/worker/gpu/spec_decode/ngram/speculator.py`) currently has two bottlenecks in its Triton proposal kernels:  1. **Quadratic $O(\text{MAX\_N}^2)$ scan and repeated cross-lane reductions in `_ngram_scan_kernel`**: The kernel …
