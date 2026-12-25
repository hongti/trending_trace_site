# verl-project/verl-recipe — 动态追踪

> 生成时间: 2026-12-25 14:48 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl-recipe** 近期动态的中文摘要：

### 🛠️ Pull Requests (PR)
近期共有 2 个重要的功能性 PR，均聚焦于优化模型生成与采样策略：

1. **#213 [dapo] 新增离线响应预算探针**
   * **作者**: WenzheWang
   * **变更亮点**: 为 DAPO 引入了一个离线的 response-budget probe。
   * **背景与修复**: 标准的 DAPO rollout dump 是在动态采样后写入的，这会导致其样本数据夸大包含正确性信号的候选组数量，且仅靠解码文本会丢失部分信息。该探针旨在解决这一评估偏差问题。

2. **#212 新增 GenCache 响应前缀复用配置**
   * **作者**: sunsunsun98
   * **变更亮点**: 添加了 `generate_cache/` 目录并更新了 recipe 索引，引入了 GenCache 配方。
   * **背景与特性**: 这是一个针对 veRL 0.8 版本的实验性单轮 GRPO 配方，支持在多个训练 epoch 之间复用响应前缀，有助于提升 rollout 阶段的计算效率。

### 📝 Issues
* 近期暂无公开的 Issue 动态。

### 🚀 Release
* 近期暂无新的版本发布记录。

---

## 🔀 Pull Requests

### #213 — [[dapo] feat: add an offline response-budget probe](https://github.com/verl-project/verl-recipe/pull/213)
- **作者**: WenzheWang  **时间**: 2026-12-25 00:18 CST
- **摘要**: ## Motivation  The standard DAPO rollout dump is written after dynamic sampling. A sample from that dump can overstate how many candidate groups carry a correctness signal. Decoded text alone also loses the original token boundaries needed to compare two response budgets.  ## Changes  - Add an opt-i…

### #212 — [feat(generate_cache): add GenCache response prefix reuse recipe for GRPO rollouts](https://github.com/verl-project/verl-recipe/pull/212)
- **作者**: sunsunsun98  **时间**: 2026-12-24 20:58 CST
- **摘要**: ## Summary  This PR adds `generate_cache/` and updates the recipe index with GenCache, an experimental single-turn GRPO recipe for reusing response prefixes across training epochs. It targets veRL 0.8.0 through the agent loop manager and single-turn agent extension points.  - **Opt-in reuse.** The c…
