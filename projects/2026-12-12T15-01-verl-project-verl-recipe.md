# verl-project/verl-recipe — 动态追踪

> 生成时间: 2026-12-12 23:01 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl-recipe** 近期动态的简洁摘要：

### 🛠️ Pull Requests (PR)
本阶段共有 2 个 PR 合入，主要聚焦于沙盒工具升级和 TPU 新增训练配方：

*   **PR #200: ReTool 沙盒工具新增 Daytona v2 后端支持** (作者: wilbeibi)
    *   **新特性**：为 ReTool 的 Daytona 沙盒工具引入了可选的（opt-in）Daytona v2 后端支持。
    *   **行为变更**：默认行为保持不变，依然使用 Daytona v0。若需启用 v2，需在配置中显式设置 `api_version: "v2"`。
*   **PR #199: 新增 Qwen3.8-2.4T-A95B DeepSWE RL 训练配方** (作者: jialei777)
    *   **新特性**：针对 TPU v7x 环境新增了 Qwen3.8-2.4T-A95B DeepSWE 强化学习（RL）训练配方。
    *   **配置亮点**：复用了 `deepswe_tpu/task_config.yaml`，新增运行脚本 `run_qwen3_8_2p4t_deepswe.sh`，Trainer 配置设定为 512。

### 🐛 Issues
*   近期暂无公开的 Issue 动态。

### 🚀 Releases
*   近期暂无新的版本发布。

---

## 🔀 Pull Requests

### #200 — [[retool] feat: opt-in Daytona v2 backend for the Daytona sandbox tool](https://github.com/verl-project/verl-recipe/pull/200)
- **作者**: wilbeibi  **时间**: 2026-12-12 06:59 CST
- **摘要**: ## Summary  Adds opt-in Daytona v2 support to the ReTool Daytona sandbox tool from #75. Daytona v0 stays the default and keeps its behavior; v2 is selected explicitly with `api_version: "v2"` in the tool config and reached through the normal `tool_config_path`.  - `retool/daytona_sandbox_tool.py`   …

### #199 — [[deepswe_tpu] Add Qwen3.8-2.4T-A95B DeepSWE RL recipe (TPU v7x)](https://github.com/verl-project/verl-recipe/pull/199)
- **作者**: jialei777  **时间**: 2026-12-12 04:18 CST
- **摘要**: ## Summary Adds the Qwen3.8-2.4T-A95B DeepSWE RL recipe (`deepswe_tpu/run_qwen3_8_2p4t_deepswe.sh`, reusing `deepswe_tpu/task_config.yaml`) for TPU v7x.  ## Configuration Highlights - **Trainer**: 512 TPU v7x chips (`1 × 8x8x8`, 128 hosts, 1,024 TensorCores), `EP=16`, `CP=8`, `FSDP efsdp=64`, chunke…
