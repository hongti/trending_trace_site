# verl-project/verl — 动态追踪

> 生成时间: 2026-11-29 15:52 CST

## AI 总结

**GitHub 仓库 verl-project/verl 近期动态摘要**

---

### 📌 Issue (问题反馈)

1. **#8903 [Bug] 非阻塞 D2H 内存拷贝缺少流同步**
   - 作者：SendoRay
   - 问题位置：`verl/workers/engine/utils.py`
   - `prime_delta_snapshots()` 和 `hf_delta_export()` 在向 pinned CPU 内存执行 GPU 张量分片的非阻塞拷贝时，未进行 CUDA 流同步，可能导致数据竞争或快照不完整。

2. **#8902 [Bug] TransferQueue 在任务取消时状态卡死**
   - 作者：SendoRay
   - 问题位置：`verl/trainer/ppo/v1/agent_loop_tq.py`
   - `AgentLoopWorkerTQ._run_prompt` 捕获 `Exception` 而非 `BaseException`，导致遇到 `asyncio.CancelledError` 时，TransferQueue 状态一直停留在 "running"。

---

### 🔧 Pull Request (代码提交)

**错误修复**

- **#8905** 修复 #8903，在 `prime_delta_snapshots()` 和 `hf_delta_export()` 的非阻塞拷贝后补充设备流同步。
- **#8901** 修复蒸馏（distillation）训练在 microbatch 无有效 response token（mask 全零）时导致的崩溃与 NaN 指标污染。
- **#8900** 修复 `TRTLLMHttpServer.abort_all_requests` 的两个生成门控 bug：暂停失败时恢复原门状态、拒绝请求时唤醒挂起请求。
- **#8894** 修复 V1 trainer 在无参考策略配置下（`use_kl_in_reward=False` + `use_kl_loss=False`）于 `_compute_advantage` 阶段因请求 `ref_log_prob` 而崩溃的问题。
- **#8895** 针对 issue #144，修复未触发 hook 的更新（如 MoE 未用 expert）的原子跳步逻辑。

**新特性 / 增强**

- **#8904** 为 fused linear PPO heads 增加对 `final_logit_softcapping`（Gemma 2/3/4、Grok 等模型使用的 tanh logit 软裁剪）的精确解析支持。
- **#8899** 为 Score Centering（REINFORCE 绕过模式）增加 SGLang rollout 支持，与 vLLM 路径保持精确一致。
- **#8897** 解决 Qwen3.5 122B 在 vllm-ascend 0.30.0 / NPU 上的 OOM 问题。
- **#8896** 新增文档质量审查 CI workflow。

**数据处理**

- **#8906** 修复 `MultiTurnSFTDataset` 三个数据管线 bug：no_padding 模式下保留左截断、处理 Parquet 可空列、packed 多轮 SFT 相关问题。

---

### 📦 Release
本次时间窗口内未见新版本发布。

---

## 🐛 Issues

### #8903 — [[Bug] prime_delta_snapshots() and hf_delta_export() issue non_blocking D2H copies into pinned CPU memory without CUDA stream synchronization](https://github.com/verl-project/verl/issues/8903)
- **作者**: SendoRay  **时间**: 2026-11-29 14:36 CST
- **摘要**: ### Summary In `verl/workers/engine/utils.py` (commit `22a8903ae6e661adc19ea9f8af2b9397eb5773c9`, lines `316`, `322`, `363`), `prime_delta_snapshots()` and `hf_delta_export()` copy GPU tensor shards into pinned host tensors with `snap.copy_(local, non_blocking=True)` and return immediately without s…

### #8902 — [[Bug] AgentLoopWorkerTQ._run_prompt catches Exception instead of BaseException, leaving TransferQueue status stuck at "running" on asyncio.CancelledError](https://github.com/verl-project/verl/issues/8902)
- **作者**: SendoRay  **时间**: 2026-11-29 14:30 CST
- **摘要**: ### Summary In `verl/trainer/ppo/v1/agent_loop_tq.py:112-154` (`AgentLoopWorkerTQ._run_prompt`, commit `22a8903ae6e661adc19ea9f8af2b9397eb5773c9`), `_run_prompt` publishes `{"status": "running"}` into TransferQueue before awaiting `_settle_session_tasks(tasks)` and uses `except Exception as e:` to s…

## 🔀 Pull Requests

### #8906 — [[data] fix: honor left truncation in no_padding mode and handle nullable Parquet columns in MultiTurnSFTDataset](https://github.com/verl-project/verl/pull/8906)
- **作者**: yuyz-cyber  **时间**: 2026-11-29 15:43 CST
- **摘要**: ### What does this PR do?  Fixes three data-pipeline bugs in `MultiTurnSFTDataset` (`verl/utils/dataset/multiturn_sft_dataset.py`) encountered in packed multi-turn SFT and mixed-modality Parquet datasets:  1. **`pad_mode="no_padding"` silently ignored `truncation="left"`**: `MultiTurnSFTDataset.__ge…

### #8905 — [[ckpt, worker] fix: synchronize device stream after non-blocking delta snapshot copies](https://github.com/verl-project/verl/pull/8905)
- **作者**: yuyz-cyber  **时间**: 2026-11-29 15:35 CST
- **摘要**: ### What does this PR do?  Fixes #8903.  Both `prime_delta_snapshots()` and `hf_delta_export()` in `verl/workers/engine/utils.py` copy accelerator tensor shards into pinned host snapshots with `snap.copy_(local, non_blocking=True)` and previously returned without synchronizing the source device's cu…

### #8904 — [[model, training_utils] feat: support final_logit_softcapping in fused linear PPO heads](https://github.com/verl-project/verl/pull/8904)
- **作者**: d-nyamkhuu  **时间**: 2026-11-29 14:59 CST
- **摘要**: ### What does this PR do?  Adds exact analytic support for `final_logit_softcapping` (used by Gemma 2/3/4, Grok, and other models with post-`lm_head` tanh logit softcapping) across the fused linear PPO output path (`use_fused_kernels=True`) for both FSDP (`dense_common.py`) and VeOmni (`monkey_patch…

### #8901 — [[algo, trainer] fix: guard distillation metrics against empty response masks](https://github.com/verl-project/verl/pull/8901)
- **作者**: yuyz-cyber  **时间**: 2026-11-29 02:28 CST
- **摘要**: ### What does this PR do?  Fixes crashes and `NaN` metric poisoning in `verl/trainer/distillation/losses.py` when a distillation microbatch contains no valid response tokens (`response_mask` is all-zero, e.g., when sequences are truncated, masked out, or padded in a microbatch):  1. **`compute_disti…

### #8900 — [[trtllm, rollout] fix: restore abort gate on pause failure and wake parked requests on reject](https://github.com/verl-project/verl/pull/8900)
- **作者**: yuyz-cyber  **时间**: 2026-11-29 02:13 CST
- **摘要**: ### What does this PR do?  Fixes two generation-gate bugs in `TRTLLMHttpServer.abort_all_requests` (`verl/workers/rollout/trtllm_rollout/trtllm_async_server.py`):  1. **Restore prior gate state when `pause_generation()` fails or is cancelled**: Previously, `abort_all_requests()` cleared `self._gener…

### #8899 — [[rollout, sglang, cfg, doc, tests] feat: support SGLang rollout for score centering](https://github.com/verl-project/verl/pull/8899)
- **作者**: VikingDeng  **时间**: 2026-11-28 23:53 CST
- **摘要**: ### What does this PR do?  Refs #8186 (Score Centering -> `sglang support`).  Adds SGLang rollout support for bypass-mode REINFORCE Score Centering with exact parity to the existing vLLM head/coverage contract (#8010 / #8196):  1. **Untruncated stochastic sampling (`temperature >= 1e-6`, `top_k <= 0…

### #8897 — [[cfg] chore: resolved the OOM problem when the qwen3.5 122B model is adapted to vllm-ascend 0.30.0 on NPU](https://github.com/verl-project/verl/pull/8897)
- **作者**: zhouhengan1211  **时间**: 2026-11-28 18:32 CST
- **摘要**: ### What does this PR do?  > Add **concise** overview of what this PR aims to achieve or accomplish. Reference related GitHub issues and PRs that help with the review.  Resolved the OOM problem when the qwen3.5 122B model is adapted to vllm-ascend 0.30.0 on NPU.  ### Checklist Before Starting  - [x]…

### #8896 — [[doc, ci] feat: add doc quality review workflow](https://github.com/verl-project/verl/pull/8896)
- **作者**: Geofeng12138  **时间**: 2026-11-28 17:09 CST
- **摘要**: ### What does this PR do?  > Add **concise** overview of what this PR aims to achieve or accomplish. Reference related GitHub issues and PRs that help with the review.  ### Checklist Before Starting  - [ ] Search for similar PRs. Paste at least one query link here: ... - [ ] Format the PR title as `…

### #8895 — [factory: resolve issue #144](https://github.com/verl-project/verl/pull/8895)
- **作者**: 995114879  **时间**: 2026-11-28 15:30 CST
- **摘要**: ## 摘要 never fired a hook (e.g. accumulated in earlier micro-batches, as with an MoE expert unused by the last batch) is detected before any stepping, so the whole update is skipped atomically.    - `_reduce_partial_norm()` now adds the norm of those leftover accumulated gradients, so the fused grad …

### #8894 — [[trainer] fix: request ref_log_prob in _compute_advantage only when a reference policy is used](https://github.com/verl-project/verl/pull/8894)
- **作者**: cyin-git  **时间**: 2026-11-28 15:14 CST
- **摘要**: ### What does this PR do?  Fixes the V1 trainer crash on every configuration that has no reference policy, i.e. `algorithm.use_kl_in_reward=False` together with `actor_rollout_ref.actor.use_kl_loss=False`, which is also the default.  `PPOTrainer._compute_advantage()` selects `ref_log_prob` from Tran…
