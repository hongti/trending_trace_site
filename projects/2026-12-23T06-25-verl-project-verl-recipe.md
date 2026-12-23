# verl-project/verl-recipe — 动态追踪

> 生成时间: 2026-12-23 14:25 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl-recipe** 近期的动态摘要：

### 📥 Pull Requests (PR)
* **#210 新增 VeOmni GRPO 的 LoGRA 训练配方**
  * **作者**: yue-zeng-yue
  * **新特性**: 引入了一个独立的 LoGRA 配方，支持在 VeOmni 和 FSDP2 框架下结合 RowAdam 进行全参数 GRPO 训练。该实现回应了 verl 主仓库 #9302 中的讨论与建议。

### 🐛 Issues
* 近期暂无公开的 Issue 动态。

### 🚀 Releases
* 近期暂无新版本发布。

---

## 🔀 Pull Requests

### #210 — [[logra] feat: add LoGRA with RowAdam for VeOmni GRPO](https://github.com/verl-project/verl-recipe/pull/210)
- **作者**: yue-zeng-yue  **时间**: 2026-12-22 14:35 CST
- **摘要**: ## Summary  This adds a standalone LoGRA recipe for full-parameter GRPO with VeOmni and FSDP2, following the [suggestion on verl#9302](https://github.com/verl-project/verl/pull/9302#issuecomment-7900446739).  The recipe implements the gradient sketch and [RowAdam update](https://arxiv.org/html/2610.…
