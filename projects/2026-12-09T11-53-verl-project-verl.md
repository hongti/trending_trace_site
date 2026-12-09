# verl-project/verl — 动态追踪

> 生成时间: 2026-12-09 19:53 CST

## AI 总结

以下是 **verl-project/verl** 仓库近期动态的中文摘要：

### 🐛 Issue (问题)
- **#9144 FSDP2 初始化在嵌套 Embedding 和 meta tensors 上启用 hub kernels 时失败**
  当解码器包含自身的 embedding 且 Transformers 自动启用 hub kernels 时，FSDP2 初始化会在两处独立发生失败。
- **#9138 多模态 `mm_processor_kwargs` 中的嵌套 `size` 参数以 DictConfig 类型传递给 Transformers**
  在使用浅拷贝传递参数时，类似 Qwen 的 `size` 字典会被保留为 OmegaConf 的 `DictConfig` 对象，导致 Transformers 5.12.1 报错。

### 🔧 Pull Request (拉取请求)
**Bug 修复**
- **#9145 修复 FSDP2 嵌套包裹目标和 meta-init hub 内核化问题**：解决了 Issue #9144，避免对父节点和子节点重复分片导致的 DTensor 重新分片问题。
- **#9147 修复导出时 HF FP32 参数被破坏的问题**：在使用 FSDP checkpoint writer 导出 BF16/FP16 权重时，保留原本必须保持 FP32 的参数（如 Embedding 和 Router 的值），防止其被不可逆地舍入。
- **#9146 修复 Ascend 910 Triton 融合线性交叉熵内核的 UB 溢出和同步锁问题**：避免 192 KB UB 内存溢出及跨核 `sync_block_lock` 串行化。
- **#9141 & #9139 修复多模态处理器参数传递为 DictConfig 的问题**：将 `mm_processor_kwargs` 中的嵌套参数（如 `size` 字典）转换为普通容器，解决由于浅拷贝导致 Transformers 无法解析的问题（对应 Issue #9138）。
- **#9143 修复 GSM8K 答案评分问题**：修正了类似 `#### 1e3` 这类带有科学计数法的回答被错误识别并给予满分的问题。

**新特性**
- **#9140 引入统一的 `ShardedP2PCheckpointEngine`**：基于可插拔的 L0 P2PEngine 实现统一检查点引擎，支持 Ascend A3 硬件的端到端验证。
- **#9136 为 vLLM 添加可选的 PD 解码选择器集成**：在多 PD rollout 中引入 Ascend 解码选择器，通过配置路径为每个 prefill 服务器提供路由配置。

**测试与杂项**
- **#9142**：测试 Ascend karc CI runner。
- **#9137**：为 `DeepSeek-V4ToolParser` 补充 CPU 端的测试覆盖率，验证字符串解析及 JSON 降级处理逻辑。

### 🚀 Release (发布)
*近期暂无新版 Release 发布。*

---

## 🐛 Issues

### #9144 — [[Bug] FSDP2 initialization fails with nested embeddings and automatic hub kernels on meta tensors](https://github.com/verl-project/verl/issues/9144)
- **作者**: zhangdw156  **时间**: 2026-12-09 17:45 CST
- **摘要**: ### Description  FSDP2 initialization can fail in two independent places when a decoder contains its own embedding and the installed Transformers release automatically enables hub kernels. These were encountered in a downstream Qwen4-MoE SFT setup. The proposed fixes are framework-level; model-speci…

### #9138 — [[rollout] Nested size in mm_processor_kwargs reaches Transformers as DictConfig](https://github.com/verl-project/verl/issues/9138)
- **作者**: archted  **时间**: 2026-12-09 15:51 CST
- **摘要**: ### System Info  - verl main: `16b9826e7b43bb1fad86ab958ff0d1ee1c387ee1` - Linux aarch64, Python 3.12.16, PyTorch 2.15.0+cpu - Transformers 5.12.1, OmegaConf 2.3.1 - Qwen/Qwen3.5-9B processor and a synthetic RGB image  ### Reproduction  A configuration can set the image processor's pixel budget usin…

## 🔀 Pull Requests

### #9147 — [[fsdp, ckpt] fix: preserve HF FP32 parameters during export](https://github.com/verl-project/verl/pull/9147)
- **作者**: hai-meh-cs  **时间**: 2026-12-09 18:10 CST
- **摘要**: ### What does this PR do?  Preserve Hugging Face's FP32-only parameters when the FSDP checkpoint writer exports BF16/FP16 weights. Previously, Ergo's embedding and router values were rounded irreversibly. Respect the installed Transformers dtype plan, including PEFT names, tied aliases and flattened…

### #9146 — [[training_utils, hardware] fix: avoid Ascend 910 UB overflow and sync lock in Triton linear cross-entropy](https://github.com/verl-project/verl/pull/9146)
- **作者**: wuxibin89  **时间**: 2026-12-09 17:48 CST
- **摘要**: ### What does this PR do?  Fixes Ascend 910 (192 KB UB) Unified Buffer (UB) overflow and cross-core `sync_block_lock` serialization in the Ascend Triton fused linear cross-entropy kernels (`verl/workers/kernel/linear_cross_entropy/triton/lce_asc.py`), which regressed on Ascend 910 after #9106 (valid…

### #9145 — [[fsdp] fix: avoid nested wrap targets and meta-init hub kernelization](https://github.com/verl-project/verl/pull/9145)
- **作者**: zhangdw156  **时间**: 2026-12-09 17:46 CST
- **摘要**: ### What does this PR do?  Fixes #9144.  FSDP2 currently selects both a decoder (or PEFT embedding wrapper) and its matching descendants, then shards the parent before the child. This can re-shard DTensor parameters and fail with overlapping device meshes. Select only the outermost matching modules …

### #9143 — [[reward, data] fix: score complete GSM8K decimal answers](https://github.com/verl-project/verl/pull/9143)
- **作者**: frankliee  **时间**: 2026-12-09 17:27 CST
- **摘要**: ### What does this PR do?  A model response of `#### 1e3` can receive full credit for two different wrong answers. Strict scoring reads the leading `1`, while flexible scoring reads the exponent `3`. Both give zero reward for the correct answer, `1000`. The GSM8K preprocessing scripts can also store…

### #9142 — [[ci] chore: test Ascend karc runner](https://github.com/verl-project/verl/pull/9142)
- **作者**: lxb007981  **时间**: 2026-12-09 17:25 CST
- **摘要**: ### What does this PR do?  test Ascend karc runner  ### Checklist Before Starting  - [x] Search for similar PRs. Paste at least one query link here: ... - [x] Format the PR title as `[{modules}] {type}: {description}` (This will be checked by the CI)   - `{modules}` include `fsdp`, `megatron`, `veom…

### #9141 — [[rollout] fix: convert nested multimodal processor kwargs to plain containers](https://github.com/verl-project/verl/pull/9141)
- **作者**: archted  **时间**: 2026-12-09 17:22 CST
- **摘要**: ### What does this PR do?  `data.mm_processor_kwargs` can contain nested processor arguments such as Qwen's `size` dictionary. A shallow copy leaves `size` as a `DictConfig`. Transformers 5.12.1 then rejects it with `Field 'size' expected a dict, got DictConfig` during multimodal prompt construction…

### #9140 — [[ckpt, hardware] feat: unified ShardedP2PCheckpointEngine over pluggable L0 P2PEngine](https://github.com/verl-project/verl/pull/9140)
- **作者**: jianjunzhong  **时间**: 2026-12-09 17:10 CST
- **摘要**: ### What does this PR do?  > **Note:** Opened as Draft stacked on `PR1` ([#8940](https://github.com/verl-project/verl/pull/8940), `feat/p2p-rdma-capability`) for E2E and Ascend A3 hardware validation per RFC [#8919](https://github.com/verl-project/verl/issues/8919). Only the top commit (`feat: unifi…

### #9139 — [[rollout] fix: normalize nested mm_processor_kwargs to plain containers](https://github.com/verl-project/verl/pull/9139)
- **作者**: four1er  **时间**: 2026-12-09 16:48 CST
- **摘要**: Fixes #9138  ### What does this PR do?  `build_multimodal_processor_inputs` previously did a shallow `dict(mm_processor_kwargs or {})` copy, so a nested mapping such as `mm_processor_kwargs.size` stayed an OmegaConf `DictConfig` and Transformers processors that validate `size` as a plain `dict` rais…

### #9137 — [[tool] test: add CPU coverage for the DeepSeek-V4 tool parser](https://github.com/verl-project/verl/pull/9137)
- **作者**: Salieri2077  **时间**: 2026-12-09 15:48 CST
- **摘要**: ### What does this PR do?  Adds CPU-only tests for `DeepSeekV4ToolParser`, which had no coverage: `string="true"` keeps text verbatim, `string="false"` JSON-decodes, invalid JSON falls back to the raw value, multiple invokes, reasoning and turn-token stripping, and padding removal. It also guards `G…

### #9136 — [[rollout, vllm] feat: add optional PD decode selector integration](https://github.com/verl-project/verl/pull/9136)
- **作者**: Mengyuyang  **时间**: 2026-12-09 13:53 CST
- **摘要**: ### What does this PR do?  Add an optional Ascend decode selector to the multi-PD rollout introduced in #8686. When `rollout.custom.pd_router_config_path` is set, each prefill server uses the configured router to reserve a decode peer and release the reservation when the call ends. The default path …
