# verl-project/verl-recipe — 动态追踪

> 生成时间: 2026-12-26 14:31 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl-recipe** 近期动态的中文摘要：

### 📦 Pull Requests (PR)
近期共有 2 个 PR，均由开发者 BichengWang 提交，主要聚焦于修复特定 recipe（配方）在对应 verl 版本下的运行兼容性及启动脚本问题：

*   **PR #215: [rep_exp] 修复数据准备并保留 DAPO 设置**
    *   **修复内容**：解决了 `rep_exp` recipe 在 README 指定的 verl commit 下运行时，三个任务均报错的问题（例如 `math` 任务因找不到 `verl.utils` 模块而失败）。同时，修复了通过 shell 脚本运行时未能保留 DAPO 设置的问题。
*   **PR #214: [entropy] 固定 verl v0.6.1 并修复启动脚本**
    *   **修复内容**：解决了 `entropy` recipe 无法启动的问题。此前该 recipe 被固定在某个旧 commit（`bcb6386`），但 verl 后续版本移除了其依赖的组件导致 `ImportError`（无法导入 `compute_reward`）。此 PR 将 verl 版本显式固定至 `v0.6.1`，并修复了启动脚本。

### 🐛 Issues
*   近期暂无公开的 Issue 动态。

### 🚀 Releases
*   近期暂无新的版本发布。

---

## 🔀 Pull Requests

### #215 — [[rep_exp] fix: repair data preparation and keep DAPO settings when run with sh](https://github.com/verl-project/verl-recipe/pull/215)
- **作者**: BichengWang  **时间**: 2026-12-26 11:36 CST
- **摘要**: Following the rep_exp README on its pinned verl commit, all three tasks run into a problem:  | Task | Problem | Fix | |---|---|---| | `math` | `math_dataset.py` fails with `No module named 'verl.utils.reward_score.math'` | Import from `math_reward`, its name in the pinned verl | | `gsm8k` | `gsm8k.p…

### #214 — [[entropy] fix: pin verl v0.6.1 and repair the launch scripts](https://github.com/verl-project/verl-recipe/pull/214)
- **作者**: BichengWang  **时间**: 2026-12-26 11:15 CST
- **摘要**: The entropy recipe can't start on the verl version it asks for. #86 pinned it to `bcb6386`, but verl had already removed what it needs:  ``` ImportError: cannot import name 'compute_reward' from 'verl.trainer.ppo.reward' ```  `rollout.mode=sync`, which every launch script sets, is also rejected ther…
