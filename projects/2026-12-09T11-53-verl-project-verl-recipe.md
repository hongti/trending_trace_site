# verl-project/verl-recipe — 动态追踪

> 生成时间: 2026-12-09 19:53 CST

## AI 总结

以下是 **verl-project/verl-recipe** 仓库近期动态的中文摘要：

### 🛠 Pull Requests (PR)
本周期内主要有两项针对 `deepswe_tpu` 的重要功能更新，均由作者 `ngu3` 提交：

* **PR #197：引入非阻塞式沙盒预热及资源管理优化**
  * **新特性**：新增可选的非阻塞、可配置深度的沙盒预热（sandbox prewarming）功能。
  * **修复与优化**：修复了 `SandboxWarmPool` 的分数步长记账问题，并引入了高水位驱逐熔断机制（high-water eviction fuse）以提升稳定性。此外，添加了兼容 `verl#8978+` 的双模式 `StreamingDatal`。
* **PR #196：35B 模型 Rollout 默认配置更新**
  * **新特性/变更**：替代了原有 PR #189，为 `deepswe_tpu` 提供了经过验证的 vLLM 0.34 服务默认配置。
  * **适用模型**：专门针对 Qwen3.5-35B-A3B 模型优化，默认采用 `4 x TP=2/EP=2`、融合 MoE 解码以及批量 RPA 的部署配置。

### 🐛 Issues
* 近期暂无公开的 Issue 动态。

### 🚀 Release
* 近期暂无新的版本发布。

---

## 🔀 Pull Requests

### #197 — [[deepswe_tpu] feat: opt-in non-blocking sandbox lookahead and fractional refill fix](https://github.com/verl-project/verl-recipe/pull/197)
- **作者**: ngu3  **时间**: 2026-12-09 03:10 CST
- **摘要**: ### Summary  Adds opt-in non-blocking configurable-depth sandbox prewarming, fractional-step `SandboxWarmPool` accounting, a high-water eviction fuse, and a dual-compatible `verl#8978+` `StreamingDataloaderAsync` adapter to `deepswe_tpu`.  When all new environment variables are unset or empty, defau…

### #196 — [[deepswe_tpu] feat: 35B rollout defaults (4xTP=2/EP=2, fused MoE decode, batched RPA)](https://github.com/verl-project/verl-recipe/pull/196)
- **作者**: ngu3  **时间**: 2026-12-09 03:10 CST
- **摘要**: ### Summary  Supersedes #189 (includes @wenxindongwork's commit with credit preserved).  Rollout-only update to `deepswe_tpu` shipping validated vLLM 0.34 serving defaults for Qwen3.5-35B-A3B (`4 x TP=2/EP=2`, `CUSTOM` batched-RPA attention, `QUANTIZE_ON_LOAD_PREFIXES=experts,shared_expert`, `MAX_NU…
