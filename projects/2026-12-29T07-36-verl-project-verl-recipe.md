# verl-project/verl-recipe — 动态追踪

> 生成时间: 2026-12-29 15:36 CST

## AI 总结

以下是 **verl-project/verl-recipe** 仓库近期动态的中文摘要：

### 📥 Pull Requests (PR)
近期共有 3 个重要的 PR 合并，主要涉及**新特性引入**与**历史版本兼容性修复**：

1. **新特性：引入 DUCB 自适应数据采样 (#219)**
   - 作者：harrypotter1501
   - 为同步 GRPO 训练添加了 DUCB（Dynamic Minimax Regret Optimization）配方。该特性来源于被 ICLR 2027 接收的论文，能够在训练过程中自适应调整数据采样，以增强大模型后训练的鲁棒性。

2. **修复：FlowRL 配方版本锁定 (#218)**
   - 作者：BichengWang
   - 修复了 FlowRL 配方因 `load_reward_manager()` 接口参数变更导致无法启动的问题。通过将配方锁定至 `verl v0.6.1` 版本以恢复可用。

3. **修复：SPIN 训练流程修复 (#217)**
   - 作者：BichengWang
   - 修复了 SPIN 配方无法正常训练的问题。主要修复了 `need_reference_policy` 接口变更导致的启动报错，同步了参考模型，并在 DPO loss 中对 padding 进行了 mask 处理，同样将其适配至 `verl v0.6.1` 版本。

### 📋 Issues
近期暂无公开的 Issue 动态。

### 🚀 Releases
近期无新的版本发布。

---

## 🔀 Pull Requests

### #219 — [[recipe] feat: add DUCB adaptive data sampling for synchronous GRPO](https://github.com/verl-project/verl-recipe/pull/219)
- **作者**: harrypotter1501  **时间**: 2026-12-29 10:55 CST
- **摘要**: This PR adds the DUCB recipe from our paper [Dynamic Minimax Regret Optimization for Robust LLM Post-Training](https://arxiv.org/abs/2610.06329), accepted at ICLR 2027.  DUCB adaptively adjusts the training data mixture using feedback from sampled mini-batches. The recipe demonstrates its applicatio…

### #218 — [[flowrl] fix: pin the recipe to verl v0.6.1](https://github.com/verl-project/verl-recipe/pull/218)
- **作者**: BichengWang  **时间**: 2026-12-29 03:41 CST
- **摘要**: The FlowRL recipe can't start on the verl commit it pins by default:  ``` TypeError: load_reward_manager() takes 2 positional arguments but 3 were given ```  This pins it to v0.6.1, the only nearby release where I found it works:  | verl | Result | |---|---| | v0.6.0 | `'FlowRLActor' object has no a…

### #217 — [[spin] fix: make training run, sync the reference model and mask padding in the DPO loss](https://github.com/verl-project/verl-recipe/pull/217)
- **作者**: BichengWang  **时间**: 2026-12-29 03:40 CST
- **摘要**: SPIN currently can't train. On the verl commit it pins, it fails at startup (`need_reference_policy` now takes the config). On v0.6.1, the last release with the APIs it uses, it starts but makes no updates, because of three bugs in the recipe:  - **Every step crashes.** `update_actor_dpo` reads `met…
