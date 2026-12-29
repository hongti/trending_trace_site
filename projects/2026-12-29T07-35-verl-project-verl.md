# verl-project/verl — 动态追踪

> 生成时间: 2026-12-29 15:35 CST

## AI 总结

# verl-project/verl 仓库动态摘要（2026-12-29）

## Issue
无近期 Issue 活动。

## Pull Request
本批次共 10 个 PR，主要围绕 V1 trainer、rollout 稳定性与 NPU 硬件路径优化展开。

### 新特性
- **#9624 V1 `separate_async` 支持 slack refill 顺序**：为 V1 异步采样器新增可选 `refill_order: slack`（默认仍为 `fifo`），允许在 drop 策略下按 slack 优先级补充 prompt 组，提升样本利用效率。
- **#9622 同物理 NPU 的 HIXL 设备传输走缓存 IPC**：在 `HixlEngine` 中将同节点、同物理 NPU 的跨进程 device-to-device 传输路由至缓存的 `torch_npu` IPC 通道，属于 RFC #8919 Phase 1 的后续工作，旨在降低拷贝开销。

### 关键修复
- **#9619 `score_centering_auto_correction` 的 NaN 梯度泄漏**：当 `support_complete=True` 行存在被 `top_p`/`top_k` 排除的 `-inf` slot 时，未被选中的近似分支会引入 NaN 梯度，现已修复。
- **#9621 多轮 rollout 首个 stop token 未被尊重**：模板渲染出 `<|im_end|>` 这类组合 stop（如 `` 与 `<|im_end|>` 同为 stop）时，Continuous Token 检查会误判通过，导致生成未在第一个 stop ID 处停止；现已按首个 stop token 截断。
- **#9620 vLLM `abort_request` 报 "not found"**：外部传入的 request ID 与 vLLM 内部 `request_states` 键不一致，定向 abort 失败；现已解析外部 ID 并正确匹配。
- **#9618 注册 rollout 服务器时丢失 Prometheus 配置**：Ray 临时目录变更导致 discovery 路径被重建，覆盖节点原有 Prometheus 设置；现已保留每节点配置。
- **#9617 重复原生工具名冲突**：同一 YAML 中存在同名 dispatch（如 search 工具 + search 爬虫）会让模型看到两套 schema 却只能命中一个，现已提前拒绝。
- **#9616 `RayResourcePool.get_placement_groups()` 首次返回未排序**：缓存逻辑只对 `pgs` 排序却返回原始列表，首次调用得到未按 node IP 排序的 placement groups；已修正为返回排序后的缓存对象。
- **#9625 `omega_conf_to_dataclass` 丢失插值上下文**：转换显式 dataclass 类型时未保留根/相对插值，错误信息也缺失完整路径；现已保留插值上下文。

### 文档
- **#9623 中文文档自动翻译为英文**：对 `docs\ascend_tutorial\zh` 下 7 个文件做自动中译英（标题标注 10 files）。

## Release
无近期 Release。

### 总体观察
本批次无版本发布，PR 集中在三类工作：
1. **V1 异步采样器与 trainer 数值稳定性**（#9624、#9619）；
2. **rollout / vLLM 在多轮、工具调用、监控、abort 等路径上的若干边界修复**（#9617–#9621）；
3. **NPU 硬件同卡 IPC 传输优化与配置/控制器健壮性**（#9622、#9616、#9625）。

值得重点关注的是 **#9624（slack refill）** 与 **#9622（NPU IPC 缓存路由）**，二者分别代表 V1 采样能力与国产硬件性能路径上的增量推进。

---

## 🔀 Pull Requests

### #9625 — [[cfg] fix: preserve interpolation context in omega_conf_to_dataclass](https://github.com/verl-project/verl/pull/9625)
- **作者**: Gavin-Meng  **时间**: 2026-12-29 15:24 CST
- **摘要**: ### What does this PR do?  Preserve root and relative interpolations when `omega_conf_to_dataclass` converts a nested `DictConfig` with an explicit dataclass type. This also keeps the full path in errors and custom resolvers, including list indices such as `items[2].hidden_size`.  For example, conve…

### #9624 — [[trainer, cfg, doc] feat: slack-ordered refill for V1 separate_async](https://github.com/verl-project/verl/pull/9624)
- **作者**: cr-gao  **时间**: 2026-12-29 15:02 CST
- **摘要**: ### What does this PR do?  Adds an opt-in refill order for the V1 `separate_async` sampler, `trainer.v1.separate_async.refill_order: slack`. The default (`fifo`) is unchanged.  Under `drop`, a prompt group dispatched in step `d` can be trained until the batch of step `d + max_off_policy_threshold - …

### #9623 — [[doc] feat: Auto-translate Chinese docs to English 2026-12-27 (10 files)](https://github.com/verl-project/verl/pull/9623)
- **作者**: zery00568  **时间**: 2026-12-29 14:53 CST
- **摘要**: ### What does this PR do?  Auto-translate Chinese docs to English 2026-12-27 (7 files) for docs\ascend_tutorial\zh   ### Checklist Before Starting  - [ ] Search for similar PRs. Paste at least one query link here: ... - [ ] Format the PR title as `[{modules}] {type}: {description}` (This will be che…

### #9622 — [[ckpt, hardware] feat: route same-physical-NPU HIXL device transfers via cached torch_npu IPC](https://github.com/verl-project/verl/pull/9622)
- **作者**: wanhaozhang  **时间**: 2026-12-29 14:30 CST
- **摘要**: ### What does this PR do?  Follow-up to #9560 under RFC #8919 (Phase 1). Routes same-node, same-physical-NPU, cross-process device-to-device transfers in `HixlEngine` through a cached `torch_npu` IPC view instead of HIXL `UB_D2D` (`ub_ctp`) loopback.  - **Why:** In colocated RL deployments on Ascend…

### #9621 — [[rollout] fix: respect the first stop token in multi-turn checks](https://github.com/verl-project/verl/pull/9621)
- **作者**: Gavin-Meng  **时间**: 2026-12-29 13:59 CST
- **摘要**: ### What does this PR do?  Fix a false pass in the Continuous Token check for multi-turn rollouts. When a template renders `<|im_end|><|endoftext|>` and both IDs are stops, generation ends at the first one. The checker simulated both tokens and reported 12 exact matches even though the default build…

### #9620 — [[rollout, vllm] fix: resolve external request IDs for targeted aborts](https://github.com/verl-project/verl/pull/9620)
- **作者**: AdaAibaby  **时间**: 2026-12-29 13:55 CST
- **摘要**: ### What does this PR do?  Fix `vLLMHttpServer.abort_request()` reporting “not found” for a live request. The ID passed to `generate()` is external to vLLM, while `request_states` is keyed by internal IDs that vLLM can randomize. A lookup in that table can miss the target or select an unrelated requ…

### #9619 — [[algo, trainer] fix: prevent NaN gradients from unselected approximate branch in score_centering_auto_correction](https://github.com/verl-project/verl/pull/9619)
- **作者**: ysnlly  **时间**: 2026-12-29 13:50 CST
- **摘要**: ## Summary  Fixes a `NaN` gradient leak in `score_centering_auto_correction` (`verl/trainer/ppo/score_centering.py`) when `support_complete=True` rows contain `-inf` excluded slots (from `top_p`/`top_k` sampling truncation), and hardens `score_centering_correction` against `-inf` slots in both `samp…

### #9618 — [[rollout] fix: preserve Prometheus settings when adding targets](https://github.com/verl-project/verl/pull/9618)
- **作者**: Gavin-Meng  **时间**: 2026-12-29 13:19 CST
- **摘要**: ### What does this PR do?  Preserve each node's Prometheus configuration when registering rollout servers. Ray derives its discovery path from its temporary directory. Rebuilding the configuration on each registration can lose that path, unrelated scrape jobs, and labels on existing targets. Concurr…

### #9617 — [[tool] fix: reject duplicate native tool names before rollout](https://github.com/verl-project/verl/pull/9617)
- **作者**: Gavin-Meng  **时间**: 2026-12-29 12:27 CST
- **摘要**: ### What does this PR do?  Reject two native tools with the same dispatch name in a single YAML file. With a search tool and a crawler both named `search`, the model sees both schemas, but every search call goes to the crawler. In the CPU reproduction the crawler received `query_list`, reported zero…

### #9616 — [[single_controller] fix: return node-sorted placement groups on first…](https://github.com/verl-project/verl/pull/9616)
- **作者**: Alistaire-Q  **时间**: 2026-12-29 12:02 CST
- **摘要**: ### What does this PR do?  Fixes #9532.  `RayResourcePool.get_placement_groups()` cached `self.pgs = sort_placement_group_by_node_ip(pgs)` on its first call, but returned the unsorted raw `pgs` list instead of `self.pgs`. Subsequent calls returned the sorted cache, causing `split_resource_pool()` an…
