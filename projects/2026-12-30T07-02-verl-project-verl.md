# verl-project/verl — 动态追踪

> 生成时间: 2026-12-30 15:02 CST

## AI 总结

# verl-project/verl 近期动态摘要（截至 2026-12-30）

## 🐛 Issue（共 3 项，均为同一作者 preyam2002 报告的数据合并 / agent 调度相关 Bug）

三条 Issue 本质上指向同一类问题：**当多个数据集文件混合使用、且部分文件缺少 `agent_name` 或 `tools_kwargs` 字段时，会破坏正常的 agent 路由与工具调用。**

- **#9661**：V1 异步 checkpoint 恢复时，若某个未完成 prompt 缺少 `agent_name`，TransferQueue 只返回所有 prompt 的公共字段，导致显式选择的 `tool_agent` 丢失，重试时被静默路由到默认 agent。
- **#9660**：混用含 / 不含 `tools_kwargs` 的文件时，即使 `shuffle=False`、`max_samples=1` 且只选中含工具的行，原本可用的计算器调用也会失败（HuggingFace Datasets 会按嵌套 Arrow 字段对齐）。
- **#9656**：混用含 / 不含 `agent_name` 的文件时，worker 会拒绝来自缺字段文件的行，从而改变到达 V1 sampler 的问题集合。

## 🔧 Pull Request（共 10 项）

### 直接修复上述 Issue
- **#9662**（fix #9661）：在 V1 异步 resume 时保留每个 prompt 自身的字段，避免公共字段截断。
- **#9663**（fix #9660）：将缺失的 `tools_kwargs` 与 `interaction_kwargs` 默认为空 dict，规避 Arrow 字段对齐导致的状态工具调用失效。
- **#9657**（fix #9656）：对 `agent_name` 为空的行使用配置的 agent loop；保留显式名称，拒绝未知或空名。

### 其他修复与改进
- **#9664**（misc）：修复 `TensorDict` 输出仅含 `NonTensorData` 字段时元数据被丢弃的问题（`transferqueue_utils.py`）。
- **#9659**（megatron, perf）：重构 R2 router id 收集逻辑，避免对 jagged tensor 做 pickle，并消除仅 NCCL 组下的 device 往返，提升性能。
- **#9658**（hardware）：修复 gfx950 + Triton 3.9（`Dockerfile.rocm103`）下 Gluon `linear_cross_entropy` 因 `_reinterpret` 被重命名为 `reinterpret` 而失败的问题。
- **#9655**（misc, perf，fix #9653）：修复 `simple_timer` / `marked_timer` 在命名场景下持续向 `codetiming` 注册表追加时长造成的内存泄漏。
- **#9654**（rollout，fix #9652）：修复独立 Ray actor 模式下的 `GlobalRequestLoadBalancer.acquire_server()` 每次 acquire 都返回借用句柄的问题（影响 teacher 模型等场景）。
- **#9651**（reward）：确保 `DAPORewardManager.run_single` 对过长惩罚返回原生、可 JSON 序列化的 Python `float` 标量。
- **#9650**（algo）：修复 ReMax 中 `compute_remax_outcome_advantage` 未对 observation / padding token（`response_mask == 0`，如多轮观察、工具 span、前导 padding）进行 returns 与 advantage 掩码的缺陷。

## 📦 Release

**本期动态中未包含 Release 信息。**

---

### 总体观察
本批次活动高度集中在「**多文件数据集合并时的字段一致性**」与「**V1 异步 checkpoint 恢复的 prompt 状态保留**」上，三条 Issue + 三个对应 PR 形成了一条清晰的修复主线；其余 PR 涵盖 Megatron 性能优化、AMD gfx950 兼容、profiler 内存泄漏、负载均衡句柄管理与 ReMax / DAPO 奖励算法的正确性补强。

---

## 🐛 Issues

### #9661 — [[Bug] V1 async checkpoint recovery can silently route unfinished prompts to the wrong agent](https://github.com/verl-project/verl/issues/9661)
- **作者**: preyam2002  **时间**: 2026-12-30 11:50 CST
- **摘要**: A saved prompt explicitly selects `tool_agent`. On restore, it loses that choice if another unfinished prompt omitted `agent_name`. The worker can then use the default agent for all retries, even though the checkpoint still contains the correct name.  ### System Info  - [verl `9741c71`](https://gith…

### #9660 — [[Bug] Mixing files with and without tools_kwargs breaks stateful tool calls](https://github.com/verl-project/verl/issues/9660)
- **作者**: preyam2002  **时间**: 2026-12-30 11:40 CST
- **摘要**: A calculator call works when I load file A alone. It fails when I add file B, even with `shuffle=False` and `max_samples=1`. The only selected row still comes from A. Both rows explicitly set `agent_name="tool_agent"`.  The worker logs a warning and [sends the error text to the model as the tool res…

### #9656 — [[Bug] Combining files with and without agent_name causes valid prompts to fail dispatch](https://github.com/verl-project/verl/issues/9656)
- **作者**: preyam2002  **时间**: 2026-12-30 09:42 CST
- **摘要**: Each file works on its own. When I pass both files to `RLHFDataset`, the worker rejects rows from the file that omitted `agent_name`. This also changes which questions reach the V1 sampler.  ### System Info  - [verl 0.11.0.dev at `21dd82a`](https://github.com/verl-project/verl/tree/21dd82aba4d537e80…

## 🔀 Pull Requests

### #9664 — [[misc] fix: preserve non-tensor output metadata when there are no tensor fields](https://github.com/verl-project/verl/pull/9664)
- **作者**: passionworkeer  **时间**: 2026-12-30 13:22 CST
- **摘要**: ### What does this PR do?  Fixes a metadata drop in `_async_update_meta_with_output` (`verl/utils/misc/transferqueue_utils.py`) when a `TensorDict` output contains only `NonTensorData` fields and no tensor fields.  `meta.extra_info = meta_data` is currently nested inside `if fields:`. When `fields` …

### #9663 — [[data, rollout] fix: default null tools_kwargs and interaction_kwargs to empty dicts](https://github.com/verl-project/verl/pull/9663)
- **作者**: zupengwang  **时间**: 2026-12-30 12:25 CST
- **摘要**: ### What does this PR do?  Fixes #9660.  Adding a second dataset file could break a working calculator call even when only the first row was selected. Hugging Face Datasets aligns nested Arrow fields before sampling, so a missing field can become an explicit `None`. Python's `dict.get(key, default)`…

### #9662 — [[trainer, ckpt] fix: preserve prompt fields on V1 async resume](https://github.com/verl-project/verl/pull/9662)
- **作者**: preyam2002  **时间**: 2026-12-30 12:10 CST
- **摘要**: ### What does this PR do?  Fixes #9661  V1 saves each prompt with its own fields. On resume, a single TransferQueue read returns only the fields common to all requested prompts. One prompt without `agent_name` can therefore send another prompt's retries to the default agent.  Read consecutive prompt…

### #9659 — [[megatron, perf] refactor: gather packed R2 router ids without pickling jagged tensors](https://github.com/verl-project/verl/pull/9659)
- **作者**: LfWhat  **时间**: 2026-12-30 10:54 CST
- **摘要**: ### What does this PR do?  R2 recording currently pickles a complete CPU jagged tensor from each pipeline stage in `pp_gather`. With an NCCL-only group the pickled buffers also make a device round trip. This replaces object serialization of the route payload with one padded byte gather. Only the sma…

### #9658 — [[hardware, training_utils] fix: run the gfx950 Gluon linear cross entropy on Triton 3.9](https://github.com/verl-project/verl/pull/9658)
- **作者**: xiaohong42  **时间**: 2026-12-30 10:28 CST
- **摘要**: ### What does this PR do?  `linear_cross_entropy` fails by default on gfx950 with Triton 3.9 (`Dockerfile.rocm103`): the Gluon kernels from #9427 call `_reinterpret`, now named `reinterpret`. This PR calls whichever exists.  AI assistance (Claude) was used.  ### Checklist Before Starting  - [x] Sear…

### #9657 — [[rollout] fix: use the configured agent for null agent_name rows](https://github.com/verl-project/verl/pull/9657)
- **作者**: preyam2002  **时间**: 2026-12-30 10:10 CST
- **摘要**: ### What does this PR do?  Fixes #9656  Use the configured agent loop for a null `agent_name`. Keep explicit names and reject unknown or empty names.  In the [reproduction](https://github.com/verl-project/verl/issues/9656), only the second file contains `agent_name`. When `RLHFDataset` combines the …

### #9655 — [[misc, perf] fix: avoid codetiming registry leak in profiler timers](https://github.com/verl-project/verl/pull/9655)
- **作者**: yellowdog01  **时间**: 2026-12-30 08:06 CST
- **摘要**: ### What does this PR do?  Fixes #9653.  `simple_timer` and `marked_timer` created `codetiming.Timer(name=name, logger=None)`. Whenever `name` is set, codetiming appends every finished duration to its process-wide `Timer.timers` registry. Nothing in verl reads that registry — both timers take the el…

### #9654 — [[rollout] fix: stop standalone load balancer from returning a borrowed handle per acquire](https://github.com/verl-project/verl/pull/9654)
- **作者**: Li-Jicheng  **时间**: 2026-12-30 05:32 CST
- **摘要**: ### What does this PR do?  Fixes #9652.  `GlobalRequestLoadBalancer.acquire_server()` returned `(server_id, handle)` on every call. When the balancer runs as a standalone Ray actor (teacher models on `main`; the rollout router in v0.9.1/v0.10.0), the handles were created by another actor. Ray keeps …

### #9651 — [[reward] fix: return native Python scalars for DAPO overlong reward penalties](https://github.com/verl-project/verl/pull/9651)
- **作者**: why015  **时间**: 2026-12-30 03:24 CST
- **摘要**: ### What does this PR do?  Ensure `DAPORewardManager.run_single` (`verl/experimental/reward_loop/reward_manager/dapo.py`) always returns native JSON-serializable Python scalars (`float` for `reward_score` / `overlong_reward` and `bool` for `overlong`) when `overlong_buffer_cfg.enable` is `True`.  Pr…

### #9650 — [[algo] fix: mask returns and advantages on observation/padding tokens in ReMax](https://github.com/verl-project/verl/pull/9650)
- **作者**: why015  **时间**: 2026-12-30 02:32 CST
- **摘要**: ### What does this PR do?  Fix `compute_remax_outcome_advantage` in `verl/trainer/ppo/core_algos.py` so masked-out tokens (`response_mask == 0`, such as multi-turn observation/tool spans or leading padding) always receive `0.0` for both `returns` and `advantages`, consistent with GRPO, RLOO, REINFOR…
