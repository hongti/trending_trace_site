# verl-project/verl-recipe — 动态追踪

> 生成时间: 2026-12-17 14:26 CST

## AI 总结

以下是基于提供的信息对 GitHub 仓库 **verl-project/verl-recipe** 近期动态的中文摘要：

### Pull Request (拉取请求)
* **PR #205: [deepswe_tpu] 新增 verl#8978+ StreamingDataloader sandbox lookahead adapter**
  * **作者**: ngu3 | **时间**: 2026-12-16
  * **主要内容**: 该 PR 增加了一个新的数据流预取/前瞻适配器。它是根据代码审查反馈从 #197 PR 中拆分出来的（且依赖于 #197 作为基础）。其核心原因是 `DeepSWEStreamingDataloaderAsync` 依赖于 `nonblock`、`wait_on_prime`、`default_max_handed_out` 以及 `exhausted_except` 等机制。

### Issue (议题)
* 近期暂无相关动态。

### Release (版本发布)
* 近期暂无相关版本发布。

---

## 🔀 Pull Requests

### #205 — [[deepswe_tpu] feat: add verl#8978+ StreamingDataloader sandbox lookahead adapter](https://github.com/verl-project/verl-recipe/pull/205)
- **作者**: ngu3  **时间**: 2026-12-16 16:48 CST
- **摘要**: ## Summary  Split out from #197 per review feedback (stacked on #197 because `DeepSWEStreamingDataloaderAsync` relies on the `nonblock`, `wait_on_prime`, `default_max_handed_out`, and `exhausted_exceptions` parameters added to `sandbox_lookahead.py` in #197).  Adds dataloader-side GKE sandbox lookah…
