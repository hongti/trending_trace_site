# verl-project/verl-recipe — 动态追踪

> 生成时间: 2026-12-14 22:46 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl-recipe** 最近动态的中文摘要：

### 🛠️ Pull Requests (拉取请求)
近期共有 2 个与 **DeepEyes** 相关的修复 PR，主要解决了奖励判定和错误状态传递的问题：

*   **#202 [deepeyes] 修复：要求完整的评判结论后才给予奖励**
    *   **作者:** archted
    *   **亮点/修复:** 修复了奖励误判漏洞。此前系统会在整个回复中全局搜索 `CORRECT` 关键词，导致类似 "INCORRECT..." 的负面结论被错误识别为正面奖励。现调整为必须获得完整的评判结论后才授予积分。
*   **#201 [deepeyes] 修复：通过 tee 透传训练失败状态**
    *   **作者:** archted
    *   **亮点/修复:** 修复了训练失败状态被掩盖的问题。默认启动器通过 `tee` 管道输出日志，当训练实际失败但日志写入成功时，Bash 仍会返回状态码 0，导致调度器误判任务成功。此 PR 确保训练失败的状态能被正确传递和捕获。

### 💬 Issues (议题)
*   近期无公开的 Issue 活动。

### 🚀 Releases (版本发布)
*   近期无新版本发布记录。

---

## 🔀 Pull Requests

### #202 — [[deepeyes] fix: require a complete judge verdict before awarding credit](https://github.com/verl-project/verl-recipe/pull/202)
- **作者**: archted  **时间**: 2026-12-14 19:03 CST
- **摘要**: ### What does this PR do?  The DeepEyes judge prompt requests a single word. Searching the entire reply for `CORRECT` can turn a negative verdict into a positive reward. For example, `INCORRECT. The correct answer is 4.` receives 0.8 without a tool call and 2.0 with a tool call.  Match the full stri…

### #201 — [[deepeyes] fix: propagate training failures through tee](https://github.com/verl-project/verl-recipe/pull/201)
- **作者**: archted  **时间**: 2026-12-14 17:11 CST
- **摘要**: ## What does this PR change?  The default DeepEyes launcher pipes the trainer output through `tee`. When training fails but the log is written successfully, Bash returns 0 and a scheduler can mark the run as successful.  Enable `pipefail` so that a failed training process makes the launcher fail eve…
