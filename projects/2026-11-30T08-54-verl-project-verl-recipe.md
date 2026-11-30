# verl-project/verl-recipe — 动态追踪

> 生成时间: 2026-11-30 16:54 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl-recipe** 近期动态的中文摘要：

### 🛠️ Pull Requests (PR)
*   **PR #184: [fully_async] 添加带有预算限制补足的可选组过滤功能**
    *   **作者**: volit10nzzzz | **时间**: 2026-11-29
    *   **重要变更**: 针对 V0 FullyAsync 方案，实现了 RFC #173 中提出的“完整组过滤”机制。该功能使 rollouter 能够在受预算限制的资源补充机制下，对采样组进行评估与过滤，有助于优化异步采样流程和资源管理。

### 🐛 Issues
*   *近期无 Issue 动态记录。*

### 🚀 Release
*   *近期无新版本发布记录。*

---

## 🔀 Pull Requests

### #184 — [[fully_async] Add optional group filtering with budget-bounded refill](https://github.com/verl-project/verl-recipe/pull/184)
- **作者**: volit10nzzzz  **时间**: 2026-11-29 20:31 CST
- **摘要**: ## Contribution  This PR implements the complete-group filtering proposed in [RFC #173](https://github.com/verl-project/verl-recipe/issues/173) for the V0 FullyAsync recipe. The rollouter evaluates each prompt group after reward scoring and before it enters the Trainer queue.  **Candidate budget** c…
