# verl-project/verl-recipe — 动态追踪

> 生成时间: 2026-12-03 05:57 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl-recipe** 近期动态的中文摘要：

### 🛠️ Pull Requests (PR)
本期共有 3 个核心 PR，主要涉及平台适配迁移、配置清理与环境修复：

*   **PR #187：Qwen3-30B-A3B Ascend FSDP launcher 迁移至 V1 异步模式** (作者: renjunying2)
    *   **重要变更**：将 Ascend 平台上的 Qwen3-30B-A3B DAPO launcher 从旧版（V0）trainer 迁移至 `verl.trainer.main_ppo`。
    *   **新特性**：采用 `trainer.v1.trainer_mode=separate_async` 模式，启用了 transfer queue 并完成了相关参数配置，推进了 fully_async_policy 的实现。
*   **PR #186：DeepSWE TPU 35B 默认配置清理与统一** (作者: jialei777)
    *   **重要变更**：移除了冗余的 `deepswe_tpu/task_config_64k.yaml` 文件。
    *   **优化**：将 `deepswe_tpu/task_config.yaml` 作为 35B 和 397B launchers 以及 README 的单一默认 `TASK_CONFIG`，统一了配置管理。
*   **PR #185：修复 DeepSWE TPU agent-sandbox 控制器版本不匹配问题** (作者: wenjung2007)
    *   **Bug 修复**：原 README 指引安装的 agent-sandbox `v0.2.1` 仅提供 `v1alpha1` 接口，但镜像内的 sandbox 客户端需要 `v1beta1`。
    *   **新特性**：新增 `setup_agent_sandbox.sh` 脚本，用于安装支持 `v1beta1` 的 agent-sandbox 控制器，修复了环境配置问题。

### 📝 Issues
*   *近期无公开的 Issue 动态。*

### 🚀 Release
*   *近期未发布新的 Release 版本。*

---

## 🔀 Pull Requests

### #187 — [[fully_async_policy] Migrate the Qwen3-30B-A3B Ascend FSDP launcher to V1 separate_async](https://github.com/verl-project/verl-recipe/pull/187)
- **作者**: renjunying2  **时间**: 2026-12-02 16:38 CST
- **摘要**: Migrate the Qwen3-30B-A3B DAPO launcher on Ascend from the recipe’s V0 trainer to `verl.trainer.main_ppo` with `trainer.v1.trainer_mode=separate_async`.  - Enable the transfer queue, set the parameter sync interval to 2, and configure 0.75 warmup batches. The default training batch contains 32 promp…

### #186 — [[deepswe_tpu] Clean up 35B defaults and remove task_config_64k.yaml](https://github.com/verl-project/verl-recipe/pull/186)
- **作者**: jialei777  **时间**: 2026-12-02 14:55 CST
- **摘要**: ### Summary - **Remove `deepswe_tpu/task_config_64k.yaml`** and use `deepswe_tpu/task_config.yaml` as the single default `TASK_CONFIG` across both 35B and 397B launchers and README. - **Promote verified best 35B defaults** into `deepswe_tpu/run_qwen3_5_35b_deepswe.sh` so launch commands no longer ne…

### #185 — [[deepswe_tpu] fix: install an agent-sandbox controller that serves v1beta1, add setup_agent_sandbox.sh](https://github.com/verl-project/verl-recipe/pull/185)
- **作者**: wenjung2007  **时间**: 2026-12-02 08:01 CST
- **摘要**: ### What does this PR do? Section 4 of the DeepSWE README installs agent-sandbox `v0.2.1` (`manifest.yaml` + `extensions.yaml`). That release only serves `v1alpha1`, but the sandbox clients the image installs (pinned in uni-agent `docs/source/concepts/sandbox.md` and verl `examples/tpu/grpo/Dockerfi…
