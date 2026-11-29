# vllm-project/vllm — 动态追踪

> 生成时间: 2026-11-29 15:53 CST

## AI 总结

以下是 **vllm-project/vllm** 仓库近期的动态摘要：

### 🐛 Issue 动态
- **DeepSeek-V4-Flash-Vision-Exp 多节点部署挂起 (#70591)**
  在 vLLM v0.31.0 版本中，使用双 GB10 节点（aarch64 架构）并以 TP=2 部署 `DeepSeek-V4-Flash-Vision-Exp` 模型时，引擎在加载权重后卡死于视觉编码器缓存探测阶段。

### 🔧 Pull Request 动态
近期 PR 主要集中在**性能优化、底层 Bug 修复以及对新模型架构的适配**：

- **性能优化 (Perf)**
  - **DeepSeek-V4.1 大模型 Prefill 优化 (#70595)**：针对 Hopper 架构 TP8+EP（张量并行+专家并行）环境，将四流 mHC 残差计算按 token 行分布，并通过 reduce-scatter 优化注意力与专家输出，显著提升大规模 Prefill 性能。

- **新特性与重构 (Feature / Refactor)**
  - **RL 容错支持 (#70593)**：实现从 ModelLoader 到 EngineCore 的启动时 `weight_version` 传递，为强化学习场景下的 P2P/动态模型加载容错机制铺平道路。
  - **Mooncake KV Connector 重构 (#70592)**：共享常规路径与 HiSparse 路径的 KV buffer 注册逻辑，并在注册失败时主动中断，提升代码健壮性。

- **关键 Bug 修复 (Bugfix)**
  - **CUDA Graph R-SWA 掩码丢失 (#70597)**：修复在全图捕获期间未暂存 R-SWA 前缀长度，导致 graph replay 时注意力掩码静默丢失的问题。
  - **Gemma 4 流水线并行修复 (#70596)**：确保 Gemma 4 的 KV 读取器及其源层在流水线并行（PP）切分时保持在同一阶段，避免 PP=2 时出错。
  - **mxfp4_mla 精度溢出 (#70594)**：修复 `mxfp4_mla` 读取器中 E8M0 缩放指数溢出/下溢导致的 IEEE-754 指数与符号位损坏问题。
  - **内存对齐崩溃修复 (#70589, #70588)**：修复 Mamba/KDA 解码时 `state_indices` 未 16 字节对齐导致的 TVM 报错；以及 Hy4Flash 奇数行分块导致 MQA logits 非 8 字节对齐引发的崩溃。
  - **Intel XPU 配置修复 (#70598)**：修复 Qwen3.5-27B/35B-A3B GPTQ-Int4 在 Intel Arc Pro B70 上的启动失败问题，降低 KV cache 显存压力。

- **文档更新 (Doc)**
  - **投机采样文档补充 (#70590)**：补充说明在投机采样下，有状态的 Model Runner V2 自定义 logits 处理器如何保持正确性。

### 🚀 Release 动态
- 本期动态内**无新版本发布**。

---

## 🐛 Issues

### #70591 — [[Bug] DeepSeek-V4-Flash-Vision-Exp hangs at vision encoder cache profiling on 2x GB10 (sm_121) TP=2](https://github.com/vllm-project/vllm/issues/70591)
- **作者**: superniker  **时间**: 2026-11-29 13:48 CST
- **标签**: deepseek, quantization
- **摘要**: ### Describe the bug  Serving `deepseek-ai/DeepSeek-V4-Flash-Vision-Exp` on vLLM **v0.31.0** (aarch64) with TP=2 across two GB10 nodes hangs during engine initialization, after the weights load and the KV cache is allocated. The engine never reaches `Application startup complete`; it repeats the sha…

## 🔀 Pull Requests

### #70598 — [[Recipes][XPU] Fix Qwen3.5 GPTQ-Int4 serving configurations on Intel Arc Pro B70](https://github.com/vllm-project/vllm/pull/70598)
- **作者**: louie-tsai  **时间**: 2026-11-29 15:50 CST
- **标签**: intel-gpu, qwen, recipe
- **摘要**: ## Overview  Fix Qwen3.5-27B and Qwen3.5-35B-A3B GPTQ-Int4 recipe startup failures identified during XPU weekly validation on Intel Arc Pro B70.  ## Claims  - Reduce GPU memory pressure during KV cache initialization for Qwen3.5-27B-GPTQ-Int4. - Address the Mamba cache capacity limitation for Qwen3.…

### #70597 — [[Bugfix][CUDAGraph] Stage dummy R-SWA prefix lengths during full graph capture](https://github.com/vllm-project/vllm/pull/70597)
- **作者**: Ronnie-Rui  **时间**: 2026-11-29 15:07 CST
- **标签**: bug, ci/build, nvidia, mrv2
- **摘要**: ## Overview  Fix silent R-SWA attention mask loss during full CUDA graph replay by staging zero-filled dummy `rswa_prefix_lens` in `DefaultModelState.prepare_attn` when capturing graphs for models with `rswa_window` configured.  Related: #46564, #47102, #64016.  ## Claims  - Fixes silent R-SWA mask …

### #70596 — [[Bugfix][Model] Keep Gemma 4 KV sharing on one pipeline stage](https://github.com/vllm-project/vllm/pull/70596)
- **作者**: biuxs  **时间**: 2026-11-29 15:00 CST
- **标签**: bug, documentation
- **摘要**: ## Overview  Keep Gemma 4 KV readers and their source layers together when vLLM chooses a pipeline partition. Gemma 4 E2B starts at PP=2 with the default configuration. [Test coverage RFC #66290](https://github.com/vllm-project/vllm/issues/66290)  ## Claims  - Gemma 4 E2B uses `[13, 22]` at PP=2, wh…

### #70595 — [[Perf][DeepSeek-V4.1] Shard large prefill mHC boundaries on Hopper TP8 with EP](https://github.com/vllm-project/vllm/pull/70595)
- **作者**: positive666  **时间**: 2026-11-29 14:48 CST
- **标签**: documentation, deepseek
- **摘要**: ## Overview  Distribute the target model's four-stream mHC residual computation by token row across eight TP ranks. Use reduce-scatter on eligible attention and expert outputs, then gather normalized inputs for subsequent layers. Engram, bounded replay, and DSpark consumers receive their original fu…

### #70594 — [[Bugfix] Fix E8M0 scale exponent overflow/underflow in mxfp4_mla reader](https://github.com/vllm-project/vllm/pull/70594)
- **作者**: omar7550  **时间**: 2026-11-29 14:44 CST
- **标签**: bug
- **摘要**: ## Summary  Fixes IEEE-754 exponent/sign-bit corruption in `vllm/v1/attention/ops/mxfp4_mla/read.py` (`_apply_e8m0_scale`, shared by both `unpack_mxfp4_tile` and `unpack_mxfp4_tile_hw`).  Previously, `_apply_e8m0_scale` applied the E8M0 scale via raw 32-bit integer addition on the fp32 bit represent…

### #70593 — [[Feature][RL] Propagate boot-time loaded weight_version from ModelLoader to EngineCore](https://github.com/vllm-project/vllm/pull/70593)
- **作者**: aoshen02  **时间**: 2026-11-29 14:19 CST
- **摘要**: ## Summary  Part of RFC #69590 (RL Fault Tolerance).  When a vLLM replica boots using a P2P / dynamic model loader (such as ModelExpress `--load-format mx` with `DesiredVersionP2P`) that pulls an already-updated policy checkpoint (e.g. `v2`) directly at startup, `EngineCore.weight_version` remained …

### #70592 — [[Refactor][KV Connector] Share Mooncake Store KV buffer registration](https://github.com/vllm-project/vllm/pull/70592)
- **作者**: LCAIZJ  **时间**: 2026-11-29 13:50 CST
- **标签**: documentation, kv-connector, mooncake
- **摘要**: ## Overview  Share Mooncake Store's KV buffer registration logic between the regular and HiSparse paths while preserving their existing transferred bytes and cache keys. Registration failures now stop regular-path worker initialization before transfer threads start, matching the existing HiSparse be…

### #70590 — [[Doc][Spec Decode] Document stateful custom logits processors under speculative decoding](https://github.com/vllm-project/vllm/pull/70590)
- **作者**: spped2000  **时间**: 2026-11-29 13:47 CST
- **标签**: documentation, ci/build, mrv2
- **摘要**: ## Overview  Documents how a stateful Model Runner V2 custom logits processor stays correct under speculative decoding, aligns the `LogitsProcessor` / `LogitsContext` docstrings with that behaviour, and adds an example and a GPU unit test. The guide covered speculative decoding in one sentence, and …

### #70589 — [[Bugfix][Mamba][KDA] Ensure 16-byte aligned contiguous state_indices for FlashInfer KDA decode](https://github.com/vllm-project/vllm/pull/70589)
- **作者**: pood1e  **时间**: 2026-11-29 13:42 CST
- **标签**: bug, nvidia, kimi
- **摘要**: ## Overview  Ensures per-group `aligned_state_indices` slices and KDA `state_indices` inputs passed to FlashInfer's CuTe-DSL KDA decode/prefill kernels are contiguous and 16-byte aligned, preventing TVM-FFI misalignment and contiguity crashes.  ## Claims  - Pads dim-1 storage of `MambaSpecDecodeGPUC…

### #70588 — [[Bugfix][Hy4Flash] Keep chunked IndexPool MQA logits inputs 8-byte aligned](https://github.com/vllm-project/vllm/pull/70588)
- **作者**: pood1e  **时间**: 2026-11-29 13:42 CST
- **标签**: bug
- **摘要**: ## Overview  Fixes an 8-byte pointer alignment crash in `FlashCompressedIndexer.forward` (`vllm/models/hy_v4_flash/nvidia/compressed_indexer.py`) when chunked IndexPool MQA scoring hits an odd row chunk size at long context lengths (e.g. >=64K / >=128K).  ## Claims  - Rounds `chunk = self.logits_bud…
