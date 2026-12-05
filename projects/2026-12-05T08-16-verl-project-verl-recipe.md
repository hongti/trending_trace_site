# verl-project/verl-recipe — 动态追踪

> 生成时间: 2026-12-05 16:16 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl-recipe** 最近的动态摘要：

### 🛠️ Pull Request (PR) 动态
本期共有 2 个 PR，主要围绕 **DeepSWE TPU** 环境下的内核优化与配置重构：

*   **#192 [deepswe_tpu] 397B 模型默认启用融合 MoE 解码内核与批量 RPA**
    *   **作者**: wenxindongwork
    *   **重点变更**: 针对千亿级模型（Qwen3.5-397B），更新了运行脚本（`run_qwen3_5_397b_deepswe.sh`）。在 rollout（生成）阶段默认开启了 vllm-torchtpu 的两项重要内核特性：**fused MoE decode kernel**（融合 MoE 解码内核）和 **batched RPA**，以提升大规模模型在 TPU 上的推理与训练效率。
*   **#191 [deepswe_tpu] 35B 模型内核配置迁移至 engine_kwargs**
    *   **作者**: jialei777
    *   **重点变更**: 针对 Qwen3.5-35B-A3B 模型的 DeepSWE TPU 配方进行了重构。将原先通过 `TT_*` 环境变量设置的 TorchTitan 内核调优参数，统一迁移到了 `engine_kwargs` 配置项中。这一改动提升了脚本配置的规范性，使其更好地复现 TorchTitan 上游的配置标准。

### 📌 Issue 动态
*   本期暂无公开的 Issue 动态。

### 🚀 Release 动态
*   本期暂无新的版本发布。

---

## 🔀 Pull Requests

### #192 — [[deepswe_tpu] 397B: default the rollout to the fused MoE decode kernel and batched RPA](https://github.com/verl-project/verl-recipe/pull/192)
- **作者**: wenxindongwork  **时间**: 2026-12-05 08:37 CST
- **摘要**: Stacked on #183 (it includes #183's three commits); only the last commit, b4b444d, is new here.  ### What  `deepswe_tpu/run_qwen3_5_397b_deepswe.sh` now turns on two vllm-torchtpu kernels in the rollout by default:  | Knob | New default | Effect | |---|---|---| | `FUSED_MOE_DECODE_KERNEL` | `1` | Ro…

### #191 — [[deepswe_tpu] Move 35B TorchTitan kernel knobs from TT_* env vars to engine_kwargs config](https://github.com/verl-project/verl-recipe/pull/191)
- **作者**: jialei777  **时间**: 2026-12-05 04:11 CST
- **摘要**: ### What does this PR do?  Moves the Qwen3.5-35B-A3B DeepSWE TPU recipe's TorchTitan kernel tuning from `TT_*` environment variables to TorchTitan config, so the recipe reproduces the torchtitan PR-stack numbers without any `TT_*` env vars, and documents exactly which TorchTitan / plugin refs the im…
