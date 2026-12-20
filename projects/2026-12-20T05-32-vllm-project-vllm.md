# vllm-project/vllm — 动态追踪

> 生成时间: 2026-12-20 13:32 CST

## AI 总结

以下是 **vllm-project/vllm** 仓库近期动态的中文摘要：

### 🚀 Release（发布）
近期无新的版本发布。

### 🛠️ Pull Request（拉取请求）
近期的 PR 主要集中在**性能优化、关键 Bug 修复以及多模态/量化支持的扩展**：

**1. 性能优化**
* **多模态处理**：跨解码进程边界共享大型 OpenCV 帧缓冲区，以优化视频处理性能（#75933）。
* **调度器优化**：跨排队请求复用“冷” Mamba 前缀，避免对同一文档的多次重复 prefill（#75931）。
* **KV 连接器**：复用 Mooncake Store 正在进行中的同前缀加载请求，减少并行采样时对相同前缀的重复 GET 操作（#75929）。
* **量化计算**：在 CUDA 上引入 QuACK 的 Walsh-Hadamard 核来旋转线性输入，提升量化性能（#75930）。

**2. Bug 修复**
* **KV 卸载**：修复了启用解码 KV 卸载时，`RSWAManager` 释放解码块导致的过期数据问题，通过置零块 ID 并隔离挂起存储来解决（#75932）。
* **HiSparse (V1)**：修复 `HiSparseCoordinator.free` 未正确处理 `defer_block_free` 机制的逻辑问题（#75928）。
* **量化精度**：修复仅权 FP8 在 FP16 输出且使用 per-channel scale 时产生 NaN logits 的问题，改用 Marlin 内核进行处理（#75926）。

**3. 新特性与配置更新**
* **多模态支持**：为 Molmo3 模型新增 `mm_device_do_normalize` 支持（#75927）。
* **硬件/模型配方**：为 Muse-Glimmer-1.5-30B 更新 NVFP4 配方，新增对 RTX 5090 / RTX Pro 6000 显卡的支持，并在 DGX Spark 默认启用 DFlash2 投机解码（#75925）。
* **文档更新**：跟进外部项目更名，更新 Llama Stack 集成文档为 OGX（#75934）。

### ❗ Issue（议题）
近期无重要 Issue 记录。

---

## 🔀 Pull Requests

### #75934 — [[Doc] Update Llama Stack integration page for the OGX rename](https://github.com/vllm-project/vllm/pull/75934)
- **作者**: alanmathewjoby  **时间**: 2026-12-20 13:13 CST
- **标签**: documentation, llama
- **摘要**: ### Motivation  `docs/deployment/integrations/llamastack.md` is out of date after Llama Stack was renamed to OGX ([announcement](https://ogx-ai.github.io/blog/from-llama-stack-to-ogx), rename PR ogx-ai/ogx#5613):  - The link to `llamastack/llama-stack/tree/main/llama_stack/providers/inline/inference…

### #75933 — [[Perf][Multimodal] Share large OpenCV frame buffers across the decode process boundary](https://github.com/vllm-project/vllm/pull/75933)
- **作者**: EddieTzy  **时间**: 2026-12-20 13:10 CST
- **标签**: multi-modality
- **摘要**: ### Motivation  **Draft for feedback on the transport and the streaming trade-off.** Would the additional IPC path be worthwhile given the increase in pauses on large concurrent video requests?  Isolating OpenCV video decoding in a child process protects the API server from native decoder faults ([#…

### #75932 — [[Bugfix][KV Offload] Zero stale R-SWA block ids and fence their pending stores](https://github.com/vllm-project/vllm/pull/75932)
- **作者**: lkhun9311  **时间**: 2026-12-20 12:51 CST
- **标签**: bug, kv-connector
- **摘要**: ### Motivation  Refs #72341.  When decode KV offloading is enabled, `RSWAManager` frees decode blocks between the prompt and the decode window while a request runs. The offloading connector treated an R-SWA group like full attention. So a delayed store could later raise `KeyError` on completion, and…

### #75931 — [[Perf][Scheduler] Reuse cold Mamba prefixes across queued prompts](https://github.com/vllm-project/vllm/pull/75931)
- **作者**: YaoleWu  **时间**: 2026-12-20 12:33 CST
- **标签**: documentation, scheduler
- **摘要**: ### Motivation  When four requests ask different questions about the same new document, the second request can prefill the document again. The first prompt can pass the point where the questions diverge before vLLM knows to save the Mamba state there. On a 27B hybrid model, using a queued prompt to …

### #75930 — [[Quantization][Perf] Rotate linear inputs with QuACK's Walsh-Hadamard kernel on CUDA](https://github.com/vllm-project/vllm/pull/75930)
- **作者**: Johnsonms  **时间**: 2026-12-20 12:28 CST
- **标签**: documentation, nvidia, quantization
- **摘要**: ### Motivation  `InputHadamardLinearMethod` (`--quantization mxfp4_hadamard32`, online specs with `hadamard_size`, Quark MXFP4 checkpoints with online input rotation) rotates the input of every wrapped linear layer by a block Hadamard matrix. On NVIDIA no MXFP4 kernel fuses that rotation, so each la…

### #75929 — [[Perf][KV Connector] Reuse in-flight Mooncake Store loads for the same prefix](https://github.com/vllm-project/vllm/pull/75929)
- **作者**: YaoleWu  **时间**: 2026-12-20 11:58 CST
- **标签**: documentation, kv-connector, mooncake
- **摘要**: ### Motivation  Parallel samples can each issue a Mooncake Store GET for the same prefix before the first copy reaches the GPU ([#50433](https://github.com/vllm-project/vllm/issues/50433)). With eight `n=4` requests per window, retrying local prefix matching cut GETs from 32 to 8 and raised 27B thro…

### #75928 — [[Bugfix][V1][HiSparse] Respect defer_block_free in HiSparseCoordinator.free](https://github.com/vllm-project/vllm/pull/75928)
- **作者**: Ranga-Prasath-22  **时间**: 2026-12-20 11:50 CST
- **标签**: bug, kv-cache-manager, hisparse
- **摘要**: ### Motivation  When `Scheduler.defer_block_free` is active, `Scheduler._free_request_blocks` detaches a freed or preempted request via `KVCacheManager.pop_blocks_for_free(request)` and holds its blocks in `Scheduler.deferred_frees` until `fence <= processed_step_seq`, preventing reallocation while …

### #75927 — [[MM] Support mm_device_do_normalize for Molmo3](https://github.com/vllm-project/vllm/pull/75927)
- **作者**: yarikama  **时间**: 2026-12-20 11:37 CST
- **标签**: documentation, multi-modality
- **摘要**: ### Motivation  Part of #72871. Depends on #75918: until it merges, this PR also shows its commits, and only the last commit (`a154355ebb`) belongs here. Without #75918, the PPL test fails at -1.52% with the flag on and off, as it does on main (-1.48%); see the PPL test below.  Molmo3 does not suppo…

### #75926 — [[Bugfix][Quantization] Use Marlin for weight-only FP8 with FP16 outputs](https://github.com/vllm-project/vllm/pull/75926)
- **作者**: shreya-v7  **时间**: 2026-12-20 11:31 CST
- **标签**: bug, quantization
- **摘要**: ### Motivation  Weight-only FP8 checkpoints return NaN logits by default with `dtype=float16`.  `HummingFp8LinearKernel` is first in `_POSSIBLE_WFP8A16_KERNELS`. With a per-channel scale, Humming accumulates in FP32, converts the unscaled dot product to FP16, and only then applies the scale. FP8 (E4…

### #75925 — [[Recipe] Add RTX 5090 / RTX Pro 6000 and default DGX Spark to NVFP4 for Muse-Glimmer-1.5-30B](https://github.com/vllm-project/vllm/pull/75925)
- **作者**: gau-nernst  **时间**: 2026-12-20 11:27 CST
- **标签**: recipe
- **摘要**: ## Summary  Updates `recipes/models/meta-models/Muse-Glimmer-1.5-30B.yaml`:  - **RTX 5090 (`verified`)**: Added to `nvfp4` variant with DFlash2 speculative decoding enabled by default, `--max-num-seqs 8`, and `--limit-mm-per-prompt '{"video":0}'` (with a `dflash2_nvfp4` hardware override omitting `-…
