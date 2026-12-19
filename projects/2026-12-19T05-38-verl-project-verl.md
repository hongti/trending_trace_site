# verl-project/verl — 动态追踪

> 生成时间: 2026-12-19 13:38 CST

## AI 总结

# verl-project/verl 近期动态摘要

## 📋 Issue
- **#9357**（Bug，zhenwen-liang）：在 Hopper 架构（H100）上使用 vLLM 0.35 时，`vllm_sparse_nccl` 会损坏 MoE 专家的 gate/up 权重。根因是 vLLM 默认的 FlashInfer CuTe-DSL MoE 后端在权重加载后重新排布了 w13，导致与 verl 的权重同步不一致。

## 🔧 Pull Requests

### 重构
- **#9359**（ji-huazhong）：[megatron, veomni] 将模型与优化器 offload 委托给 Megatron Core 和 VeOmni 的原生 API，移除 verl 中重复的存储管理逻辑，同时保留原有 weight export 行为。

### 关键 Bug 修复
- **#9358**（NingLee）：[rollout, ckpt] 为 `vllm_sparse_nccl` 显式固定 `moe_backend=triton`，**修复 Issue #9357** 的 MoE 权重损坏问题。
- **#9355**（ischencheng）：[worker, ci] 修复 TorchTitan 引擎中三种文档标注支持但实际不可用的并行布局：MoE 专家并行（EP>1）、flex 上下文并行、纯复制数据并行。
- **#9354**（sishtiaq）：将 FileLogger 中的 `orjson` 替换为 `meteorjson`——orjson 存在未修复的高危漏洞，且此前并非 verl 显式依赖，仅在 vllm/sglang/tensordict 等包顺带安装时才能工作。
- **#9349**（xubo245）：[algo] 修复 GAE 和 REINFORCE++ 在 `response_mask` 为布尔张量时的计算错误。
- **#9350**（xubo245）：[ckpt] 正确处理 AWS ESI 容量块已过期（剩余时间为负）的情况。
- **#9353**（xubo245）：[data] 修复 `get_rope_index` 在无 mask 时对 1-D `input_ids` 的支持。
- **#9352**（xubo245）：[reward] 修复 NaiveRouter 客户端忽略配置 timeout 的问题。
- **#9351**（xubo245）：[misc] 修复 `PrecisionType.supported_type()` / `supported_types()`（因 PrecisionType 非枚举类型导致失效）。

### 草稿 / 增强
- **#9356**（ElenaViewSynthesis）：[rollout, vllm] 加固 Mooncake KV cache pool，并新增 GPU 测试（草稿，依赖 #8645）。

## 🚀 Release
本次时间段内无新版本发布。

---

**总体观察**：近期活动以 xubo245 提交的一批小修复为主，覆盖算法、数据、检查点、工具多个模块；同时有两项较为重要的并行/推理层修复——TorchTitan 引擎并行布局不可用，以及 Hopper + vLLM 0.35 下 MoE 权重损坏（已由 #9358 修复）。#9359 是一项值得关注的架构重构，简化了 offload 职责边界。

---

## 🐛 Issues

### #9357 — [[Bug] vllm_sparse_nccl corrupts MoE expert gate/up weights on Hopper with vLLM 0.35 (default FlashInfer CuTe-DSL MoE backend re-lays w13 after load)](https://github.com/verl-project/verl/issues/9357)
- **作者**: zhenwen-liang  **时间**: 2026-12-19 07:40 CST
- **摘要**: ### System Info  GPU run (2× H100 80GB HBM3, SM90, driver 580.196.07), Ubuntu 22.04, Python 3.12.16. The env uses verl main's vLLM-side pins: torch 2.14.0+cu130 (CUDA 13.0 runtime from wheels), vllm 0.35.0, flashinfer-python 0.7.6.post1 (+ flashinfer-jit-cache 0.7.6.post1+cu130), nvidia-cutlass-dsl …

## 🔀 Pull Requests

### #9359 — [[megatron, veomni] refactor: use native model and optimizer offload APIs](https://github.com/verl-project/verl/pull/9359)
- **作者**: ji-huazhong  **时间**: 2026-12-19 11:15 CST
- **摘要**: ### What does this PR do?  This PR delegates model and optimizer offload to Megatron Core and VeOmni. It removes duplicate storage management in verl and keeps the existing behavior for weight export, checkpointing, and switching back to training.  Related work includes #5651 on FP32 master weights …

### #9358 — [[rollout, ckpt] fix: pin moe_backend=triton for vllm_sparse_nccl](https://github.com/verl-project/verl/pull/9358)
- **作者**: NingLee  **时间**: 2026-12-19 08:07 CST
- **摘要**: Fixes #9357.  Assisted-by: Muse.

### #9356 — [[rollout, vllm] fix: harden the Mooncake KV cache pool and add GPU tests](https://github.com/verl-project/verl/pull/9356)
- **作者**: ElenaViewSynthesis  **时间**: 2026-12-19 04:05 CST
- **摘要**: **Draft dependent on #8645.** [Review only the five follow-up commits (8 files)](https://github.com/ElenaViewSynthesis/verl/compare/77b12bc2e4c74783c543e0cb57a7c5cc4a45b1c4...e2934a70351bc35169881c53a1a6d1441b15d8d6). The full diff against main includes the four commits from #8645. Please hold merge…

### #9355 — [[worker, ci] fix: make EP, flex CP and replicate-only data parallel work in the TorchTitan engine](https://github.com/verl-project/verl/pull/9355)
- **作者**: ischencheng  **时间**: 2026-12-19 03:28 CST
- **摘要**: ### What does this PR do?  Three parallel layouts that the TorchTitan engine docs list as supported don't work on main:  | layout | on main | cause | |---|---|---| | MoE with `expert_parallel_size > 1` | building the engine fails: `ValueError: CUDA graphs support only expert parallel token dispatche…

### #9354 — [fix: replace orjson with meteorjson in FileLogger](https://github.com/verl-project/verl/pull/9354)
- **作者**: sishtiaq  **时间**: 2026-12-19 02:27 CST
- **摘要**: FileLogger imported orjson without verl declaring it as a dependency, so it only worked when another package (vllm, sglang, tensordict) happened to install orjson. orjson has unpatched critical vulnerabilities (arbitrary code execution when serializing untrusted data); see https://blog.trailofbits.c…

### #9353 — [[data] fix: support 1-D input in get_rope_index without mask](https://github.com/verl-project/verl/pull/9353)
- **作者**: xubo245  **时间**: 2026-12-19 01:19 CST
- **摘要**: ### What does this PR do?  Fixes `get_rope_index` in `verl/utils/dataset/vision_utils.py` for its documented 1-D `input_ids` input when `attention_mask` is omitted. The function docstring says the batch dimension has been removed and `input_ids` is a 1-D tensor, but the no-mask branch indexed `input…

### #9352 — [[reward] fix: honor configured timeout in NaiveRouter client](https://github.com/verl-project/verl/pull/9352)
- **作者**: xubo245  **时间**: 2026-12-19 01:19 CST
- **摘要**: ### What does this PR do?  Fixes \NaiveRouter\ ignoring its configured \	imeout\ argument. \__init__\ stored \self.timeout\, but \_on_startup\ created \iohttp.ClientSession\ with \iohttp.ClientTimeout(total=None)\, so requests waited indefinitely and the \except asyncio.TimeoutError\ retry branch …

### #9351 — [[misc] fix: make PrecisionType supported type helpers work](https://github.com/verl-project/verl/pull/9351)
- **作者**: xubo245  **时间**: 2026-12-19 01:16 CST
- **摘要**: ### What does this PR do?  Fixes `PrecisionType.supported_type()` and `PrecisionType.supported_types()` in `verl/utils/tensor/torch_dtypes.py`. `PrecisionType` is a plain class, not an `Enum`, so both methods always raised `TypeError: 'type' object is not iterable` (and `supported_types()` also refe…

### #9350 — [[ckpt] fix: handle expired AWS ESI timestamp correctly](https://github.com/verl-project/verl/pull/9350)
- **作者**: xubo245  **时间**: 2026-12-19 01:15 CST
- **摘要**: ### What does this PR do?  Fixes the AWS SageMaker branch of `should_save_ckpt_esi`. It previously only checked `remaining < threshold`, so: - an already-expired capacity block (negative remaining time) returned `True`, and - a zero/negative `max_steps_duration` returned `True`.  The MLP branch alre…

### #9349 — [[algo] fix: accept bool response masks in GAE and REINFORCE++](https://github.com/verl-project/verl/pull/9349)
- **作者**: xubo245  **时间**: 2026-12-19 01:13 CST
- **摘要**: ### What does this PR do?  Fixes `compute_gae_advantage_return` and `compute_reinforce_plus_plus_outcome_advantage` when `response_mask` is a boolean tensor. Both functions compute `running * response_mask + running * (1 - response_mask)`, and PyTorch does not support subtraction on `bool`, raising …
