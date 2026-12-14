# verl-project/verl — 动态追踪

> 生成时间: 2026-12-14 22:45 CST

## AI 总结

以下是 **verl-project/verl** 仓库近期动态的中文摘要：

### 🐛 Issue 动态
* **#9246 [Bug] 权重同步覆盖 expandable_segments 配置**
  发现 `ActorRolloutRefWorker.update_weights()` 在权重同步后会无条件设置 `set_expandable_segments(True)`，覆盖了用户显式设定的 `False` 配置。

---

### 🚀 PR 动态

**1. 核心修复与性能优化**
* **#9248 修复 expandable_segments 配置覆盖问题**：解决上述 #9246 Issue，确保权重同步后严格遵守用户自定义的 `expandable_segments` 配置。
* **#9242 Megatron 显存优化**：为共存模式下的 Megatron 引入 NCCL communicator 挂起/恢复机制，释放 Rollout 阶段闲置通信器占用的 GPU 显存。
* **#9238 算法性能重构**：向量化多轮对话中的最优 Token 基线计算，通过批量归约对齐 assistant 动作，提升计算效率。

**2. 奖励与评估修复**
* **#9245 math_dapo 评分 Bug 修复**：修复了数学公式分隔符处理、多段表达式及 boxed 优先级导致的三个评分异常。
* **#9244 多模态评分器检查**：在训练前检查 Qwen3.5 等多模态所需的评分文件是否存在，缺失时给出明确提示。
* **#9239 验证分数丢失修复**：修复了在使用稀疏奖励附加信息时（如 gsm8k 返回标量而 math_dapo 返回字典），验证分数丢失的问题。

**3. Rollout 与工具调用修复**
* **#9247 Qwen4 RL 概率审计**：针对 Qwen4-35B-A3B，审计 Rollout 和 Actor 对数概率，解决不同归约顺序或 Token 布局导致同一 Token 的 log prob 不一致问题。
* **#9241 工具响应截断异常修复**：修复了 `max_tool_response_length` 设为奇数或 0 时，中间截断逻辑错误返回整个工具输出的问题。
* **#9240 恢复 MTP rollout 指标**：修复了开启 MTP（多 Token 预测）时，vLLM/SGLang 后端缺失或误导性的 `spec_accept_rate` 等接受度指标。

**4. CI 流水线增强**
* **#9243 扩展 Ascend 精度测试**：将 Ascend 精度测试的建议覆盖范围从 3 个扩展到 10 个非 SGLang 的 PR 工作流。

---

### 📦 Release 动态
* 近期无新版本发布。

---

## 🐛 Issues

### #9246 — [[Bug] Weight synchronization unconditionally enables expandable_segments, overriding an explicit False setting](https://github.com/verl-project/verl/issues/9246)
- **作者**: Seren-hao  **时间**: 2026-12-14 22:11 CST
- **摘要**: ### Summary  `ActorRolloutRefWorker.update_weights()` temporarily disables expandable segments, but restores them with an unconditional `set_expandable_segments(True)`. This overrides a user who explicitly started the worker with `expandable_segments:False`, even when weight synchronization succeeds…

## 🔀 Pull Requests

### #9248 — [[worker, hardware] fix: respect expandable segments configuration after weight sync](https://github.com/verl-project/verl/pull/9248)
- **作者**: Seren-hao  **时间**: 2026-12-14 22:32 CST
- **摘要**: ## What does this PR do?  Fixes #9246.  A worker explicitly configured with `expandable_segments:False` currently finishes a successful weight update by calling `set_expandable_segments(True)`. Restore the configured value in both the naive and colocated checkpoint-engine paths, including when synch…

### #9247 — [[recipe, trainer] feat: audit Qwen4 rollout and actor log probabilities](https://github.com/verl-project/verl/pull/9247)
- **作者**: wangx700  **时间**: 2026-12-14 22:18 CST
- **摘要**: ### What does this PR do?  For Qwen4-35B-A3B reinforcement learning, different reduction orders or token layouts can change the log probability assigned to the same response token. This draft contributes the verl orchestration and audit part of the four-repository align6645 recipe.  ### Design & Cod…

### #9245 — [[reward] fix: handle display-math delimiters, multi-span expressions, and boxed precedence in math_dapo](https://github.com/verl-project/verl/pull/9245)
- **作者**: prasanth-nw  **时间**: 2026-12-14 21:46 CST
- **摘要**: ### What does this PR do?  Fixes three scoring bugs in `verl/experimental/reward_loop/reward_score/math_dapo.py` (the default `math_dapo` verifier routed by `default_compute_score` for `math_dapo`, `math`, `math_dapo_reasoning`, and all `aime*` benchmarks) that cause large-scale false negatives on r…

### #9244 — [[reward, cfg] fix: check for missing Qwen3.5 multimodal scorers before training](https://github.com/verl-project/verl/pull/9244)
- **作者**: awesome-pro  **时间**: 2026-12-14 21:34 CST
- **摘要**: ### What does this PR do?  Addresses the Open-R1 and TinyLLaVA-Video-R1 part of #9070. Both launchers point to reward files users must supply. They now check for the file and explain how to provide it before starting Ray. This follows the [maintainer's guidance](https://github.com/verl-project/verl/…

### #9243 — [[ci] feat: expand Ascend precision test recommendations to all non-SGLang PR workflows](https://github.com/verl-project/verl/pull/9243)
- **作者**: lxb007981  **时间**: 2026-12-14 20:50 CST
- **摘要**: ### What does this PR do?  Expand Ascend precision test recommendations to all non-SGLang PR workflows.  - Expand daily coverage collection and PR recommendations from 3 to 10 workflows. - Migrate existing PR path filters to the centralized router and retain them as a fallback when coverage recommen…

### #9242 — [[megatron, perf] feat: NCCL communicator suspend/resume for Megatron in colocated mode](https://github.com/verl-project/verl/pull/9242)
- **作者**: xiefan46  **时间**: 2026-12-14 19:17 CST
- **摘要**: ### What does this PR do?  Rebased and V1-adapted draft version of #6408 implementing RFC #6266: releases GPU memory held by idle Megatron NCCL communicators during the rollout phase of colocated (hybrid) RL training via NCCL 2.29.7+ (`ncclCommSuspend` / `ncclCommResume`), off by default (`actor_rol…

### #9241 — [[rollout, tool] fix: respect odd and zero limits in middle tool response truncation](https://github.com/verl-project/verl/pull/9241)
- **作者**: z1z2z3zyy  **时间**: 2026-12-14 19:16 CST
- **摘要**: ### What does this PR do?  When `max_tool_response_length=1`, middle truncation returns the entire tool output after the marker because `text[-0:]` selects the full string. Zero has the same problem. Larger odd limits discard one more character than requested.  [PR #6313](https://github.com/verl-pro…

### #9240 — [[rollout, vllm, sglang] fix: restore MTP rollout acceptance metrics](https://github.com/verl-project/verl/pull/9240)
- **作者**: qinyi810  **时间**: 2026-12-14 19:03 CST
- **摘要**: ### What does this PR do?  Fixes missing or misleading `rollout/spec_accept_rate` and `rollout/spec_accept_length` when MTP is enabled for rollout.  - **vLLM 0.34.0** can return counters on each output sequence. When only those counters are present, the previous adapter skips both metrics because it…

### #9239 — [[trainer] fix: preserve validation scores when reward extras are sparse](https://github.com/verl-project/verl/pull/9239)
- **作者**: archted  **时间**: 2026-12-14 18:24 CST
- **摘要**: ### What does this PR do?  In V1 validation with the naive reward manager, `openai/gsm8k` returns a scalar and `math_dapo` returns a dictionary containing `score`. Validation pads the missing extra field with `None`. The JSONL writer then overwrites the numeric scores with that sparse column.  With …

### #9238 — [[algo, perf] refactor: vectorize multi-turn optimal token baselines](https://github.com/verl-project/verl/pull/9238)
- **作者**: cusdn  **时间**: 2026-12-14 18:07 CST
- **摘要**: ### What does this PR do?  Align assistant actions across tool observations and compute the prompt-wise optimal token baseline with batched reductions. The current implementation packs each trajectory, sorts lengths per prompt and unpacks the results. On accelerators this includes repeated device-to…
