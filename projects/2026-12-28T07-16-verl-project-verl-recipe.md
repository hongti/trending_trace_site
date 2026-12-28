# verl-project/verl-recipe — 动态追踪

> 生成时间: 2026-12-28 15:16 CST

## AI 总结

# verl-recipe 仓库近期动态摘要

## 📋 Pull Request

**#216** — 作者: ngu3 | 2026-12-27

### 主要变更内容
针对 **35B TPU v7x recipe**（`deepswe_tpu` 目录）进行了修复与更新，使其在 `torchtitan#273/#283` 合并后能够开箱即用。具体修改包括：

1. **更新 TPU kernel 参数**：适配 TorchTitan #273/#283 的变更，修正 kernel kwargs 配置。
2. **设置 `SAVE_LAST_N_GDN=1`**：调整保存策略，仅保留最后一份检查点，减少存储开销。
3. **默认启用 custom sampler**：将自定义采样器设为默认选项，确保训练流程一致性。
4. **同步更新依赖与文档**：更新了 `REQUIRED_VERL.txt`（所需 verl 版本）和 `README.md`（使用说明），保证文档与脚本一致。

### 涉及文件
- `deepswe_tpu/run_qwen3_5_35b_deepswe.sh`
- `deepswe_tpu/REQUIRED_VERL.txt`
- `deepswe_tpu/README.md`

---

## 🐛 Issue
> 本周期内暂无 Issue 活动。

## 🏷️ Release
> 本周期内暂无 Release 活动。

---

**总结**：本期仅有 1 个 PR，核心是修复 35B TPU recipe 在 TorchTitan 上游变更后的兼容性问题，确保开箱即用，属于**维护性修复更新**。

---

## 🔀 Pull Requests

### #216 — [[deepswe_tpu] fix: update 35B TorchTitan #273/#283 TPU kernel kwargs, SAVE_LAST_N_GDN=1, and default custom sampler](https://github.com/verl-project/verl-recipe/pull/216)
- **作者**: ngu3  **时间**: 2026-12-27 15:29 CST
- **摘要**: ## Summary  Updates `deepswe_tpu/run_qwen3_5_35b_deepswe.sh`, `deepswe_tpu/REQUIRED_VERL.txt`, and `deepswe_tpu/README.md` so the 35B TPU v7x recipe runs cleanly out of the box on post-`torchtitan#273/#283` + `verl-hardware-plugin@main` (post-`#222`) + `verl#8978+` (zero unmerged upstream dependenci…
