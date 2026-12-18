# vllm-project/vllm — 动态追踪

> 生成时间: 2026-12-18 13:49 CST

## AI 总结

以下是 **vllm-project/vllm** 仓库近期动态的中文摘要：

### 📋 Issue 提案
*   **#75472 [RFC]: 调度器中的 KV cache 可观测性指标**
    *   **概要**：提出增强 vLLM 的 KV cache 监控能力。当前的指标（如 `vllm:kv_cache_usage_perc`）仅反映整体使用率，且将缓存的 prefix blocks 算作空闲，无法解释为何等待中的请求无法获取 blocks。该 RFC 建议引入更细粒度的指标以暴露调度阻塞的真实原因。

### 🔀 Pull Request 动态

**核心与 API 修复**
*   **#75478 [Bugfix][Core] 修复多模态 Mamba 前缀缓存的调度器活锁**：解决了在关闭分块预填充（`enable_chunked_prefill=False`）时，多模态 prefill 被 `_mamba_block_aligned_split()` 裁剪到最后一个可缓存块边界，进而导致调度器死锁的问题。
*   **#75474 [Bugfix][OpenAI] 规范工具校验**：修复了当指定了具名 `tool_choice` 但传入的 `tools` 格式错误时无法被正确拦截的问题，现会直接返回 400 错误码。
*   **#70470 [Bugfix][Multimodal] 修复媒体域名匹配大小写问题**：使 `--allowed-media-domains` 参数支持大小写不敏感匹配，修复了由于 URL 解析器默认转小写而导致的配置失效问题。

**底层与前端优化**
*   **#75473 [Bugfix][Rust Frontend] 修复分词不一致**：改用 `fastokens` 加载 `tiktoken.model` 文件，解决了 Rust 前端在处理 500 字节以上的长文本时，分词结果与原版 tiktoken 不一致的问题。
*   **#75471 [KV Offload][P2P] 优化内存锁定报错**：当 P2P 传输层在 UCX 注册主机内存失败时，明确指出了 locked-memory（锁定内存）的限制，提升了报错的易读性。
*   **#75479 [Build][CPU][RISC-V] 增强 RVV VLEN 探测兼容性**：当 `/proc/cpuinfo` 中缺少 `zvl<N>b` 标识时，通过探测 `vlenb` CSR 来自动获取 VLEN，提升了 RISC-V 架构构建的兼容性。

**CI 测试（草稿）**
*   **#75477, #75476, #75475, #75468 [CI] HAMi 负载测试**：提交了多个用于 CI 基础设施测试的临时草稿（标记为 Do not merge），主要测试在 H100/B200 环境下，允许步骤在 YAML 中自定义共享 GPU 内存限制（`gpu_memory_gib`）。

### 🚀 Release 版本发布
*   **无**：近期暂无正式版本发布。

---

## 🐛 Issues

### #75472 — [[RFC]: KV cache observability metrics in the scheduler](https://github.com/vllm-project/vllm/issues/75472)
- **作者**: nkbansal237  **时间**: 2026-12-18 13:20 CST
- **标签**: RFC, scheduler
- **摘要**: ### Motivation.  For the KV cache, vLLM exposes little beyond how full it is (`vllm:kv_cache_usage_perc`). Usage counts cached prefix blocks as free, doesn't say why a waiting request can't get blocks, and doesn't show failed KV transfers, memory wasted inside blocks, or what is holding the blocks. …

## 🔀 Pull Requests

### #75479 — [[Build][CPU][RISC-V] Probe RVV VLEN via the vlenb CSR when /proc/cpuinfo lacks zvl<N>b tokens](https://github.com/vllm-project/vllm/pull/75479)
- **作者**: HiderX  **时间**: 2026-12-18 13:44 CST
- **标签**: ci/build, cpu
- **摘要**: ### Purpose  The riscv64 CPU-build VLEN autodetect in `cmake/cpu_extension.cmake` parses `/proc/cpuinfo` for `zvl<N>b` tokens. Kernels that advertise the base `v` extension without any `zvl<N>b` token defeat it, and the configure aborts with `FATAL_ERROR` even though the hardware has full RVV. Examp…

### #75478 — [[Bugfix][Core] Avoid scheduler livelock on unchunked multimodal Mamba prefix caching](https://github.com/vllm-project/vllm/pull/75478)
- **作者**: KeBbboy  **时间**: 2026-12-18 13:36 CST
- **标签**: bug, scheduler
- **摘要**: When Mamba prefix caching is enabled with `enable_chunked_prefill=False`, `_mamba_block_aligned_split()` clips a long multimodal prefill to the last cacheable block boundary before `_plan_encoder_inputs()`. Previously, the unchunked multimodal guard compared `num_new_tokens` against the full remaini…

### #75477 — [[CI][Do not merge] HAMi trial: lower limits round](https://github.com/vllm-project/vllm/pull/75477)
- **作者**: Thangnguyenvn98  **时间**: 2026-12-18 13:35 CST
- **标签**: ci/build
- **摘要**: Throwaway draft for a scoped CI build. It stages a ci-infra pipeline generator change that lets a step declare its shared-GPU memory limit (`gpu_memory_gib`) in its own YAML. The limits here are trial values, not proposals. Do not merge or review. I'll close this PR after the build.  🤖 Generated wit…

### #75476 — [[CI][Do not merge] HAMi load test H100 (b)](https://github.com/vllm-project/vllm/pull/75476)
- **作者**: Thangnguyenvn98  **时间**: 2026-12-18 13:33 CST
- **摘要**: Throwaway draft for a scoped CI build. It stages a ci-infra pipeline generator change that lets a step declare its shared-GPU memory limit (`gpu_memory_gib`) in its own YAML. The limits here are trial values, not proposals. Do not merge or review. I'll close this PR after the build.  🤖 Generated wit…

### #75475 — [[CI][Do not merge] HAMi load test H100 (a)](https://github.com/vllm-project/vllm/pull/75475)
- **作者**: Thangnguyenvn98  **时间**: 2026-12-18 13:32 CST
- **标签**: ci/build
- **摘要**: Throwaway draft for a scoped CI build. It stages a ci-infra pipeline generator change that lets a step declare its shared-GPU memory limit (`gpu_memory_gib`) in its own YAML. The limits here are trial values, not proposals. Do not merge or review. I'll close this PR after the build.  🤖 Generated wit…

### #75474 — [[Bugfix][OpenAI] Reject malformed tools with named tool_choice as 400](https://github.com/vllm-project/vllm/pull/75474)
- **作者**: njh1205  **时间**: 2026-12-18 13:22 CST
- **标签**: bug, frontend
- **摘要**: Fixes #75457.  ## Root cause  `ChatCompletionRequest.check_tool_usage` is a Pydantic `mode="before"` validator, so it scans the raw `tools` value before field validation. The final match check did:  ```python if any(tool["function"]["name"] == function_name for tool in tools): ```  With a named `too…

### #75473 — [[Bugfix][Rust Frontend] Load tiktoken files with fastokens so long pieces match tiktoken](https://github.com/vllm-project/vllm/pull/75473)
- **作者**: waynehacking8  **时间**: 2026-12-18 13:21 CST
- **标签**: bug, rust
- **摘要**: ### Motivation  Part of #73240. The Rust frontend loads a `tiktoken.model` file with riptoken 0.3.0 by default. In a piece (one chunk the split pattern cuts) of 500 bytes or more, riptoken merges pairs of equal rank from the right, while tiktoken merges them from the left. Long runs of one character…

### #75471 — [[KV Offload][P2P] Name the locked-memory limit when pinning the host region fails](https://github.com/vllm-project/vllm/pull/75471)
- **作者**: sohom-cs  **时间**: 2026-12-18 13:20 CST
- **标签**: nixl
- **摘要**: ### Motivation  Fixes #74044.  The P2P tier's UCX-only agent pins its host region when it registers it with NIXL: by UCX's default on x86, and on Grace and Vera since #73113. Each RDMA device that registers the region pins it again and charges all of it to `RLIMIT_MEMLOCK`, unless the process has `C…

### #75470 — [[Bugfix][Multimodal] Match `--allowed-media-domains` case-insensitively](https://github.com/vllm-project/vllm/pull/75470)
- **作者**: Anurag-5ingh  **时间**: 2026-12-18 13:19 CST
- **标签**: bug, frontend, multi-modality
- **摘要**: ### Motivation  Fixes #75469.  `--allowed-media-domains` compares the URL's host name with the configured entries exactly as typed, but `urllib3.util.parse_url` always lowercases the host name. An entry with any upper-case letter (e.g. `--allowed-media-domains Upload.Wikimedia.org`) therefore never …

### #75468 — [[CI][Do not merge] HAMi trial: JIT-heavy B200 steps with HOME on /dev/shm](https://github.com/vllm-project/vllm/pull/75468)
- **作者**: Thangnguyenvn98  **时间**: 2026-12-18 13:14 CST
- **标签**: ci/build
- **摘要**: Throwaway draft for a scoped CI build. It stages a ci-infra pipeline generator change that lets a step declare its shared-GPU memory limit (`gpu_memory_gib`) in its own YAML. The limits here are trial values, not proposals. Do not merge or review. I'll close this PR after the build.  🤖 Generated wit…
