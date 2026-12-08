# verl-project/verl-recipe — 动态追踪

> 生成时间: 2026-12-08 19:10 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl-recipe** 近期动态的中文摘要：

### 📌 Issue
- 近期无公开的 Issue 活动。

### 🔧 Pull Request
1. **新增 TPU 配方（#195）**
   - 作者：syangx39
   - 概要：为 **Qwen3.5-35B-A3B-Base** 模型新增 **TPU v7x** 平台的训练配方，使用 **DAPO-Math-17k** 数据集，上下文长度 8K。
   - 关联：作为 `verl` 项目 TPU Qwen3.5 启动器默认配置及 4K GSM8K FP8 文档的配套 PR。

2. **文档修复（#194）**
   - 作者：xiaobang2019
   - 概要：清理 `README.md` 中的配方索引表，移除指向不存在目录的四个条目：`fault_recover`、`flash_rl_ascend`、`r1_ascend` 和 `swe_agent`，确保文档与实际仓库内容一致。

### 🚀 Release
- 近期无 Release 发布。

**小结**：本次更新重点在于引入面向 TPU v7x 的大模型 RL 训练配方，并做了一次文档一致性维护。

---

## 🔀 Pull Requests

### #195 — [[dapo] feat: add TPU v7x Qwen3.5-35B-A3B-Base 8K DAPO-Math-17k recipe](https://github.com/verl-project/verl-recipe/pull/195)
- **作者**: syangx39  **时间**: 2026-12-08 12:31 CST
- **摘要**: ## Summary  Companion PR for the `verl` TPU Qwen3.5 launcher defaults and 4K GSM8K FP8 docs: https://github.com/verl-project/verl/pull/9105  Adds a TPU v7x recipe for **Qwen3.5-35B-A3B-Base** on **DAPO-Math-17k (8K response horizon, 200 steps)** inside the existing [`dapo/`](./dapo) directory, reusi…

### #194 — [docs: remove table rows for recipes that no longer exist](https://github.com/verl-project/verl-recipe/pull/194)
- **作者**: xiaobang2019  **时间**: 2026-12-07 20:05 CST
- **摘要**: The recipe index table in README.md references four recipes whose directories are absent from the repository: `fault_recover`, `flash_rl_ascend`, `r1_ascend`, and `swe_agent` (each link is `d`/REQUIRED_VERL.txt, all 404). Remove the dead table rows.  Also fix the `../README.md` link (line 31) — this…
