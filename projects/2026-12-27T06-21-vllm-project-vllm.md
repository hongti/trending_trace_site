# vllm-project/vllm — 动态追踪

> 生成时间: 2026-12-27 14:21 CST

## AI 总结

以下是 **vllm-project/vllm** 仓库近期动态的中文摘要：

### 🐛 Issue
- **MoE 后端激活函数被硬编码导致报错 (#78212)**
  在使用 `model_impl="transformers"` 运行 `google/gemma-4-26B-A4B-it` 模型时，MoE 后端被硬编码为 `activation="silu"`，导致模型原生的 `gelu_pytorch_tanh` 激活函数被静默忽略，可能引发计算错误。

### 🔧 Pull Requests (PR)
**模型与性能优化**
- **DiffusionGemma 性能提升 (#78211)**：针对 `google/diffusiongemma-26B-A4B-it` 模型，通过 TP（张量并行）分片去噪采样器并分块软嵌入，避免了去噪步骤中全词表的 `all-gather` 操作，大幅降低通信开销。
- **DeepSeek-V4.1 ROCm 性能优化 (#78205)**：为 ROCm 平台上的 DeepSeek-V4.1-Flash PD 预填充实例引入 EPLB 专家放置计划，优化了默认线性放置策略在智能体编程等场景下的性能表现。

**Bug 修复**
- **前端非 ASCII 字符转义修复 (#78213)**：修复了 Python 前端在非流式 `gpt-oss` 工具调用中，将非 ASCII 参数（如泰文等）错误转义为 `\uXXXX` 的问题。
- **DeepSeek-V4 辅助隐藏状态收集修复 (#78215)**：修复了 `DeepseekV4Model` 在 PP rank 0 下未能正确收集 layer 0 辅助隐藏状态的问题。
- **Dory 模型批处理不变性修复 (#78208)**：修复了 Dory 4B BF16 在 eager 模式下因前缀缓存或大批次导致贪心解码 token 和 top-5 logprobs 结果改变的问题。
- **注意力状态合并逻辑修复 (#78207)**：修复了 CUDA 和 Triton 后端在合并注意力状态时，因 NaN 操作数导致非空分区被误判为空分区的逻辑漏洞。
- **Triton 归一化溢出修复 (#78206)**：修复了 4 个融合 Triton 归一化路径中因 FP32 平方和溢出，导致有限输入返回零值的问题。
- **Mooncake 连接器相关修复 (#78210, #78209)**：增加了 Mooncake KV 在布局交换期间的兼容性校验，并引入了按 Worker 报告和校验 Mooncake 配置的机制。

**CI 流水线**
- **XPU Mamba 预防性卸载覆盖 (#78214)**：在 Intel XPU CI 作业中增加了对 Mamba 模型 `on_preemption` 存储触发器的测试覆盖。

### 🚀 Release
- 本轮动态中暂无新的 Release 版本发布。

---

## 🐛 Issues

### #78212 — [[Bug]: `model_impl="transformers"` MoE backend hardcodes `activation="silu"`, silently ignoring `gelu_pytorch_tanh` on `google/gemma-4-26B-A4B-it`](https://github.com/vllm-project/vllm/issues/78212)
- **作者**: Dogson-Two  **时间**: 2026-12-27 13:59 CST
- **摘要**: ## Summary  When running `google/gemma-4-26B-A4B-it` (whose `text_config.hidden_activation` is `"gelu_pytorch_tanh"`) through vLLM's Transformers modeling backend (`model_impl="transformers"`), `vllm/model_executor/models/transformers/moe.py` hardcodes `activation = "silu"` for all non-GPT-OSS archi…

## 🔀 Pull Requests

### #78215 — [[Bugfix][Model] Collect layer 0 aux hidden state in DeepseekV4Model](https://github.com/vllm-project/vllm/pull/78215)
- **作者**: dophuongbich921-design  **时间**: 2026-12-27 14:20 CST
- **摘要**: ### Motivation  `configure_hidden_state_layers` accepts layer `0` (input embeddings before decoder layer 0), and `EagleModelMixin.aux_hidden_state_slot_keys` counts layer `0` on PP rank 0. However, `DeepseekV4Model.forward` only checks `idx + 1 in self.aux_hidden_state_layers` inside the decoder lay…

### #78214 — [[CI][XPU] Cover Mamba preemption offloading](https://github.com/vllm-project/vllm/pull/78214)
- **作者**: chaojun-zhang  **时间**: 2026-12-27 14:18 CST
- **标签**: intel-gpu, ci/build, kv-connector
- **摘要**: ### Motivation  `#75456` enables `store_trigger="on_preemption"` for hybrid Mamba models. The scheduler and Mamba-boundary tests are platform-agnostic, but the Intel XPU CI job did not run the `offloading_connector/` suite. Three tests that exercise the real asynchronous store, flush fence and reloa…

### #78213 — [[Bugfix][Frontend] Stop escaping non-ASCII text in gpt-oss tool call arguments](https://github.com/vllm-project/vllm/pull/78213)
- **作者**: modellismz  **时间**: 2026-12-27 14:14 CST
- **标签**: bug, frontend, tool-calling, gpt-oss
- **摘要**: ### Motivation  On the Python frontend, a non-streaming gpt-oss tool call returns non-ASCII arguments as `\uXXXX` escapes:  ```text model wrote:   {"city":"กรุงเทพมหานคร"} vLLM returns:  {"city": "\u0e01\u0e23\u0e38\u0e07\u0e40\u0e17\u0e1e\u0e21\u0e2b\u0e32\u0e19\u0e04\u0e23"} ```  **Root cause:** `…

### #78211 — [[Perf][DiffusionGemma] Shard denoise sampler and chunk soft-embedding over TP](https://github.com/vllm-project/vllm/pull/78211)
- **作者**: Wisley1998  **时间**: 2026-12-27 13:55 CST
- **摘要**: ### Motivation  On `google/diffusiongemma-26B-A4B-it` (`vocab=262144`, `canvas_length=256`, 48 denoise steps/canvas), every denoising step all-gathers full-vocabulary logits across TP ranks, materializes fp32 soft-capped logits and full-vocabulary bf16 probabilities, and discards `1 - 1/TP` of the p…

### #78210 — [[Bugfix][KV Connector] Validate Mooncake KV compatibility during layout exchange](https://github.com/vllm-project/vllm/pull/78210)
- **作者**: yiz-liu  **时间**: 2026-12-27 13:53 CST
- **标签**: bug, documentation, kv-connector, mooncake, nixl
- **摘要**: Building on @amit70's repro in #75092 and the shared revision helper proposed in #75081, this checks what decode needs during Mooncake's layout exchange. Push, pull and layerwise transfers compare model identity and effective KV dtypes, and check the drafter only when decode consumes projected KV. R…

### #78209 — [[MooncakeConnector][Config] Report and validate Mooncake settings per worker](https://github.com/vllm-project/vllm/pull/78209)
- **作者**: zhou-yuhan  **时间**: 2026-12-27 13:49 CST
- **标签**: documentation, kv-connector, mooncake
- **摘要**: ### Motivation  As Milesone 2 is landed in Mooncake (https://github.com/kvcache-ai/Mooncake/pull/6780, https://github.com/kvcache-ai/Mooncake/pull/6837, https://github.com/kvcache-ai/Mooncake/pull/6897), providing `get_config_report()` API to report what happens inside Mooncake during TENT configura…

### #78208 — [[Bugfix][Model] Make Dory justnorm batch invariant](https://github.com/vllm-project/vllm/pull/78208)
- **作者**: ElementQi  **时间**: 2026-12-27 13:48 CST
- **标签**: bug, batch-invariance
- **摘要**: ### Motivation  With `VLLM_BATCH_INVARIANT=1` in eager mode, Dory 4B BF16 can change greedy tokens and top-5 logprobs when a prompt hits the prefix cache or runs in a larger batch. This happens with the checkpoint’s default two loops and separate KV caches (`per_loop`).  Dory’s `justnorm` sums squar…

### #78207 — [[Bugfix][Attention] merge_attn_states: decide empty partitions per side](https://github.com/vllm-project/vllm/pull/78207)
- **作者**: codeBunny2022  **时间**: 2026-12-27 13:43 CST
- **标签**: bug
- **摘要**: CUDA and Triton derived "both partitions empty" from max(prefix_lse, suffix_lse), which drops a NaN operand, so a NaN LSE paired with an empty one was silently read as empty. CUDA also emitted the prefix payload there instead of zeros. Test each side instead, and have CUDA store a zeroed pack. The t…

### #78206 — [[Bugfix][Kernel] Avoid FP32/BF16 overflow in fused Triton norms](https://github.com/vllm-project/vllm/pull/78206)
- **作者**: KeBbboy  **时间**: 2026-12-27 13:37 CST
- **标签**: bug, ci/build
- **摘要**: # [Bugfix][Kernel] Avoid FP32/BF16 overflow in fused Triton norms  ### Motivation  Four fused Triton normalization paths can return zeros for finite inputs. Their FP32 sum of squares overflows before division by the row width, so reciprocal square root returns zero. This affects FP32 input in the Er…

### #78205 — [[ROCm][Perf][DSv4.1] EPLB expert placement plans for DeepSeek-V4.1-Flash PD prefill instances](https://github.com/vllm-project/vllm/pull/78205)
- **作者**: whx-sjtu  **时间**: 2026-12-27 13:28 CST
- **标签**: documentation, rocm, deepseek, kv-connector
- **摘要**: ### Motivation  The prefill instances of a disaggregated DeepSeek-V4.1-Flash deployment run their MoE layers with the default linear placement (experts `r * 384 / EP` .. on rank `r`). On agentic-coding traffic the prefill expert load is skewed: per layer, the busiest of 4 ranks gets 1.28x the mean l…
