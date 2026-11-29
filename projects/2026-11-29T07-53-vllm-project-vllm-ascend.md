# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-11-29 15:53 CST

## AI 总结

# vllm-project/vllm-ascend 仓库近期动态摘要

## Issue
本批次数据中无 Issue 记录。

## Pull Request

### 一、重要回退（Revert）—— 当日核心动作
- **#23745**：回退 #20345（GDN metadata 复用与批量 state 写入）。原因：在 `FULL_DECODE_ONL` 模式下导致 3 个 GDN 单卡 Nightly 用例失败。
- **#23738**：回退 #23220（split-query MLA 与 masked DCP 输出合并特性）。作者为 vllm-ascend-ci 机器人，作为问题隔离的备选方案回退。

两项回退相互关联，CI 验证 PR #23739、#23740 分别在 A3/A5 单卡 operator Nightly 套件上隔离验证单独回退 #20345、以及同时回退 #20345 + #23220 的效果，用于定位根因。

### 二、BugFix
- **#23742**（KV Pool）：修复 `_process_async_load_request()` 错误地从 async-load metadata 路径触发 save job 的问题——该路径处理的请求在当前 step 未被调度，不应产生 save 任务。
- **#23737**（CI）：恢复 Kimi-K2.6-W4A8-PCP-DCP 的 16-NPU A3-560T runner（DP=2, TP=4, PCP=2 需 16 设备，此前 #23634 误分配）。
- **#23736**（CI）：修复多节点测试因浅克隆缺少历史 commit 而提前停止的问题，需显式拉取历史提交。

### 三、新增测试
- **#23741**：为 GLM-5.3-Flash W8A8 在 8-NPU A2 节点（TP8）+ memcache 后端添加 KV-pool A/B 保护用例，从 #22205 拆分而来。

### 四、代码质量 / 自动化
- **#23743**：为 Mooncake 与 SFA RD2H MessagePack 解码器及解码后 metadata 补充显式类型注解，消除全仓 mypy 报告的 17 个 `var-annotated` 诊断。
- **#23744**：自动创建的空 PR，用于对 vLLM main (`c410543d`) 做 Nightly 验证。

## Release
本批次数据中无 Release 记录。

## 总结
当日动态集中体现为**两条主线**：
1. **稳定性回退**：#20345（GDN 批量写入）与 #23220（split-query MLA/DCP 合并）两项特性因 Nightly 失败被回退，并通过多个 CI 草稿 PR 做隔离/组合验证，定位影响范围。
2. **CI 与基础设施修复**：16-NPU runner 恢复、多节点历史 commit 获取、mypy 类型注解等小修小补，保障流水线稳定运行。

---

## 🔀 Pull Requests

### #23745 — [[Revert] Revert #20345: GDN metadata reuse and batched state writes](https://github.com/vllm-project/vllm-ascend/pull/23745)
- **作者**: czydyy  **时间**: 2026-11-29 15:22 CST
- **标签**: documentation, module:tests, module:ops
- **摘要**: ### What this PR does / why we need it?  Reverts #20345 (`0bace00d47dbc70c5dbf8d8516c693c6f821bc74`) on top of upstream `ebbb0502`. Three existing GDN single-card Nightly cases fail in `FULL_DECODE_ONLY` on A3 and A5. Computing the reference metadata warms the new decode layout cache on the same bui…

### #23744 — [[Verify] Nightly test on main](https://github.com/vllm-project/vllm-ascend/pull/23744)
- **作者**: LQDLove  **时间**: 2026-11-29 15:22 CST
- **标签**: documentation
- **摘要**: Auto-created empty PR for nightly verification. - vLLM main: https://github.com/vllm-project/vllm/commit/c410543d9ffff03f5f6c4a8c0ae1d3ad082c4a15

### #23743 — [[CI] Annotate Mooncake msgspec decoders for mypy](https://github.com/vllm-project/vllm-ascend/pull/23743)
- **作者**: LifeOfCoffee  **时间**: 2026-11-29 15:02 CST
- **摘要**: ## What changes  Add explicit types to existing Mooncake and SFA RD2H MessagePack decoders and decoded metadata. The full-repository mypy job reported 17 `var-annotated` diagnostics in these 10 files across Python 3.10, 3.11, and 3.12. This PR separates the typing fix from #23704.  The annotations l…

### #23742 — [[BugFix][KV Pool] Do not emit a save job from the async-load metadata path](https://github.com/vllm-project/vllm-ascend/pull/23742)
- **作者**: pjh456  **时间**: 2026-11-29 14:49 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  `_process_async_load_request()` builds metadata for requests that are **not scheduled in the current step** because their async KV load is still in flight. Unlike `_process_new_request()`, `_process_preempted_cached_request()`, and `_process_running_cached_re…

### #23741 — [[Test] Add A2 TP8 KV-pool A/B protection cases for GLM-5.3-Flash W8A8](https://github.com/vllm-project/vllm-ascend/pull/23741)
- **作者**: xiapeih628-bit  **时间**: 2026-11-29 14:41 CST
- **标签**: module:tests
- **摘要**: ## What this PR does / why we need it?  Adds the pytest A/B case for GLM-5.3-Flash W8A8 on one 8-NPU A2 node (TP8) with the memcache backend.  Split from #22205 so the DeepSeek mooncake case (which is CI-green) can merge independently.  ### Scenarios  | scenario | backend | mode | tier | |---|---|--…

### #23740 — [[CI] Test A3/A5 Nightly at f6be13ce with #20345 and #23220 reverted](https://github.com/vllm-project/vllm-ascend/pull/23740)
- **作者**: czydyy  **时间**: 2026-11-29 14:31 CST
- **标签**: documentation, module:tests, module:ops
- **摘要**: This draft tests the combined reverts of #20345 and #23220 on the A3 and A5 single-card operator Nightly suites. The branch starts at `f6be13ce9748d13c8dcccd70b64f23b2893e3af7`, includes the exact #20345 revert used in #23739, and adds the #23220 revert. The intended test revision is `11ba4ea54cb03c…

### #23739 — [[CI] Test A3/A5 Nightly at f6be13ce with #20345 reverted](https://github.com/vllm-project/vllm-ascend/pull/23739)
- **作者**: czydyy  **时间**: 2026-11-29 14:30 CST
- **标签**: documentation, module:tests, module:ops
- **摘要**: This draft isolates the effect of reverting #20345 on the A3 and A5 single-card operator Nightly suites. The branch starts at `f6be13ce9748d13c8dcccd70b64f23b2893e3af7` and applies one revert. The intended test revision is `8be30beafbbe27ca582cf637bbd6aa31c824461b`.  Compare the three `FULL_DECODE_O…

### #23738 — [[Revert] Revert "[Feature][DCP] Support split-query MLA and masked DCP output merging" (#23220)](https://github.com/vllm-project/vllm-ascend/pull/23738)
- **作者**: vllm-ascend-ci  **时间**: 2026-11-29 13:38 CST
- **标签**: module:tests, module:ops
- **摘要**: Revert of PR #23220 (merged onto `main`).  Original PR: #23220 Original author: @jcy1112 Merge commit: `2b05dcb303ff8086d7f871745d5d78299f69000a`  --- ### What this PR does / why we need it?  Alternative review split of #21876 and #23214. This PR contains only the DCP execution changes for split-que…

### #23737 — [[BugFix][CI] Restore the 16-NPU runner for Kimi PCP/DCP](https://github.com/vllm-project/vllm-ascend/pull/23737)
- **作者**: czydyy  **时间**: 2026-11-29 13:33 CST
- **标签**: ready-precise
- **摘要**: ### What this PR does / why we need it?  Restore the 16-NPU A3-560T runner for `Kimi-K2.6-W4A8-PCP-DCP`. The test uses DP=2, TP=4, and PCP=2, which requires 16 visible devices. Since #23634 assigned it to an 8-NPU runner, workers for logical device IDs 8–15 have failed in `torch.npu.set_device()` wi…

### #23736 — [[BugFix][CI] Fetch historical commits for multi-node tests](https://github.com/vllm-project/vllm-ascend/pull/23736)
- **作者**: czydyy  **时间**: 2026-11-29 11:37 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  An A3 double-node presmoke run stopped before the test started because the shallow clone in the test pod lacked the requested historical vllm-ascend commit. When a full 40-character SHA does not match a PR head, the multi-node setup now fetches that commit at…
