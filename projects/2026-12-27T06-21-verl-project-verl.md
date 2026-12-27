# verl-project/verl — 动态追踪

> 生成时间: 2026-12-27 14:21 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl** 近期动态的中文摘要：

### 🛠 Pull Requests (PR)
近期仓库主要集中于**漏洞修复、性能优化及新特性引入**：

**重要新特性与优化**
* **vLLM 检查点引擎增强** (#9560)：引入了直接由服务器驱动的 `ShardedP2PCheckpointEngine`，支持在无 CEWorker 或 ServerAdapter 的情况下为 vLLM 提供服务。
* **Megatron 显存优化** (#9556)：减少了非融合 Megatron teacher top-k 前向 KL 蒸馏时的词汇表工作内存，有效降低了峰值显存占用，避免 OOM（内存溢出）问题。

**核心 Bug 修复**
* **Ascend 权重传输清理** (#9561)：修复了在 Ascend 端由于瞬时 `npu-smi` 错误导致的冗余 IPC 检查，避免接收方已消耗权重后更新意外中止。
* **奖励路由参数丢失** (#9559)：修复了 `NaiveRouter` 丢弃 HTTP query 字符串的问题，现在能正确转发重复和空的 query 参数。
* **Hermes JSON 解析** (#9558)：修复了 Hermes 调用的 JSON 参数中包含字面结束标签时被错误处理的问题。
* **分词器与模板** (#9555)：修复了应用 `custom_chat_template` 时的三个缺陷，特别是在 `load_tokenizer=False` 时的保护逻辑。
* **LoRA 与模型合并**：
  * (#9554) 修复导出 LoRA 适配器时静默写入 `lora_alpha: 0` 的问题，现在强制要求该参数为正数。
  * (#9553) 修复 `legacy_model_merger` 中非 DTensor 条目合并出错的问题，改用正确的 `merge_non_dtensor_shards`。
* **DeepSeek MoE 拆分** (#9552)：修复了 `veomni` 脚本中解析 DeepSeek 检查点专家数量 (`n_routed_experts`) 失败的问题。

**测试增强**
* **多模态工具测试** (#9557)：加强了 `test_multimodal_tool_agent` 测试用例，验证图像 tokens 和 loss masking，并优化了计数器逻辑。

### ⚠️ Issue
未提供近期的 Issue 记录。

### 🚀 Release
未提供近期的 Release 记录。

---

## 🔀 Pull Requests

### #9561 — [[vllm, rollout] fix: avoid redundant IPC checks during weight transfer cleanup on Ascend](https://github.com/verl-project/verl/pull/9561)
- **作者**: LZC-BELIEVER  **时间**: 2026-12-27 12:16 CST
- **摘要**: ### What does this PR do?  This fixes a failure in vLLM bucketed weight transfer where a transient `npu-smi` error can abort an update after the receiver has already consumed the weights.  The [rollout adapter](https://github.com/verl-project/verl/blob/8cbf2fe24c5eaf359170a88ca4c6ef715411b9d3/verl/w…

### #9560 — [[ckpt, rollout, vllm] feat: direct server-driven ShardedP2PCheckpointEngine for vLLM without CEWorker or ServerAdapter](https://github.com/verl-project/verl/pull/9560)
- **作者**: jianjunzhong  **时间**: 2026-12-27 11:40 CST
- **摘要**: > **Stacked Draft PR — Depends on #9546.** > Because GitHub cross-fork PRs must target `verl-project/verl:main`, the PR diff currently includes #9546. > To review **only this PR's changes** (`pr2..pr3`), see the fork compare view: > https://github.com/jianjunzhong/verl/compare/direct-sharded-p2p/pr2…

### #9559 — [[reward] fix: forward repeated and blank query parameters in NaiveRouter](https://github.com/verl-project/verl/pull/9559)
- **作者**: thulxl  **时间**: 2026-12-27 11:28 CST
- **摘要**: ### What does this PR do?  NaiveRouter forwards the HTTP method, body and headers but drops the query string. For example, a GET to `/score?tag=a&empty=&tag=b` reaches the worker as `/score`. Pass Starlette's ordered query pairs to aiohttp on every attempt. This preserves decoded values, including d…

### #9558 — [[tool] fix: preserve literal closing tags in Hermes JSON arguments](https://github.com/verl-project/verl/pull/9558)
- **作者**: thulxl  **时间**: 2026-12-27 11:16 CST
- **摘要**: ### What does this PR do?  A valid Hermes call can contain a literal closing tag in its JSON arguments. For example, a search tool might look up the tag itself.  ```text <tool_call>{"name":"search","arguments":{"q":"</tool_call>"}}</tool_call> ```  The previous matcher stopped inside the quoted stri…

### #9557 — [[ci, rollout] test: verify image tokens and loss masking in multimodal tool turns](https://github.com/verl-project/verl/pull/9557)
- **作者**: NaCr05  **时间**: 2026-12-27 10:26 CST
- **摘要**: ### What does this PR do?  Strengthen `test_multimodal_tool_agent`. Its final counter starts at zero, only increments, and accepts every possible count. A decoded answer containing the word “image” also increments it. Both behaviors can hide a missing tool observation in one sample of a batch.  Chec…

### #9556 — [[megatron, perf] fix: reduce vocabulary workspace for top-k distillation](https://github.com/verl-project/verl/pull/9556)
- **作者**: FrogEye22  **时间**: 2026-12-27 08:08 CST
- **摘要**: ### What does this PR do?  Reduce peak memory in the non-fused Megatron teacher top-k forward KL used by on-policy distillation. In the failure reported in #6810, the student runs out of memory in vocabulary-parallel normalization. With 73,728 packed rows and TP4, one FP32 shard of a 151,936-token v…

### #9555 — [[cfg, model] fix: apply custom_chat_template to tokenizer and guard load_tokenizer=False](https://github.com/verl-project/verl/pull/9555)
- **作者**: LinQi0777  **时间**: 2026-12-27 02:44 CST
- **摘要**: ### What does this PR do?  Fixes three gaps when applying `custom_chat_template` in `HFModelConfig.__post_init__` (`verl/workers/config/model.py:279-285`):  - When `load_tokenizer=False`, both `self.processor` and `self.tokenizer` are `None`, so setting `custom_chat_template` crashes with `Attribute…

### #9554 — [fix(merger): require positive --lora_alpha when exporting LoRA adapters in legacy_model_merger](https://github.com/verl-project/verl/pull/9554)
- **作者**: Moliptly  **时间**: 2026-12-27 02:12 CST
- **摘要**: Fixes #9536  ## Summary  Stop silently writing `"lora_alpha": 0` into `adapter_config.json` in `scripts/legacy_model_merger.py` (`BaseModelMerger.save_lora_adapter`), which caused exported PEFT LoRA adapters to be no-ops (`lora_alpha / r == 0`):  - Added `lora_alpha: Optional[int] = None` to `ModelM…

### #9553 — [fix(merger): use merge_non_dtensor_shards for replicated non-DTensor entries in legacy_model_merger](https://github.com/verl-project/verl/pull/9553)
- **作者**: Moliptly  **时间**: 2026-12-27 02:09 CST
- **摘要**: Fixes #9539  ## Summary  Use `merge_non_dtensor_shards` from `verl.model_merger.fsdp_model_merger` in `FSDPModelMerger._load_and_merge_state_dicts` (`scripts/legacy_model_merger.py`) instead of `torch.cat(state_dict[key], dim=0)` for non-DTensor entries.  ### Root Cause FSDP only wraps sharded param…

### #9552 — [fix(veomni): resolve n_routed_experts in moe_split.py for DeepSeek checkpoints](https://github.com/verl-project/verl/pull/9552)
- **作者**: Moliptly  **时间**: 2026-12-27 02:04 CST
- **摘要**: Fixes #9531  ## Summary  Resolve the expert count in `scripts/veomni/moe_split.py` from either `config.num_experts` or `config.n_routed_experts` (matching `scripts/veomni/moe_merge.py`), raising `RuntimeError("could not find how many experts to assign")` if neither is present. Also resolves `num_exp…
