# vllm-project/vllm — 动态追踪

> 生成时间: 2026-12-29 15:36 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm** 近期动态的中文摘要：

### 🚀 Pull Request (PR)
近期 PR 主要集中在核心机制优化、多硬件平台适配以及基准测试与前端的 Bug 修复：

**核心与性能优化**
* **Mamba 模型缓存优化 (#78687)**：针对使用前缀缓存的混合 Mamba/GDN 模型，跳过最后一次 prefill 的最后可缓存边界停止点，避免不必要的分割。
* **KV Offload 改进 (#78679, #78678)**：修复了可恢复流式会话结束后仍收集解码状态的问题，改为存储最后的解码 checkpoint；同时修正了直接 FS 传输时间的测量逻辑，确保在 I/O 完成时计时，避免统计误差。

**重要 Bug 修复**
* **分布式与 MLA 修复 (#78681, #78685)**：修复了当 `data_parallel_size=1` 时 Ray DP master IP 被意外覆盖回退的问题；修复了 MLA 在开启 `VLLM_BATCH_INVARIANT=1` 时，上下文分片破坏批次不变性导致输出受其他请求影响的问题。
* **PyTorch 状态污染修复 (#78680)**：将禁用 cuDNN SDPA 的时机从模块导入时延迟到 worker 调用时，避免导入 `vllm.LLM` 时篡改 PyTorch 全局进程状态。
* **XPU 平台适配 (#78683)**：为 Qwen4Exp 模型在 XPU 平台上实现了 `compute_logits_local`，修复了启用批处理分片采样时的报错。
* **前端异常处理 (#78686)**：修复了一个客户端的未处理异常导致连接未正确关闭，进而影响其他有效请求的问题。
* **基准测试修复 (#78684, #78682)**：修复了被中止的 openai-audio 流被误判为成功的问题；并修复了 Infinity CLIP 后端无法处理包含多张图片的请求导致测试崩溃的问题。

### 📝 Issue
* 近期未提供公开的 Issue 讨论动态。

### 📦 Release
* 近期无新版本发布动态。

---

## 🔀 Pull Requests

### #78687 — [[Core][Mamba] Skip the last-cacheable-boundary stop on the final pref…](https://github.com/vllm-project/vllm/pull/78687)
- **作者**: lihaoyu37  **时间**: 2026-12-29 15:36 CST
- **摘要**: ## Motivation  For hybrid Mamba/GDN models with `mamba_cache_mode="align"` and prefix caching, `Scheduler._mamba_block_aligned_split()` clips every prefill chunk at `last_cache_position` ("Never run past the last cacheable block boundary mid-chunk"). When the whole remaining prompt already fits in t…

### #78686 — [[Bugfix][Frontend] Announce the connection close after an unhandled exception](https://github.com/vllm-project/vllm/pull/78686)
- **作者**: PRANAV16181  **时间**: 2026-12-29 15:31 CST
- **标签**: bug, frontend
- **摘要**: ### Motivation  One client's failing request can make another client's valid request fail.  **Root cause.** The catch-all `Exception` handler runs in Starlette's `ServerErrorMiddleware`, which sends the 500 and then always re-raises. Uvicorn sees the exception and closes the connection, but the 500 …

### #78685 — [[Bugfix][MLA] Keep context splits batch invariant](https://github.com/vllm-project/vllm/pull/78685)
- **作者**: amazingljd  **时间**: 2026-12-29 15:27 CST
- **标签**: bug, batch-invariance
- **摘要**: ### Motivation  Under `VLLM_BATCH_INVARIANT=1`, an MLA request's output can depend on which other requests are in its batch. The chunked-context planner (`plan_mla_context_chunks`) packs requests' contexts into a fixed workspace in order and splits the next request to fill the remaining space. A spl…

### #78684 — [[Bugfix][Benchmark] Count aborted openai-audio streams as failed](https://github.com/vllm-project/vllm/pull/78684)
- **作者**: Andy-swag  **时间**: 2026-12-29 15:26 CST
- **标签**: bug, documentation, performance
- **摘要**: ### Motivation  Whisper streamed one token (`" the"`) before the request was aborted. The server sent `finish_reason: "abort"`, usage and `[DONE]`. `vllm bench serve --backend openai-audio` counted it as a successful transcription because it only checked for a top-level `error`.  Related to #75366. …

### #78683 — [[Bugfix][XPU] Qwen4Exp: implement compute_logits_local for batch-sharded sampling](https://github.com/vllm-project/vllm/pull/78683)
- **作者**: yma11  **时间**: 2026-12-29 15:22 CST
- **标签**: bug, intel-gpu, speculative-decoding, qwen
- **摘要**: ### Motivation  On XPU, serving Qwen4Exp with `--enable-batch-sharded-sampling` fails on the first sampling step:  ``` AttributeError: 'Qwen4ExpForCausalLM' object has no attribute 'compute_logits_local' ```  `Qwen4ExpForConditionalGeneration` inherits `compute_logits_local` from `Qwen3_5ForConditio…

### #78682 — [[Bugfix][Benchmarks] Handle multiple images in Infinity CLIP requests](https://github.com/vllm-project/vllm/pull/78682)
- **作者**: Xuhang0607  **时间**: 2026-12-29 15:19 CST
- **标签**: bug, documentation, performance
- **摘要**: ### Motivation  `vllm bench serve --backend infinity-embeddings-clip --dataset-name custom_image` fails before sending a request when a row contains two images. [CustomImageDataset](https://github.com/vllm-project/vllm/blob/82b186332050086d6d5abc711168eef352d83d9a/vllm/benchmarks/datasets/datasets.p…

### #78681 — [[Bugfix][Distributed] Keep resolved Ray DP master IP when data_parallel_size=1](https://github.com/vllm-project/vllm/pull/78681)
- **作者**: under-stand  **时间**: 2026-12-29 15:19 CST
- **标签**: bug, ray
- **摘要**: Fixes #78370.  ## Root Cause When running with Ray and `data_parallel_size == 1`, `ParallelConfig` overwrote/discarded the resolved Ray DP master IP (falling back to `127.0.0.1` or dropping the configured port/address).  ## Fix - Preserve the resolved Ray DP master IP and port in `vllm/config/parall…

### #78680 — [[Bugfix][Core] Scope cuDNN SDPA disable to worker calls instead of import time](https://github.com/vllm-project/vllm/pull/78680)
- **作者**: under-stand  **时间**: 2026-12-29 15:19 CST
- **标签**: bug, nvidia
- **摘要**: Fixes #74787.  ## Root Cause `vllm/platforms/cuda.py` called `torch.backends.cuda.enable_cudnn_sdp(False)` at module import time. Importing `vllm.LLM` (or `vllm.platforms.cuda`) mutated PyTorch's process-wide cuDNN SDPA setting, silently changing the attention kernel used by colocated frameworks (su…

### #78679 — [[KV Offload] Store the last decode checkpoint when a resumable request finishes](https://github.com/vllm-project/vllm/pull/78679)
- **作者**: Alex-ai-future  **时间**: 2026-12-29 15:15 CST
- **标签**: kv-connector, kv-cache-manager
- **摘要**: ### Motivation  A streaming session keeps `request.resumable` set after the turn actually ends. `collect_finished_decode_states` treated that flag as evidence that the session would continue and returned `[]`, so the last decode checkpoint never entered the offload store.  That flag is the wrong gat…

### #78678 — [[Bugfix][KV Offload] Measure direct FS transfer time at I/O completion](https://github.com/vllm-project/vllm/pull/78678)
- **作者**: waizuichougou  **时间**: 2026-12-29 14:59 CST
- **标签**: bug, nixl
- **摘要**: ### Motivation  The direct FS worker starts timing after submitting all files and stops when `get_finished()` polls the job. This can miss I/O that ran during submission and count unrelated computation after I/O finished, distorting the reported transfer time and derived bandwidth.  ### Modification…
