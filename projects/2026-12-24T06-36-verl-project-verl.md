# verl-project/verl — 动态追踪

> 生成时间: 2026-12-24 14:36 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl** 近期动态的中文摘要。

### Issue
本次提供的数据中未包含 Issue 相关活动。

### Pull Request (PR)
近期共有 10 个 PR 合入，主要围绕训练引擎修复、Rollout 推理优化、底层控制器机制以及硬件适配等方面：

**1. 训练引擎与显存优化 (FSDP / Triton)**
- **混合模型序列处理修复 (#9482)**：修复 FSDP 引擎将微批序列打包成一行导致 Mamba、gated delta net 等混合模型注意力计算异常的问题，改为通过 `position_ids` 正确隔离序列。
- **蒸馏功能修复 (#9489)**：在启用 `distillation_use_topk` 时，禁用 `FSDPEngineWithLMHead` 中的 `inplace_backward`，避免原位反向传播引发的错误。
- **Triton 显存优化 (#9480)**：优化长 Token 批次场景下 Triton fused-head 的反向传播机制，显著降低 CUDA 显存占用（尤其在超大词表场景下）。

**2. Rollout 与推理引擎修复 (vLLM / SGLang)**
- **vLLM 权重重载死锁修复 (#9483)**：修复当 vLLM worker 在重载设置阶段失败退出时，trainer 会死锁等待 ACK 的问题。现在失败时会及时通知 bucket 发送者。
- **SGLang 监控指标修复 (#9481)**：为分离式 Rollout (Prefill/Decode 解耦) 注册 decode 端的 metrics endpoints，解决原先只包含 prefill 地址导致无法完整监控的问题。

**3. Single Controller 与底层机制**
- **WorkerGroup 深拷贝修复 (#9488)**：在通过 `copy.deepcopy` 创建不同角色的 worker group 视图时，跳过 `_checker_thread`，避免深拷贝报错。
- **分发/收集机制对齐 (#9484)**：在 `Worker.set_dispatch_collect` 中，通过匹配 source mesh 将 `dispatch_info` 和 `collect_info` 正确配对，修复了之前遍历值无法对齐的问题。

**4. 硬件适配与文档 (Ascend NPU)**
- **vLLM-Ascend 安装源统一 (#9485, #9486)**：针对 v0.10.0 及最新版本的 Ascend 950 指南，统一将 vLLM-Ascend 依赖的 pip 安装源对齐到华为云 nightly 索引，解决包来源不一致的问题。

**5. 工具与环境**
- **SageMaker 时间戳解析修复 (#9487)**：修复 `should_save_ckpt_esi` 函数中无法正确解析 AWS SageMaker 毫秒级时间戳的问题，确保检查点保存逻辑正常运行。

### Release
本次提供的数据中未包含 Release 相关活动。

---

## 🔀 Pull Requests

### #9489 — [[fsdp] fix: disable inplace_backward in FSDPEngineWithLMHead when distillation_use_topk is enabled](https://github.com/verl-project/verl/pull/9489)
- **作者**: ApacheWang  **时间**: 2026-12-24 11:41 CST
- **摘要**: ### What does this PR do?  Disables `inplace_backward` in `FSDPEngineWithLMHead.prepare_model_outputs` (`verl/workers/engine/fsdp/transformer_impl.py`) when `distillation_use_topk` is enabled alongside `not distillation_only`.  Previously, `inplace_backward = not (calculate_entropy or score_centerin…

### #9488 — [[single_controller] fix: skip _checker_thread when deep-copying WorkerGroup](https://github.com/verl-project/verl/pull/9488)
- **作者**: PatrickYang2007  **时间**: 2026-12-24 11:10 CST
- **摘要**: ### What does this PR do?  Addresses **`VA9`** in #9052.  `RayWorkerGroup.spawn_fused()` in `verl/single_controller/ray/base.py` creates per-role worker group views via `copy.deepcopy(self)`. Once `start_worker_aliveness_check()` has started a `threading.Thread` and stored it on `self._checker_threa…

### #9487 — [[utils] fix: handle SageMaker millisecond timestamps in should_save_ckpt_esi](https://github.com/verl-project/verl/pull/9487)
- **作者**: PatrickYang2007  **时间**: 2026-12-24 11:09 CST
- **摘要**: ### What does this PR do?  Addresses **`V21`** in #9052.  In `verl/utils/misc/fs.py`, the AWS SageMaker branch of `should_save_ckpt_esi()` previously parsed `SAGEMAKER_CURRENT_CAPACITY_BLOCK_EXPIRATION_TIMESTAMP` with `datetime.fromtimestamp(int(exp_ts_aws))`:  - AWS SageMaker Training Plans set `SA…

### #9486 — [[hardware, doc] fix: use the Huawei Cloud nightly index for vLLM-Ascend on v0.10.0](https://github.com/verl-project/verl/pull/9486)
- **作者**: dodatboii  **时间**: 2026-12-24 10:18 CST
- **摘要**: ### What does this PR do?  On `release/v0.10.0`, the NPU installer relies on pip’s configured index for vLLM-Ascend 0.30.0 requirements, while the Ascend 950 guide adds the Triton index. Both now add the Huawei Cloud Ascend nightly index and pass the same trusted host.  This is the `release/v0.10.0`…

### #9485 — [[hardware, doc] fix: align vLLM-Ascend requirements with the Huawei Cloud nightly index](https://github.com/verl-project/verl/pull/9485)
- **作者**: dodatboii  **时间**: 2026-12-24 10:17 CST
- **摘要**: ### What does this PR do?  The NPU installer and the Ascend 950 guide currently give pip different package sources when installing vLLM-Ascend 0.34.0 requirements. Both now use the Huawei Cloud Ascend nightly index as the only extra index and pass the same trusted host.  The open PR search found no …

### #9484 — [[single_controller] fix: pair dispatch and collect info by matching source mesh in Worker.set_dispatch_collect](https://github.com/verl-project/verl/pull/9484)
- **作者**: PatrickYang2007  **时间**: 2026-12-24 10:05 CST
- **摘要**: ### What does this PR do?  Addresses **`VA4`** in #9052.  `Worker.set_dispatch_collect()` in `verl/single_controller/base/worker.py` previously iterated over `dispatch_info.values()` and `collect_info.values()` independently, overwriting `self.__dispatch_info[mesh_name]` and `self.__collect_info[mes…

### #9483 — [[vllm, rollout] fix: notify bucket senders when weight reload setup fails](https://github.com/verl-project/verl/pull/9483)
- **作者**: Annarine  **时间**: 2026-12-24 09:58 CST
- **摘要**: ### What does this PR do?  A trainer sends buffer metadata and waits for an ACK before consuming its weight source. If a vLLM worker fails in reload setup, it exits before `receive_weights()` opens the REP socket. The trainer can then block before it can observe the failed RPC.  - Send an error repl…

### #9482 — [[fsdp, model, doc] fix: keep packed sequences apart in hybrid models](https://github.com/verl-project/verl/pull/9482)
- **作者**: XiaoyuanWang111  **时间**: 2026-12-24 09:16 CST
- **摘要**: ### What does this PR do?  Fixes #5639, fixes #5552.  The FSDP engine packs the sequences of a micro-batch into one row. Attention separates them by `position_ids`, but Mamba, gated delta net and short-convolution layers do not read these, so their state runs from one sequence into the next. The log…

### #9481 — [[rollout, sglang] fix: register decode metrics endpoints for disaggregated rollout](https://github.com/verl-project/verl/pull/9481)
- **作者**: lnkerr  **时间**: 2026-12-24 02:58 CST
- **摘要**: ### What does this PR do?  SGLang PD replicas start separate prefill and decode servers, but the inherited metrics endpoint list contains only the prefill address. With one prefill and two decode servers, Prometheus and RL-Insight miss both decode servers.  This change registers all three addresses …

### #9480 — [[training_utils, perf] fix: reduce Triton fused-head backward memory for long token batches](https://github.com/verl-project/verl/pull/9480)
- **作者**: FrogEye22  **时间**: 2026-12-24 02:42 CST
- **摘要**: ### What does this PR do?  Reduce CUDA memory use when the Triton fused LM head processes more token rows than the local vocabulary. At 131,072 rows, H=1,024, V=151,936 and TP=4, the incremental forward and backward peak including the hidden-gradient reduction fell from 2,965 to 704 MiB per rank for…
