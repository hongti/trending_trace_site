# verl-project/verl-recipe — 动态追踪

> 生成时间: 2026-12-22 14:58 CST

## AI 总结

以下是 **verl-project/verl-recipe** 仓库近期动态的简洁摘要：

### 📋 Issue 动态
本周期内暂无 Issue 相关活动。

### 🔧 Pull Request 动态
- **#210 [logra] feat: add LoGRA with RowAdam for VeOmni GRPO**（作者: yue-zeng-yue）
  - **新特性**：新增了一个独立的 LoGRA 训练方案，用于支持基于 **VeOmni** 和 **FSDP2** 的**全参数 GRPO** 训练，并引入了 RowAdam 优化器。
  - **背景**：该实现参考了 verl 主仓库中 PR #9302 的相关讨论与建议。

### 🚀 Release 动态
本周期内未发布新版本（Release）。

---

## 🔀 Pull Requests

### #210 — [[logra] feat: add LoGRA with RowAdam for VeOmni GRPO](https://github.com/verl-project/verl-recipe/pull/210)
- **作者**: yue-zeng-yue  **时间**: 2026-12-22 14:35 CST
- **摘要**: ## Summary  This adds a standalone LoGRA recipe for full-parameter GRPO with VeOmni and FSDP2, following the [suggestion on verl#9302](https://github.com/verl-project/verl/pull/9302#issuecomment-7900446739).  The recipe implements the gradient sketch and [RowAdam update](https://arxiv.org/html/2610.…
