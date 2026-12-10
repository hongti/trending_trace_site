# verl-project/verl-recipe — 动态追踪

> 生成时间: 2026-12-10 22:46 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl-recipe** 近期的动态摘要：

### 🔀 Pull Request (PR)
*   **PR #198: 为树前缀复用执行器添加 GDN 延续状态** (`feat(tpr): add GDN continuation state to the tree prefix reuse executor`)
    *   **作者**: liningl | **时间**: 2026-12-10
    *   **重要变更/新特性**: 扩展了 TPR（Tree Prefix Reuse）单卡树执行器（涵盖 Push / VisitLeaf / Pop 操作），将其从仅支持密集 KV（dense KV-only）升级为支持多种延续状态类型的注册表。
    *   **亮点**: 此更新使得包含 GatedDeltaNet (GDN) 层的混合模型能够有效复用共享前缀，进一步提升了复杂混合模型架构的推理/训练效率与灵活性。

### 💬 Issue
*   近期暂无公开的 Issue 动态。

### 🏷️ Release
*   近期暂无新版本发布。

---

## 🔀 Pull Requests

### #198 — [feat(tpr): add GDN continuation state to the tree prefix reuse executor](https://github.com/verl-project/verl-recipe/pull/198)
- **作者**: liningl  **时间**: 2026-12-10 14:35 CST
- **摘要**: Extend the TPR single-card tree executor (Push / VisitLeaf / Pop) from dense KV-only to a registry of continuation state types, so a hybrid model with GatedDeltaNet layers can reuse a shared prefix without recomputing it per branch.  Registry and state containers: - state_strategies.py: PrefixStateS…
