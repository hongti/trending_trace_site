# verl-project/verl — 动态追踪

> 生成时间: 2026-12-07 16:49 CST

## AI 总结

以下是 **verl-project/verl** 仓库最近动态的中文摘要：

### 🐛 Issues
近期主要报告了两个关于 `log-probs` 计算的准确性 Bug：
1. **Tilelang log-prob 核心函数异常 (#9087)**：在 NVIDIA 环境下，默认的 fused tilelang log-prob kernel 对约 21.6% 的 token 返回了大于 0 的 log-probs（通常应为负数），存在严重的数值计算错误。
2. **FSDP 下 temperature 处理不一致 (#9086)**：在非融合的 log-probs 计算中，bf16 logits 被一个经过 bf16 舍入的 temperature 除。当 temperature != 1 时，这会导致与 vLLM 的计算结果产生偏差。

### 🔧 Pull Requests
本周 PR 主要集中在关键 Bug 修复、框架升级以及针对 Ascend 硬件的适配优化：

**重要升级与重构**
*   **升级 SGLang 至 1.0.0 (#9078)**：将 SGLang rollout 依赖升级至 `1.0.0`，并在 torch 2.14 上统一了 cu130 依赖栈。
*   **【破坏性变更】移除 BSHD 执行分支 (#9077)**：从训练引擎中清理并移除了所有非 `use_remove_padding` (BSHD) 的执行分支，简化了代码逻辑。

**关键 Bug 修复**
*   **修复增量权重同步导致的权重损坏 (#9088)**：修复了 `delta_loader.py` 在进行稀疏 delta 权重同步时的两个“静默权重损坏”Bug，确保未修改的权重在 transform 和 fill_ 加载器中保持不变。
*   **修复 Qwen3.5 系列模型适配问题 (#9080)**：扩展 monkey patch 以支持 Qwen3.5 和 Qwen3.5-MoE 的纯文本模型类型 (`qwen3_5_text` 等)，并正确传递打包的 `cu_seqlens`。
*   **修复配置覆盖问题 (#9081)**：在 `update_model_config` 中支持递归合并字典字段，并初始化缺失的深拷贝字典属性。
*   **修复 vLLM 权重同步检查限制 (#9079)**：取消了 `_use_mtp_drafter_weight_sync()` 对 `skip_mtp_completeness_check` 的限制，使所有未量化的分桶基础权重同步都能跳过逐桶完整性检查。

**Ascend 硬件与 CI/CD 优化**
*   **Ascend 适配与优化**：修复了在 Ascend FIA graph replay 时 causal masks 丢失的问题 (#9084)；将 v0.10.0 Ascend 镜像中的 MindSpeed-Bridge 升级至 26.3.0_v0.5.0 (#9085)。
*   **CI 维护**：测试新的 Ascend 集群 (#9082)，并优化 Ascend 覆盖率 artifacts 的存储策略以减少空间占用 (#9083)。

### 🚀 Release
*   近期暂无新的版本发布记录。

---

## 🐛 Issues

### #9087 — [fused tilelang log-prob kernel (default on nvidia) returns log-probs above 0 for 21.6% of tokens](https://github.com/verl-project/verl/issues/9087)
- **作者**: devanshi-code18  **时间**: 2026-12-07 16:09 CST
- **摘要**: ### System Info  verl v0.10.0 (769b3e60), vllm 0.34.0, torch 2.14.0+cu130, transformers 5.18.0, tilelang 0.1.15, 1x H100 80GB HBM3. Env from verl's uv.lock (`uv run --frozen --extra vllm --extra fsdp`) in `verlai/verl:uv.cu130.dev5`. Measured on v0.10.0. Not re-measured on main; main 4f35088d keeps …

### #9086 — [[fsdp] non-fused log-probs divide bf16 logits by a bf16-rounded temperature, so they differ from vllm's at temperature != 1](https://github.com/verl-project/verl/issues/9086)
- **作者**: devanshi-code18  **时间**: 2026-12-07 16:03 CST
- **摘要**: ### System Info  verl main 4f35088d (code below). The repro runs the same tensor expression outside verl: Apple M-series (MPS), PyTorch 2.15.0, Transformers 5.26.0. No GPU training run with this config.  ### Information  - [ ] The official example scripts - [x] My own modified scripts  ### Tasks  - …

## 🔀 Pull Requests

### #9088 — [[rollout, sglang, ckpt] fix: preserve untouched weights across transform and fill_ loaders in delta_loader](https://github.com/verl-project/verl/pull/9088)
- **作者**: ca1tshame  **时间**: 2026-12-07 16:33 CST
- **摘要**: ### What does this PR do?  Fixes #9065.  Fixes two silent weight-corruption bugs in `verl/workers/rollout/sglang/utils/delta_loader.py` during sparse (`encoding="indices"`) delta weight syncs:  1. **Multi-stage transform loaders (e.g., Mamba `A = -exp(A_log)` via SGLang's `composed_weight_loader`)**…

### #9085 — [[docker] chore: bump MindSpeed-Bridge to 26.3.0_v0.5.0 in v0.10.0 Ascend images](https://github.com/verl-project/verl/pull/9085)
- **作者**: jackon-creator  **时间**: 2026-12-07 16:03 CST
- **摘要**: ### What does this PR do?  Bump the MindSpeed-Bridge clone branch from `26.2.0_v0.5.0` to `26.3.0_v0.5.0` in the three v0.10.0 Ascend Dockerfiles added by #9029:  - `docker/ascend/Dockerfile.ascend_9.2.1_a2_v0.10.0` - `docker/ascend/Dockerfile.ascend_9.2.1_a3_v0.10.0` - `docker/ascend/Dockerfile.asc…

### #9084 — [[vllm, hardware] fix: preserve causal masks on Ascend FIA graph replay](https://github.com/verl-project/verl/pull/9084)
- **作者**: Mengyuyang  **时间**: 2026-12-07 15:09 CST
- **摘要**: ### What does this PR do?  Keep the native FIA implementation when vLLM-Ascend exposes `FIAParamProvider`. On the affected stack, the legacy verl shim dropped the causal mask when capturing a FULL graph with one query token per request. A real adaptive DSpark replay used eight query tokens while ret…

### #9083 — [[ci] fix: reduce retained storage for Ascend coverage artifacts](https://github.com/verl-project/verl/pull/9083)
- **作者**: lxb007981  **时间**: 2026-12-07 15:00 CST
- **标签**: Ascend
- **摘要**: ### What does this PR do?  Keep the combined coverage archive local to the aggregation job. Continue publishing the precision map, matching source snapshot, and index for 14 days for PR test recommendations.  Delete temporary workload archives across all attempts after every workload succeeds and a …

### #9082 — [[ci] chore: test new Ascend clusters](https://github.com/verl-project/verl/pull/9082)
- **作者**: lxb007981  **时间**: 2026-12-07 14:51 CST
- **标签**: Ascend
- **摘要**: ### What does this PR do?  [ci] chore: test new Ascend clusters  ### Checklist Before Starting  - [ ] Search for similar PRs. Paste at least one query link here: ... - [ ] Format the PR title as `[{modules}] {type}: {description}` (This will be checked by the CI)   - `{modules}` include `fsdp`, `meg…

### #9081 — [[cfg, model] fix: support recursive nested dict overrides in update_model_config](https://github.com/verl-project/verl/pull/9081)
- **作者**: SelfDLer  **时间**: 2026-12-07 14:23 CST
- **摘要**: ### What does this PR do?  Support recursive merging of dict-valued fields and initialization of `None`/missing attributes with deep-copied dicts in `update_model_config`.  Previously, `update_model_config` assumed any `dict` override always targeted a sub-config object with attributes (`getattr` + …

### #9080 — [[fsdp, models] fix: pass packed cu_seqlens for Qwen3.5 / Qwen3.5-MoE and patch text-only model types](https://github.com/verl-project/verl/pull/9080)
- **作者**: arun-elr  **时间**: 2026-12-07 14:10 CST
- **摘要**: Fixes #9063.  - extend `apply_monkey_patch` and `patch_qwen3_5_linear_attention` to cover `qwen3_5_text` and `qwen3_5_moe_text` alongside `qwen3_5` and `qwen3_5_moe` - mark patched Qwen3.5 / Qwen3.5-MoE models with `_verl_accepts_packed_cu_seqlens` and add `supports_packed_cu_seqlens` (used in `FSDP…

### #9079 — [[rollout, vllm] fix: disable per-bucket completeness checks for all bucketed base-weight syncs](https://github.com/verl-project/verl/pull/9079)
- **作者**: SelfDLer  **时间**: 2026-12-07 11:49 CST
- **摘要**: ### What does this PR do?  Remove the `self._use_mtp_drafter_weight_sync()` restriction on `skip_mtp_completeness_check` in `vLLMColocateWorkerExtension.update_weights_from_ipc` so that **all** unquantized bucketed base-weight syncs disable per-call completeness checks across `BucketedWeightReceiver…

### #9078 — [[sglang, rollout, ci] feat: upgrade sglang to 1.0.0 and unify cu130 wheelhouse on torch 2.14](https://github.com/verl-project/verl/pull/9078)
- **作者**: wuxibin89  **时间**: 2026-12-07 11:33 CST
- **摘要**: ### What does this PR do?  Upgrade the SGLang rollout dependency to `sglang==1.0.0` (with `torch==2.14.1`, `torchvision==0.29.1`, `transformers==5.18.0`), unify the cu130 dependency stack onto a single `verl-wheelhouse` (`cu130/torch2.14`) by removing the legacy `native-cu130torch213` extra, and ada…

### #9077 — [[BREAKING][fsdp, megatron, veomni, worker, ci] refactor: remove non-use_remove_padding BSHD branches from engines](https://github.com/verl-project/verl/pull/9077)
- **作者**: wuxibin89  **时间**: 2026-12-07 10:44 CST
- **摘要**: ### What does this PR do?  Follows up on #8944 by removing all non-`use_remove_padding` (BSHD) execution branches across training engines in `verl/workers/engine/` and cleaning up remaining BSHD / `RM_PAD=False` / `USE_REMOVE_PADDING=False` CI workflows and e2e test scripts so that all engines exclu…
