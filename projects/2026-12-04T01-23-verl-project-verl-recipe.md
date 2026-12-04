# verl-project/verl-recipe — 动态追踪

> 生成时间: 2026-12-04 09:23 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl-recipe** 近期动态的中文摘要：

### 📝 Issue (议题)
* 近期无 Issue 动态。

### 🔀 Pull Request (合并请求)
近期共有 2 项 PR，均集中在 `deepswe_tpu` 环境下的性能优化与新特性引入：

* **PR #189: 新增 35B 模型的 ROLLOUT_TP1 模式**
  * **亮点**：引入了可选的 `ROLLOUT_TP1=True` 配置。
  * **重要变更**：在 `2x2x1` 架构的主机上，以 8 个 TP=1 的 vLLM rollout 引擎（每个 TensorCore 对应一个）替代默认的 4 x TP 配置，并支持 FP8 零拷贝专家同步，旨在提升 TPU 上的运行效率。
* **PR #188: 优化沙盒预热时机**
  * **亮点**：引入了可选的 `VERL_EARLY_SANDBOX_WARM=1` 配置。
  * **重要变更**：将 GKE 沙盒的预热启动时机提前至 dataloader（数据加载器）初始化阶段。此举使得 Pod 调度与镜像拉取过程能够与训练/异步预热批次的准备时间重叠，从而有效缩短整体等待时间。

### 🚀 Release (版本发布)
* 近期无 Release 发布。

---

## 🔀 Pull Requests

### #189 — [[deepswe_tpu] feat: opt-in ROLLOUT_TP1 (8 x TP=1 engines per host with FP8 zero-copy expert sync) on 35B](https://github.com/verl-project/verl-recipe/pull/189)
- **作者**: wenxindongwork  **时间**: 2026-12-04 04:15 CST
- **摘要**: ## Summary  Adds an opt-in `ROLLOUT_TP1=True` mode to `deepswe_tpu/run_qwen3_5_35b_deepswe.sh`. It runs 8 x TP=1 vLLM rollout engines per `2x2x1` host (one per TensorCore) instead of the default 4 x TP=2, and receives the routed experts zero-copy in FP8 during weight sync. The PR also adds two optio…

### #188 — [[deepswe_tpu] feat: start sandbox warming at dataloader init (opt-in VERL_EARLY_SANDBOX_WARM)](https://github.com/verl-project/verl-recipe/pull/188)
- **作者**: wenjung2007  **时间**: 2026-12-03 08:26 CST
- **摘要**: ## Summary  Opt-in `VERL_EARLY_SANDBOX_WARM=1`: start warming the GKE sandboxes for the first training batch and the async warm-up batch at **dataloader init**, so pod scheduling and image pulls overlap trainer setup and vLLM startup instead of blocking after them. Default behavior is unchanged.  To…
