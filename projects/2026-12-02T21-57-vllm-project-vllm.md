# vllm-project/vllm — 动态追踪

> 生成时间: 2026-12-03 05:57 CST

## AI 总结

以下是 **vllm-project/vllm** 仓库近期的动态摘要：

### 🚀 Pull Requests (PR)
本期 PR 活动主要集中于**性能优化、投机解码增强、架构适配及多项重要 Bug 修复**：

**1. 重要 Bug 修复**
*   **Elastic EP 精度修复 (#71423)**：修复了 Elastic EP 在扩展后重建 Hopper CuteDSL 内核时专家偏移量计算错误的问题，确保缩放后的计算结果准确。
*   **Blackwell 架构 MLA 修复 (#71415)**：修复了 float16 MLA 模型在 Blackwell (SM100) 架构上首次前向传播时因误选 `trtllm-gen` 后端导致的崩溃，现不再为 float16 选择该后端。
*   **投机解码 CUDA Graph 修复 (#71416)**：修复了 FULL CUDA Graph 重放时，草稿模型的注意力元数据未按 `max_seq_len` 构建的问题。
*   **外部缓存统计修复 (#71422)**：修复了未启用外部缓存的请求被错误计入“缓存查找失败”统计的问题，现在将直接跳过此类请求的统计。

**2. 性能优化**
*   **序列并行性能提升 (#71421)**：优化 `sp_reduce_scatter` 操作，仅对需要填充的行置零，避免了对整个张量进行冗余的填充和复制操作。
*   **ROCm 平台 DSv4 性能提升 (#71414)**：在 ROCm 上将 DeepSeek-V4 C4A 稀疏索引器的解码行跨 TP（张量并行）rank 进行分片，消除了原先每个 rank 重复计算导致的算力浪费。

**3. 投机解码 增强**
*   **宽松接受机制 (#71418)**：为 V2 拒绝采样器引入可选的“宽松接受”策略，保留目标模型认为几乎同等可能的草稿 token，避免严格拒绝造成的性能浪费。
*   **Top-p 核采样匹配 (#71419)**：修复 DFlash2 草稿遍历逻辑，使其正确匹配请求的 `top_p` 核采样分布。

**4. 核心机制改进**
*   **Mamba 前缀缓存 (#71420)**：在 Mamba 对齐模式下，当剩余 token 预算导致分块长度为 0 时，改为跳过该块，而不是错误地结束等待扫描。
*   **数据并行 (DP) 同步预算 (#71417)**：在 DP+EP（专家并行）场景下新增可选的 DP 同步 prefill token 预算，确保所有 DP rank 的前向计算保持锁步同步，防止集体通信死锁。

---
*注：本次输入数据中未包含 Issue 和 Release 相关信息，故省略对应归纳。*

---

## 🔀 Pull Requests

### #71423 — [[Elastic EP] Fix CuteDSL accuracy after scaling](https://github.com/vllm-project/vllm/pull/71423)
- **作者**: itayalroy  **时间**: 2026-12-03 05:44 CST
- **标签**: ready, nvidia
- **摘要**: Elastic EP rebuilt Hopper CuteDSL kernels with the wrong expert offset, causing incorrect answers after scaling. Initialize the offset from the rank and expert counts when the kernel is created.  Validated the CI test suite on 4 H100 GPUs. All four previously failing Elastic EP scenarios pass. Scale…

### #71422 — [[Bugfix][Metrics] Skip external cache stats for skipped lookups](https://github.com/vllm-project/vllm/pull/71422)
- **作者**: Heman10x-NGU  **时间**: 2026-12-03 05:43 CST
- **标签**: bug, scheduler
- **摘要**: ### Motivation  In plain words: vLLM reports how often it finds a prompt's data in an outside cache. Some requests are never allowed to use that cache, but vLLM still counted them as failed lookups, so the reported hit rate came out too low. This change stops counting those requests.  The requests i…

### #71421 — [[Perf] Sequence-parallel reduce-scatter: zero only the pad rows](https://github.com/vllm-project/vllm/pull/71421)
- **作者**: viraatc  **时间**: 2026-12-03 05:42 CST
- **摘要**: ### Motivation  `sp_reduce_scatter` pads its input to a multiple of the TP size with `F.pad`, which first fills the whole padded tensor with zeros and then copies the rows in. Only the pad rows need zeros.  ### Modifications  - New opt-in knob `VLLM_SP_RS_PAD_FILL_ONLY=1` (default off; behaviour unc…

### #71420 — [[Core][Mamba] Skip zero-length aligned prefill chunks instead of ending the waiting scan](https://github.com/vllm-project/vllm/pull/71420)
- **作者**: viraatc  **时间**: 2026-12-03 05:42 CST
- **标签**: scheduler
- **摘要**: ### Motivation  With Mamba prefix caching (align mode), `Scheduler._mamba_block_aligned_split` rounds a non-final prefill chunk down to a multiple of the Mamba block size. When the token budget left after earlier requests is smaller than one block, the head waiting request's chunk rounds to 0 and `s…

### #71419 — [[Spec Decode] Match the DFlash2 draft walk to the request's top-p nucleus](https://github.com/vllm-project/vllm/pull/71419)
- **作者**: viraatc  **时间**: 2026-12-03 05:42 CST
- **标签**: speculative-decoding, mrv2, dflash
- **摘要**: ### Motivation  The DFlash2 / LiLiCorr candidate walk samples each draft token from `softmax(scores / T)` over the K candidates and ignores the request's `top_p`. The target's verify distribution is the `top_p` nucleus of `softmax(logits / T)`, so a draft token outside that nucleus has target probab…

### #71418 — [[Spec Decode] Add opt-in lenient acceptance to the V2 rejection sampler](https://github.com/vllm-project/vllm/pull/71418)
- **作者**: viraatc  **时间**: 2026-12-03 05:41 CST
- **标签**: speculative-decoding, mrv2
- **摘要**: ### Motivation  Strict speculative-decoding rejection (accept with probability `min(1, p/q)`) discards draft tokens that the target model finds nearly as likely as the draft did. Accepting those lengthens accepted runs, at the cost of a sampling distribution that is no longer exactly the target's.  …

### #71417 — [[Core][DP] Add an opt-in DP-synchronized prefill token budget](https://github.com/vllm-project/vllm/pull/71417)
- **作者**: viraatc  **时间**: 2026-12-03 05:40 CST
- **标签**: scheduler
- **摘要**: ### Motivation  With data parallelism and expert parallelism, every DP rank's forward runs in lockstep (the MoE dispatch/combine is a collective over the EP group, and idle ranks run a dummy batch). On a prefill engine the rank that happens to take the longest prompt sets every rank's step time, whi…

### #71416 — [[Bugfix][Spec Decode] Build FULL-replay draft metadata for the captured max_seq_len](https://github.com/vllm-project/vllm/pull/71416)
- **作者**: MatthewBonanni  **时间**: 2026-12-03 05:38 CST
- **标签**: bug, speculative-decoding, mrv2, dflash
- **摘要**: ## Purpose  A FULL CUDA graph replays attention kernels captured with `max_seq_len = max_model_len`, but `DraftModelSpeculator._build_attn_metadata` built the replay's metadata with the draft's actual `max_seq_len`. FA3's scheduler (`get_scheduler_metadata`) and forward each turn a sliding window of…

### #71415 — [[Bugfix][Attention] MLA on SM100: do not select trtllm-gen backends for float16](https://github.com/vllm-project/vllm/pull/71415)
- **作者**: yunweili3  **时间**: 2026-12-03 05:31 CST
- **标签**: bug, nvidia
- **摘要**: ### Motivation  float16 MLA models fail on Blackwell (SM100) at their first forward:  ```text # DeepSeek-V2-Lite-Chat (MLA 128/64/128), first decode RuntimeError: Error in function 'trtllm_paged_attention_launcher' at .../trtllm_fmha_kernel_launcher.cu:477: Missing TRTLLM-GEN kernel (decode): ... # …

### #71414 — [[ROCm][Perf][DSv4] Shard the decode indexer rows across TP ranks](https://github.com/vllm-project/vllm/pull/71414)
- **作者**: peizhang56  **时间**: 2026-12-03 05:18 CST
- **标签**: rocm, ci/build, deepseek
- **摘要**: ### Motivation  On ROCm, every TP rank runs the DeepSeek-V4 C4A sparse indexer (paged MQA logits + top-k) on every decode row, so the work is repeated TP times. It grows with batch size and context length, and speculative decoding multiplies the decode rows.  ### Modifications  - `vllm/v1/attention/…
