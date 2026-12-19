# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-12-19 13:39 CST

## AI 总结

以下是 **vllm-project/vllm-ascend** 仓库近期动态的中文摘要：

### 🐛 Issue 动态
1. **新增预检诊断 CLI 提案** (#27157)：提议引入 `python -m vllm_ascend.doctor` CLI 工具，旨在解决 Atlas A2/A3/A5 环境下，HDK Driver、CANN/ATB 及 ACLGraph 等组件紧耦合带来的部署与配置排查难题。
2. **MemFabric 缓冲区恢复缺陷** (#27154)：报告了在注销失败时，MemFabric 恢复机制会错误跳过已注册缓冲区的 Bug。

### 🛠️ PR 动态
**重要性能与平台更新**
* **Qwen3.6-35B 性能提升** (#27162)：在 Ascend 950DT (A5) 上为 Qwen3.6-35B (MoE GDN 架构) 启用 BF16 TileLang RecoverSSM 集成。
* **启动诊断警告** (#27156)：新增轻量级非破坏性启动诊断警告，针对部分 `VLLM_PLUGINS` 白名单配置及解码 ACLGraph 上限问题进行预警，防止 NPU 服务静默配置错误。

**核心 Bug 修复**
* **KV Pool 系列修复**：修复注销失败后 MemFabric 缓冲区拆除未完成的问题 (#27155)；修复读取到 SSD 条目时无法读取有效 MemCache 副本的问题 (#27153)；修复单键失败导致其他 Mooncake GET 所有者被误删的问题 (#27151)。
* **模型推理修复** (#27149)：修复 GLM-5.3-Flash 视频性能分析时，因使用 `max_pixels` 而非 token 限制导致显存占用过高（32帧产生2048 token）的问题。

**文档与配置优化**
* **v0.34.0 启动脚本更新** (#27161)：更新 Qwen3.5-397B-A17B A2 单节点启动脚本，改用 W4A8C8 QuaRot checkpoint 替代原 W8A8，并添加 FlashInf。
* **网络配置建议** (#27158, #27159)：建议在多节点部署中为 KV pool MetaService 配置合适的主机网络速度，避免管理接口路由瓶颈。
* **文档翻译** (#27160)：自动翻译更新了 6 份文档（含 GLM5.2 等教程）。

### 🚀 Release 动态
近期无正式新版本发布。但部分 PR (#27161, #27159) 正在向 `releases/v0.34.0` 分支合入文档与脚本更新，推测该版本处于维护期。

---

## 🐛 Issues

### #27157 — [[RFC] Add `python -m vllm_ascend.doctor` pre-flight configuration & environment diagnostics CLI](https://github.com/vllm-project/vllm-ascend/issues/27157)
- **作者**: pbhfcycssjlmm  **时间**: 2026-12-19 12:46 CST
- **摘要**: ### Motivation  Deploying `vllm-ascend` across Atlas A2/A3/A5 environments involves tight coupling across HDK Driver, CANN/ATB, `VLLM_PLUGINS` entry points, ACLGraph capture sizes, hybrid KV block alignment, and long-running host memory settings (`ACLNN_CACHE_LIMIT`, see #23763).  Today, `vllm` prov…

### #27154 — [[Bug]: MemFabric recovery skips registered buffers after an unregister failure](https://github.com/vllm-project/vllm-ascend/issues/27154)
- **作者**: doubinfx  **时间**: 2026-12-19 12:41 CST
- **摘要**: ### Your current environment  <details> <summary>CPU reproduction</summary>  - vLLM Ascend main at `8f24d2459eaa425450e589e8ff1b871dba7bbafa`, vLLM source at `d85892a64f90a9df1c03af975ee7010fee535c6d` - Linux aarch64, Python 3.12.16, PyTorch 2.10.0+cpu, Transformers 5.19.0, pytest 8.4.2 - Repository…

## 🔀 Pull Requests

### #27162 — [[Performance][A5] Enable BF16 TileLang RecoverSSM for Qwen3.6-35B](https://github.com/vllm-project/vllm-ascend/pull/27162)
- **作者**: Kunkun066  **时间**: 2026-12-19 13:36 CST
- **标签**: module:tests, module:ops, merge-conflicts
- **摘要**: ## What this PR does  Extends the RecoverSSM TileLang integration from #25160 and #25161 to Qwen3.6-35B (Qwen3.5 MoE GDN architecture) on Ascend 950DT. This draft is intended to make the experimental implementation available for independent testing.  - Enables eligible BF16 checkpoint layouts for MT…

### #27161 — [[Doc][v0.34.0] Update the Qwen3.5-397B-A17B A2 single-node launch script](https://github.com/vllm-project/vllm-ascend/pull/27161)
- **作者**: seven443  **时间**: 2026-12-19 13:18 CST
- **标签**: documentation
- **摘要**: ### What this PR does / why we need it?  Update the Qwen3.5-397B-A17B A2 single-node launch script on `releases/v0.34.0`. Replace the W8A8 example with the W4A8C8 QuaRot checkpoint and add the FlashInfer NPU operator package discovery, the custom op_api and Mooncake library paths, `ASCEND_BUFFER_POO…

### #27160 — [[Doc] Translated Doc files 2026-12-19](https://github.com/vllm-project/vllm-ascend/pull/27160)
- **作者**: vllm-ascend-ci  **时间**: 2026-12-19 12:58 CST
- **标签**: documentation
- **摘要**: ## Auto-Translation Summary  Translated **6** file(s) using `deepseek-v4.1-flash`:  - <code>/home/runner/_work/vllm-ascend/vllm-ascend/docs/source/locale/zh_CN/LC_MESSAGES/tutorials/models/GLM5.2.po</code> - <code>/home/runner/_work/vllm-ascend/vllm-ascend/docs/source/locale/zh_CN/LC_MESSAGES/tutori…

### #27159 — [[Doc][v0.34.0] Recommend a host network speed for KV pool MetaService](https://github.com/vllm-project/vllm-ascend/pull/27159)
- **作者**: LifeOfCoffee  **时间**: 2026-12-19 12:56 CST
- **标签**: documentation
- **摘要**: ### What this PR does / why we need it?  Multi-node deployments can route frequent MetaService lookups over a management interface even when KV transfers use a fast device interconnect. The guide now explains how to choose the TCP endpoint, check physical link speed, and compare lookup latency and t…

### #27158 — [[Doc] Recommend a host network speed for KV pool MetaService](https://github.com/vllm-project/vllm-ascend/pull/27158)
- **作者**: LifeOfCoffee  **时间**: 2026-12-19 12:55 CST
- **标签**: documentation
- **摘要**: ### What this PR does / why we need it?  Multi-node deployments can route frequent MetaService lookups over a management interface even when KV transfers use a fast device interconnect. The guide now explains how to choose the TCP endpoint, check physical link speed, and compare lookup latency and t…

### #27156 — [[Platform] Add startup diagnostics for partial VLLM_PLUGINS and decode ACLGraph ceiling](https://github.com/vllm-project/vllm-ascend/pull/27156)
- **作者**: pbhfcycssjlmm  **时间**: 2026-12-19 12:46 CST
- **标签**: module:tests, module:core
- **摘要**: ### What this PR does / why we need it  Adds two lightweight, non-breaking startup diagnostic warnings to prevent common silent misconfigurations on Ascend NPU serving:  1. **Partial `VLLM_PLUGINS` whitelist detection (`vllm_ascend/__init__.py`)**:    - `vllm-ascend` registers `ascend` under `vllm.p…

### #27155 — [[BugFix][KV Pool] Finish MemFabric buffer teardown after an unregister error](https://github.com/vllm-project/vllm-ascend/pull/27155)
- **作者**: doubinfx  **时间**: 2026-12-19 12:41 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Fixes #27154  An unregister error stops the reverse-order loop. The finally block clears every descriptor and closes the store, so a second close cannot process the skipped buffers. Attempt every registration in reverse order and propagate the first unregiste…

### #27153 — [[BugFix][KV Pool] Read a valid MemCache replica after an SSD entry](https://github.com/vllm-project/vllm-ascend/pull/27153)
- **作者**: doubinfx  **时间**: 2026-12-19 12:41 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Fixes #27152  MemCache can report an SSD entry before the memory replica. The readability check accepts the key, but shared reads use only the first address and abort. Select the first usable GVA and apply the same address bounds to the final session check. K…

### #27151 — [[BugFix][KV Pool] Preserve other Mooncake GET owners on a per-key failure](https://github.com/vllm-project/vllm-ascend/pull/27151)
- **作者**: doubinfx  **时间**: 2026-12-19 12:41 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Fixes #27150  When a layerwise GET returns a failed status, the tracker drops every owner of the key. A request outside that attempt can then finish without scheduling batch_get_end. Remove only the failed participants, as the exception path already does, and…

### #27149 — [[BugFix][Model] Size GLM-5.3-Flash video profiling from the token limit](https://github.com/vllm-project/vllm-ascend/pull/27149)
- **作者**: doubinfx  **时间**: 2026-12-19 12:40 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Fixes #27148  The GLM video processor resizes by max_image_tokens, but profiling uses max_pixels even when the processor ignores it. A 32-frame clip produces 2,048 visual tokens against a total estimate of 1,026. Derive the video budget from the active token …
