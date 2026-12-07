# verl-project/verl-recipe — 动态追踪

> 生成时间: 2026-12-07 16:49 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl-recipe** 最近动态的中文摘要：

### 🔄 Pull Requests (PR)
*   **#193 [fully_async_policy] 将 Qwen3-30B-A3B Ascend FSDP 启动器迁移至 V1 separate_async**（作者：renjunying2）
    *   **重要变更**：将 Qwen3-30B-A3B 的 Ascend FSDP 启动器更新为使用 `verl.trainer.main_ppo` 以及 V1 版本的 `separate_async` trainer。
    *   **新特性与优化**：启用了 transfer queue（传输队列），并将 `num_warmup_batches` 参数设置为 0.8。同时支持自定义/放宽了模型路径的配置。

### 🐞 Issues
*   近期暂无公开的 Issue 动态。

### 🚀 Releases
*   近期暂无新的版本发布。

---

## 🔀 Pull Requests

### #193 — [[fully_async_policy] Migrate the Qwen3-30B-A3B Ascend FSDP launcher to V1 separate_async](https://github.com/verl-project/verl-recipe/pull/193)
- **作者**: renjunying2  **时间**: 2026-12-07 15:30 CST
- **摘要**: - Update the Qwen3-30B-A3B Ascend FSDP launcher to use `verl.trainer.main_ppo` with the V1 `separate_async` trainer. Enable the transfer queue and set `num_warmup_batches=0.8`. - Allow the model path, dataset paths, checkpoint directory, and training step count to be set through environment variable…
