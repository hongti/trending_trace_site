# vllm-project/vllm — 动态追踪

> 生成时间: 2026-11-30 16:54 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm** 近期动态的中文摘要：

### 🐛 Issues (问题反馈)
近期问题主要集中在**内存越界崩溃**、**边界条件处理缺失**以及**多卡分布式训练稳定性**上：
* **KV-cache 与 Attention 越界访问问题**：多位开发者反馈严重 Bug。`flash_attn_varlen_func` 未校验 `block_table` 宽度导致内核越界读取（非法地址崩溃或产生垃圾数据，#70762）；KV-cache 写操作缺乏对 `slot_mapping` 等维度的上限检查，导致静默越界读写（#70761）。
* **零维度导致的计算崩溃**：约 24 个 CUDA 算子在输入张量最后一维大小为 0 时，因直接除以 `size(-1)` 而触发 SIGFPE 进程崩溃，缺乏前置保护（#70757）。
* **Triton 内核计算错误**：`fused_pre_fc_norms` 在处理非连续输入时未做检查，会导致静默计算出错误结果（#70758）。
* **多卡并行崩溃**：在 PP=4 + DP=2 配置下运行 DeepSeek-V2-Lite 时，并发负载启动约一分钟后 `EngineCore` 会以 `RuntimeError("unexpected error")` 崩溃（#70755）。

### 🚀 Pull Requests (代码合并)
近期 PR 主要围绕**性能优化**（针对各类硬件）、**内存与缓存管理修复**以及**新参数引入**：

**重要修复与重构：**
* **[Core] 引擎排空修复**：修复了单进程模式下 `LLM.sleep()` 因未排空进程内引擎而引发的 `RuntimeError`（#70763）。
* **[XPU] KV 显存统计修复**：针对 Intel XPU，在调用 `empty_cache()` 后增加等待，解决因底层的延迟导致 KV cache 可用内存统计偏小的问题（#70764）。
* **[KV Offload] 卸载逻辑重构**：移除了当前 KV 卸载查找中的副作用（如提前提升数据块），重构为只读查找与精确键提交机制，提高稳定性（#70760, #70759）。

**性能优化：**
* **[ROCm] 分割段优化**：针对 AMD CDNA4 (gfx950) 架构上的小批次 Decode，将 split-KV 分段数从 16 提升至 64，提升 Attention 性能（#70754）。
* **[CPU] 词表检测降耗**：优化 `CPUBadWords`，避免在每次解码步中把全部生成历史转为 Python list，仅提取所需后缀，大幅降低 CPU 开销（#70753）。
* **[MRV2] 降低稀疏掩码开销**：减少稀疏采样掩码解码时的宿主机（CPU）计算负担（#70751）。
* **[Qwen4Exp] 算子融合**：将小批次（M<=48）下的 HC 上投影与门控混合算子融合进 CuTe-DSL，提升 SM80+ 显卡上的执行效率（#70750）。

**新特性：**
* **[Core] 独占 CPU 核心**：新增 `--engine-core-cpus` 参数，允许为 `EngineCore` 的忙循环线程分配专属 CPU 核心，将其余线程转移至其他核心，以减少资源争用提升性能（#70749）。

### 📦 Release (版本发布)
* 近期暂无新的正式版本发布记录。

---

## 🐛 Issues

### #70762 — [[Bug]: flash_attn_varlen_func does not check block_table width against seqused_k — kernel reads past the metadata tensor (illegal-address crash or silent garbage pages)](https://github.com/vllm-project/vllm/issues/70762)
- **作者**: qingmengmeng  **时间**: 2026-11-30 16:31 CST
- **标签**: bug
- **摘要**: ### Your current environment  ==============================         System Info ============================== OS                           : Ubuntu 24.04.3 LTS (x86_64) GCC version                  : (Ubuntu 13.3.0-6ubuntu2~24.04.1) 13.3.0 Clang version                : Could not collect CMake ver…

### #70761 — [[Bug]: KV-cache write ops perform no upper-bound check on slot_mapping / block_table / block_mapping — silent out-of-bounds reads and writes](https://github.com/vllm-project/vllm/issues/70761)
- **作者**: qingmengmeng  **时间**: 2026-11-30 16:28 CST
- **标签**: bug
- **摘要**: ### Your current environment  ==============================         System Info ============================== OS                           : Ubuntu 24.04.3 LTS (x86_64) GCC version                  : (Ubuntu 13.3.0-6ubuntu2~24.04.1) 13.3.0 Clang version                : Could not collect CMake ver…

### #70758 — [[Bug]: vllm.kernels.triton.fused_pre_fc_norms silently computes wrong results on non-contiguous inputs](https://github.com/vllm-project/vllm/issues/70758)
- **作者**: qingmengmeng  **时间**: 2026-11-30 16:18 CST
- **标签**: bug
- **摘要**: ### Your current environment  ==============================         System Info ============================== OS                           : Ubuntu 24.04.3 LTS (x86_64) GCC version                  : (Ubuntu 13.3.0-6ubuntu2~24.04.1) 13.3.0 Clang version                : Could not collect CMake ver…

### #70757 — [[Bug]: ~24 CUDA ops crash the process with SIGFPE on zero-size last dim (numel()/size(-1) division before any guard)](https://github.com/vllm-project/vllm/issues/70757)
- **作者**: qingmengmeng  **时间**: 2026-11-30 16:15 CST
- **标签**: bug, quantization
- **摘要**: ### Your current environment  Collecting environment information... ==============================         System Info ============================== OS                           : Ubuntu 24.04.3 LTS (x86_64) GCC version                  : (Ubuntu 13.3.0-6ubuntu2~24.04.1) 13.3.0 Clang version       …

### #70755 — [[Bug]: EngineCore dies with RuntimeError("unexpected error") in step_with_batch_queue under PP=4 + DP=2 (DeepSeek-V2-Lite, nightly)](https://github.com/vllm-project/vllm/issues/70755)
- **作者**: YiboZh  **时间**: 2026-11-30 16:10 CST
- **标签**: deepseek
- **摘要**: ### Your current environment  <details> <summary>Environment (key facts)</summary>  ```text GPU      : 8x NVIDIA H200 (SM 9.0), driver 580.126.16 vLLM     : 0.34.1rc1.dev263+g0ed20f251 (nightly, 2026-11-29) PyTorch  : 2.14.0+cu132, CUDA 13.2 Model    : deepseek-ai/DeepSeek-V2-Lite-Chat ```  </detail…

## 🔀 Pull Requests

### #70764 — [[XPU] Wait after empty_cache to fix under-reported KV cache memory](https://github.com/vllm-project/vllm/pull/70764)
- **作者**: zhenwei-intel  **时间**: 2026-11-30 16:45 CST
- **标签**: intel-gpu
- **摘要**: ## Purpose  On XPU, `empty_cache()` returns before Level Zero has handed the freed memory back to the driver (observed lag: ~1–3 ms). A `get_memory_info()` call right after it can therefore under-report free memory. During profiling this makes the KV cache smaller than it should be, and the error is…

### #70763 — [[Bugfix][Core] Drain the in-process engine before any cache-clearing pause](https://github.com/vllm-project/vllm/pull/70763)
- **作者**: wangshen-tech  **时间**: 2026-11-30 16:35 CST
- **标签**: bug, kv-connector, scheduler
- **摘要**: ## Overview  Fixes #70210.  With `VLLM_ENABLE_V1_MULTIPROCESSING=0`, `LLM.sleep(level >= 1)` can raise a `RuntimeError` when a finished request still holds KV cache blocks for a pending connector transfer.  The in-process engine currently drains pending work before a cache-clearing pause only when `…

### #70760 — [[KV Offload] Replace create_store_job with claim_hits for serving tiers](https://github.com/vllm-project/vllm/pull/70760)
- **作者**: orozery  **时间**: 2026-11-30 16:24 CST
- **标签**: ready, nixl
- **摘要**: ## Series: read-only lookup, exact-key commit  Today the offloading lookup has side effects: it promotes chunks and records their provenance while it walks, before the connector knows which keys it will load, and nothing it finds is reserved until the load. This series moves those effects into one `…

### #70759 — [[KV Offload] Replace get_load_source with commit_hits](https://github.com/vllm-project/vllm/pull/70759)
- **作者**: orozery  **时间**: 2026-11-30 16:24 CST
- **标签**: ready, kv-connector, nixl
- **摘要**: ## Series: read-only lookup, exact-key commit  Today the offloading lookup has side effects: it promotes chunks and records their provenance while it walks, before the connector knows which keys it will load, and nothing it finds is reserved until the load. This series moves those effects into one `…

### #70756 — [[XPU][CI] Reenable two cases in test_derender_parity for Intel CI](https://github.com/vllm-project/vllm/pull/70756)
- **作者**: RyanMa29  **时间**: 2026-11-30 16:11 CST
- **标签**: intel-gpu, ci/build
- **摘要**: ## Overview  Reenable two cases in derender parity test for Intel CI  https://github.com/vllm-project/vllm/pull/67742 enabled batch invariance in test_derender_parity to fix cuda ci failure caused by flaky cases. This also makes the two cases pass on XPU  ## Validation to reproduce: ``` pytest -s -v…

### #70754 — [[ROCm][Perf] Use 64 split-KV segments for small decode batches on gfx950 (CDNA4)](https://github.com/vllm-project/vllm/pull/70754)
- **作者**: lohiaj  **时间**: 2026-11-30 16:08 CST
- **标签**: rocm
- **摘要**: ## Overview  `TritonAttentionMetadataBuilder` bumps `num_par_softmax_segments` from 16 to 64 for small decode batches on SM120 (#58482), and #66485 adds the same rule for CDNA3 (`gfx942`). On MI355X (`gfx950`, CDNA4, 256 CUs), small decode batches still stay at 16 segments — at B=1 with 8 KV heads t…

### #70753 — [[Perf][CPU] Only extract required history suffix in CPUBadWords](https://github.com/vllm-project/vllm/pull/70753)
- **作者**: QRMM  **时间**: 2026-11-30 15:58 CST
- **标签**: cpu
- **摘要**: ## Purpose Avoid materializing the entire generated token history into a Python `list` and reconstructing `list(prefix)` for every bad word on each decode step in `CPUBadWords.apply`.  ## Changes - Pre-convert each bad word's prefix into a `tuple` and cache `max_prefix_len` per request in `add_reque…

### #70751 — [[Perf][MRV2] Reduce CPU overhead of sparse sampling mask decoding](https://github.com/vllm-project/vllm/pull/70751)
- **作者**: iwantknow1  **时间**: 2026-11-30 15:42 CST
- **标签**: mrv2
- **摘要**: ## Overview  Reduce host work when `SamplingMaskTensors.tolists()` decodes a sparse packed sampling mask. This is part of the rollout path discussed in #42259 and is exercised by Ascend's packed-mask path in [vllm-project/vllm-ascend#17193](https://github.com/vllm-project/vllm-ascend/pull/17193).  D…

### #70750 — [[Perf][Qwen4Exp] Fuse small-M HC up-projection and gate mix in CuTe-DSL](https://github.com/vllm-project/vllm/pull/70750)
- **作者**: gau-nernst  **时间**: 2026-11-30 15:34 CST
- **标签**: qwen
- **摘要**: <!-- markdownlint-disable -->  ## Overview  Port the CuTe-DSL `hc_up_mix` kernel from #66865 into the stock Qwen4Exp `GatedResidual._up_gate_mix` path (SM80+, 1 <= M <= 48 where a fused large-M kernel exists). It fuses the HC up-projection GEMM, the sigmoid gate and the 4-stream gated mean into one …

### #70749 — [[Core] Add --engine-core-cpus to give the EngineCore busy loop its own CPU core](https://github.com/vllm-project/vllm/pull/70749)
- **作者**: wolfcomos  **时间**: 2026-11-30 15:16 CST
- **标签**: documentation
- **摘要**: ## Overview  Adds `--engine-core-cpus` (default unset: no change). It gives the busy-loop thread of each `EngineCore` process a CPU core of its own and moves every other thread of that process to other CPUs.  `--numa-bind*` chooses CPUs per process. Inside an `EngineCore` process, the busy loop that…
