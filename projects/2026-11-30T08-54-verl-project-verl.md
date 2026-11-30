# verl-project/verl — 动态追踪

> 生成时间: 2026-11-30 16:54 CST

## AI 总结

以下是 **verl-project/verl** 仓库近期动态的中文摘要：

### 🐛 Issue 动态
近期收到 2 个 Bug 报告，均与多轮工具调用相关：
*   **#8921**: `ToolAgentLoop` 在生成空响应时，错误地将整个 prompt 复制到了 `response_ids` 中。
*   **#8920**: `HermesToolParser` 对字符串类型的工具参数进行了双重编码，且 `_call_tool` 方法未校验参数是否为字典类型。

---

### 🚀 Pull Request 动态
近期共有 9 个 PR 合入，涵盖新特性、重要架构变更及多项 Bug 修复：

**✨ 新特性与重要变更**
*   **#8926 [BREAKING]**: 默认启用硬件感知的融合内核，并新增 `auto` 线性交叉熵后端，可自动在 NVIDIA GPU 和 Ascend 等硬件上选择最佳实现（如 TileLang / Triton）。
*   **#8928**: 为同步 DAPO 算法引入可选的“基于赤字的补充”策略，以更精准地分发提示词数量。
*   **#8924**: 在训练器的 log-probs 计算中保留 vLLM 的采样掩码，修复了因 `top_k` / `top_p` / `min_p` 截断导致概率归一化不正确的问题。

**🛠️ Bug 修复**
*   **#8923 & #8922**: 针对上述 Issue #8921 和 #8920 进行修复，避免空响应时复制 prompt，修复参数双重编码问题，并拒绝非字典类型的工具参数。
*   **#8917**: 修复 `DeepSeekVL2ContinuousTokenBuilder` 中因前缀渲染差异导致的 Token 切片越界错误，并确保工具消息被正确保留。
*   **#8916**: 修复 `TRTLLMHttpServer.generate` 中无条件覆盖调用者传入的 `stop_token_ids` 和 `max_tokens` 的问题。
*   **#8927**: 恢复分桶式 MTP（Multi-Token Prediction）完整性守卫机制及 Ascend MoE 权重重载逻辑，防止权重未同步导致的错误。

**🧪 CI 与测试**
*   **#8929**: 修复 Ascend 硬件环境下 HCCL 诊断日志的路径上传问题。
*   **#8925**: 为 SFT 端到端流水线增加只读的宿主机与 GPU 身份诊断输出。

---

### 📦 Release 动态
*   近期无新版本发布。

---

## 🐛 Issues

### #8921 — [[Bug] ToolAgentLoop duplicates entire prompt into response_ids when generation produces an empty response](https://github.com/verl-project/verl/issues/8921)
- **作者**: yuyz-cyber  **时间**: 2026-11-30 11:32 CST
- **摘要**: ### System Info  - verl: `main` (`1b0ab73`) - Python: 3.12  ### Information  - [x] The official example scripts - [x] My own modified scripts  ### Tasks  - [x] My own task or dataset (multi-turn tool-calling RL rollout via `ToolAgentLoop`)  ### Reproduction  In `verl/experimental/agent_loop/tool_age…

### #8920 — [[Bug] HermesToolParser double-encodes string arguments and ToolAgentLoop._call_tool does not validate dict tool_args](https://github.com/verl-project/verl/issues/8920)
- **作者**: yuyz-cyber  **时间**: 2026-11-30 11:32 CST
- **摘要**: ### System Info  - verl: `main` (`1b0ab73`) - Python: 3.12  ### Information  - [x] The official example scripts - [x] My own modified scripts  ### Tasks  - [x] My own task or dataset (multi-turn tool-calling agent rollout via `ToolAgentLoop` + `HermesToolParser`)  ### Reproduction  1. **`HermesToolP…

## 🔀 Pull Requests

### #8929 — [[ci, hardware] fix: upload Ascend HCCL diagnostics from a known path](https://github.com/verl-project/verl/pull/8929)
- **作者**: lxb007981  **时间**: 2026-11-30 16:42 CST
- **摘要**: ### What does this PR do?  Have both Ascend E2E jobs look for the retained bundle after a non-cancelled failure. Use the run, attempt, and job IDs to locate it without relying on HCCL_DIAGNOSTIC_DIR from the failed step.  Log the signature match and retained path, and warn when the upload finds no b…

### #8928 — [[trainer] feat: add optional deficit-based refill for synchronous DAPO](https://github.com/verl-project/verl/pull/8928)
- **作者**: Li-Jicheng  **时间**: 2026-11-30 16:34 CST
- **摘要**: ### What does this PR do?  Add an opt-in refill policy for synchronous DAPO. Set `algorithm.filter_groups.sync_refill_policy=deficit` to dispatch only the number of prompts still needed after counting sampleable and in-flight groups. For example, with a target of 8 groups, 3 ready and 4 in flight, d…

### #8927 — [[vllm, hardware] fix: restore the bucketed MTP guard and Ascend MoE weight reload](https://github.com/verl-project/verl/pull/8927)
- **作者**: lxb007981  **时间**: 2026-11-30 15:43 CST
- **摘要**: Restore the pre-#8780 MTP completeness guard during bucketed base-weight sync on GPU and NPU when vLLM provides it. A target-only bucket can reach the drafter before its MTP weights arrive. This also applies to the initial LoRA base sync.  On Ascend, expose checkpoint-shaped views of the unquantized…

### #8926 — [[BREAKING][cfg, hardware, training_utils] feat: enable hardware-aware fused kernels by default](https://github.com/verl-project/verl/pull/8926)
- **作者**: wuxibin89  **时间**: 2026-11-30 13:05 CST
- **摘要**: ### What does this PR do?  This breaking change enables `use_fused_kernels` by default and adds an `auto` fused linear cross-entropy backend that selects TileLang on NVIDIA GPUs and Ascend 950, and Triton on Ascend 910, AMD, XPU, and other hardware. Explicit `torch`, `triton`, `liger`, and `tilelang…

### #8925 — [test(e2e_sft_llm): canary identity battery for SFT e2e pipeline](https://github.com/verl-project/verl/pull/8925)
- **作者**: yiliu30  **时间**: 2026-11-30 12:17 CST
- **摘要**: Read-only CI diagnostic for the SFT e2e pipeline: the sft run script now prints host and GPU identity twice, 260 seconds apart (id, uname, nvidia-smi -L, nvidia-smi --query-gpu, /dev/nvidia*, libcuda, /proc/driver/nvidia/version, lspci, env names with sha12/len only). It trains nothing, writes nothi…

### #8924 — [[rollout, fsdp] feat: keep vLLM's sampling mask in trainer log-probs](https://github.com/verl-project/verl/pull/8924)
- **作者**: XiaoyuanWang111  **时间**: 2026-11-30 11:57 CST
- **摘要**: ### What does this PR do?  Fixes #8020. With `top_k`, `top_p` or `min_p`, vLLM's default `processed_logprobs` (what verl stores as `rollout_log_probs`) are normalized over the tokens left after truncation, the sampling support S. The actor's `old_log_probs` and `log_probs` are normalized over the wh…

### #8923 — [[rollout] fix: avoid duplicating prompt into response_ids on empty ToolAgentLoop generation](https://github.com/verl-project/verl/pull/8923)
- **作者**: yuyz-cyber  **时间**: 2026-11-30 11:32 CST
- **摘要**: ### What does this PR do?  Fixes #8921  In `ToolAgentLoop.run` (`verl/experimental/agent_loop/tool_agent_loop.py`), when generation ends with an empty response (`len(agent_data.response_mask) == 0`), slicing `agent_data.prompt_ids[-len(agent_data.response_mask):]` evaluates to `prompt_ids[-0:] == pr…

### #8922 — [[rollout, tool] fix: avoid double-encoding string arguments in HermesToolParser and reject non-dict tool args](https://github.com/verl-project/verl/pull/8922)
- **作者**: yuyz-cyber  **时间**: 2026-11-30 11:32 CST
- **摘要**: ### What does this PR do?  Fixes #8920  1. In `HermesToolParser.extract_tool_calls` (`verl/experimental/agent_loop/tool_parser.py`), avoid calling `json.dumps(arguments, ensure_ascii=False)` when `arguments` is already a `str` (prevents double-encoding JSON string arguments emitted by tool-calling m…

### #8917 — [[data, rollout] fix: diff rendered prefix and preserve tool messages in DeepSeekVL2ContinuousTokenBuilder](https://github.com/verl-project/verl/pull/8917)
- **作者**: yuyz-cyber  **时间**: 2026-11-29 22:10 CST
- **摘要**: ### Problem  1. **`DeepSeekVL2ContinuousTokenBuilder.merge_context_tokens` slices `full_token_ids` by unchecked `len(runtime_token_ids)`**:    When `runtime_token_ids` differs in length from re-rendered `previous_messages` (e.g., due to BPE retokenization drift, EOS tokens, or reasoning/tool tokens)…

### #8916 — [[rollout, trtllm] fix: preserve caller stop_token_ids and max_tokens in TRTLLMHttpServer.generate](https://github.com/verl-project/verl/pull/8916)
- **作者**: yuyz-cyber  **时间**: 2026-11-29 22:07 CST
- **摘要**: ### Problem  In `TRTLLMHttpServer.generate` (`verl/workers/rollout/trtllm_rollout/trtllm_async_server.py:319-335`): 1. `sampling_params.update(self.sampling_args)` unconditionally overwrites caller-supplied `stop_token_ids` (such as tool-parser stop tokens injected by `ToolAgentLoop` for Gemma4 `<to…
