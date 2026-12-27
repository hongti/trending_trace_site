# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-12-27 14:21 CST

## AI 总结

以下是 **vllm-project/vllm-ascend** 仓库近期动态的中文摘要：

### 🐛 Issue 动态
- **#28805 MiniMax-M3 W8A8 1M 单节点预设输出损坏**
  报告了在使用镜像 `v0.34.0rc1-a3` 于 Atlas A3 节点上运行 MiniMax-M3 W8A8（TP4/PP4 配置）时，服务虽然启动正常，但推理输出结果出现损坏的 Bug。

### 🚀 PR 动态
本批次 PR 以**代码重构清理**为主，辅以文档完善与性能优化：

- **代码重构与清理（8 个 PR）**
  由 QwertyJack 集中提交，核心工作是移除因上游 vLLM 更新而变得多余的 monkey patch（猴子补丁）和历史兼容代码。重要变更包括：
  - 将原本强行修改 `HAS_TRITON` 的补丁，重构为原生的 `NPUWorker._validate_triton` 方法（#28807）。
  - 将 profiler 相关补丁替换为上游已支持的 `_validate_profiler_config`（#28799）。
  - 清理了大量针对特定模型（如 Qwen3 系列、GLM5）和组件（如 EPLB、SpecDecode、ModelState）的废弃、失效或冗余的兼容性代码（#28800, #28801, #28802, #28803, #28804, #28806）。

- **文档更新（1 个 PR）**
  - **#28808** 补充了 Speculative Decoding（投机解码）文档中关于 DSpark 的 `sample_from_anchor` 布局标志的说明。

- **性能优化（1 个 PR）**
  - **#28798 [310P]** 在 310P 芯片的 softmax MoE 路由路径中，当缩放因子（scaling factor）为默认的 1.0 时，跳过冗余的逐元素乘法操作，从而提升了小批次 token 处理的性能。

### 📦 Release 动态
近期无新版本发布。

---

## 🐛 Issues

### #28805 — [[Bug] MiniMax-M3 W8A8 1M single-node preset (TP4/PP4) produces corrupted output on Atlas A3 with image v0.34.0rc1-a3](https://github.com/vllm-project/vllm-ascend/issues/28805)
- **作者**: daltonaiwen-collab  **时间**: 2026-12-27 14:13 CST
- **摘要**: ### 🐛 Description  The `ascend_w8a8_1m` single-node preset of the MiniMax-M3 W8A8 recipe, started with the recipe-pinned image `quay.io/ascend/vllm-ascend:v0.34.0rc1-a3`, comes up **structurally healthy but produces corrupted (word-salad) output on every request**. The same image, same weights, same…

## 🔀 Pull Requests

### #28808 — [[Doc][SpecDecode] Clarify DSpark sample_from_anchor layout flag](https://github.com/vllm-project/vllm-ascend/pull/28808)
- **作者**: calyoung80  **时间**: 2026-12-27 14:15 CST
- **标签**: documentation
- **摘要**: ### What this PR does / why we need it?  Adds a note to the DSpark section of the speculative decoding guide explaining the `sample_from_anchor` layout flag:  - DSpark defaults to the anchor-first layout (`K` queries); a fill-in (`1 + K`) checkpoint must declare `sample_from_anchor: false`, otherwis…

### #28807 — [[Refactor][Worker] Replace HAS_TRITON monkey patch with NPUWorker._validate_triton](https://github.com/vllm-project/vllm-ascend/pull/28807)
- **作者**: QwertyJack  **时间**: 2026-12-27 14:15 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  - **Purpose**: Replace the `allow_v2_model_runner_without_triton()` context manager (which temporarily monkey-patches `gpu_worker.HAS_TRITON = True` under a global `RLock`) with an override of upstream's `GPUWorker._validate_triton()` hook.   - Upstream vLLM …

### #28806 — [[Refactor][SpecDecode] Remove obsolete glm5_next_mtp, ptd_token_id, and legacy Qwen3 DSpark shims](https://github.com/vllm-project/vllm-ascend/pull/28806)
- **作者**: QwertyJack  **时间**: 2026-12-27 14:14 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  - **Purpose**: Remove three obsolete compatibility shims from `vllm_ascend/patch/platform/patch_speculative_config.py` that are already natively handled in both supported vLLM versions (`v0.35.0` and verified `main`):   1. `MTPModelTypes` `"glm5_next_mtp"` in…

### #28804 — [[Refactor][EPLB] Remove unused config monkey patches from patch_eplb](https://github.com/vllm-project/vllm-ascend/pull/28804)
- **作者**: QwertyJack  **时间**: 2026-12-27 14:13 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  - **Purpose**: Remove unused legacy config monkey-patching helpers from `vllm_ascend/patch/platform/patch_eplb.py`.   - Both supported vLLM versions (`v0.35.0` and verified `main`) already delegate EPLB configuration validation to `current_platform.check_and_…

### #28803 — [[Refactor][310P] Remove dead ar_speculator.prepare_decode_inputs patch](https://github.com/vllm-project/vllm-ascend/pull/28803)
- **作者**: QwertyJack  **时间**: 2026-12-27 14:12 CST
- **摘要**: ### What this PR does / why we need it?  - **Purpose**: Remove the dead `ar_speculator.prepare_decode_inputs = prepare_decode_inputs_cpu` binding in `vllm_ascend/patch/worker/patch_spec_decode_310.py`.   - In both supported vLLM versions (`v0.35.0` and verified `main`), `vllm.v1.worker.gpu.spec_deco…

### #28802 — [[Refactor][Worker] Remove obsolete Qwen3.5 MTP forward backport and dead GDN helper](https://github.com/vllm-project/vllm-ascend/pull/28802)
- **作者**: QwertyJack  **时间**: 2026-12-27 14:11 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  - **Purpose**: Remove the obsolete `Qwen3_5MultiTokenPredictor.forward` backport and a shadowed dead `_gdn_init_with_packed_weight` definition in `vllm_ascend/patch/worker/patch_qwen3_5.py`.   - Upstream `vllm/model_executor/models/qwen3_5_mtp.py` in both sup…

### #28801 — [[Refactor][Worker] Remove obsolete Qwen3-VL-MoE PP layer range patch](https://github.com/vllm-project/vllm-ascend/pull/28801)
- **作者**: QwertyJack  **时间**: 2026-12-27 14:10 CST
- **摘要**: ### What this PR does / why we need it?  - **Purpose**: Remove the obsolete `patch_qwen3_vl_moe_pp_layer_range` monkey patch in `vllm_ascend/patch/worker/patch_qwen3vl.py`. Upstream vLLM #42394 (commit `cee6751e548357478a9943cae5786062b7b95127`) is already present in both supported vLLM versions (`v…

### #28800 — [[Refactor][Worker] Remove obsolete ModelState.gather_mm_embeddings patch](https://github.com/vllm-project/vllm-ascend/pull/28800)
- **作者**: QwertyJack  **时间**: 2026-12-27 14:09 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  - **Purpose**: Remove the obsolete `ModelState.gather_mm_embeddings` monkey-patch wrapper in `vllm_ascend/patch/worker/patch_model_state.py`. Upstream vLLM #64435 (`if cur_query_start == cur_query_end: continue` in `EncoderRunner.gather_mm_embeddings`) is alr…

### #28799 — [[Refactor][Worker] Replace patch_worker_profiler with NPUWorker._validate_profiler_config](https://github.com/vllm-project/vllm-ascend/pull/28799)
- **作者**: QwertyJack  **时间**: 2026-12-27 14:08 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  - **Purpose**: Retire the obsolete `vllm_ascend/patch/worker/patch_worker_profiler.py` monkey patch now that upstream vLLM #65565 (`GPUWorker._validate_profiler_config`) is included in both supported vLLM versions (`v0.35.0` and verified `main`). - **Implemen…

### #28798 — [[Performance][310P] Skip identity scaling in softmax MoE routing](https://github.com/vllm-project/vllm-ascend/pull/28798)
- **作者**: ychy7001  **时间**: 2026-12-27 12:30 CST
- **标签**: module:tests, first-time-contributor
- **摘要**: ### What this PR does / why we need it?  **Purpose.** Avoid a redundant elementwise multiplication on the 310P softmax MoE routing path for small token batches. The scaling factor defaults to 1.0 and is also set to 1.0 when scaling is applied to the output instead.  **Implementation.** Check the exi…
