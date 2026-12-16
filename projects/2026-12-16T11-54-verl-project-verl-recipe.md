# verl-project/verl-recipe — 动态追踪

> 生成时间: 2026-12-16 19:54 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl-recipe** 最近的动态摘要：

### 🛠️ Pull Requests (PR)
* **PR #205** `[deepswe_tpu] feat: add verl#8978+ StreamingDataloader sandbox lookahead adapter` (作者: ngu3)
  * **新特性**：为 `DeepSWEStreamingDataloaderAsync` 引入了沙盒前视适配器，旨在提升数据流加载的效率与并发处理能力。
  * **变更背景**：该 PR 是根据代码审查反馈从 PR #197 中拆分出来的独立模块，其底层逻辑依赖于 `nonblock`、`wait_on_prime`、`default_max_handed_out` 等异步数据加载机制。

### 💬 Issues
* 近期暂无公开的 Issue 动态。

### 🚀 Releases
* 近期暂无新版本发布。

---

## 🔀 Pull Requests

### #205 — [[deepswe_tpu] feat: add verl#8978+ StreamingDataloader sandbox lookahead adapter](https://github.com/verl-project/verl-recipe/pull/205)
- **作者**: ngu3  **时间**: 2026-12-16 16:48 CST
- **摘要**: ## Summary  Split out from #197 per review feedback (stacked on #197 because `DeepSWEStreamingDataloaderAsync` relies on the `nonblock`, `wait_on_prime`, `default_max_handed_out`, and `exhausted_exceptions` parameters added to `sandbox_lookahead.py` in #197).  Adds dataloader-side GKE sandbox lookah…
