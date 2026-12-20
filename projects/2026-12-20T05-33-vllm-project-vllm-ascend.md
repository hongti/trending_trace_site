# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-12-20 13:33 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm-ascend** 最近动态的中文摘要：

### 🚀 Release
近期无发布版本记录。

### 🛠️ Pull Request
近期共有 9 个 PR 提交，主要围绕 **KV Pool（缓存池）优化与修复、文档更新及依赖升级**：

**1. 新特性与优化**
*   **统一传输 QoS 默认值**：为 Mooncake 和 Memcache 传输默认设置 QoS（服务质量）为 4，确保 AscendStoreConnector 工作节点在没有明确指定时拥有一致的传输优先级（#27255，并回传至 v0.34.0 分支 #27256）。

**2. 重要 Bug 修复**
*   **静态内核缓存复用修复**：修复了在同时启用 KV 传输（如 MooncakeConnectorV2）和 `enable_static_kernel` 时，2 MiB 对齐的 KV cache 切片存在 `storage_offset` 导致无法复用静态内核的问题，现已将其归零处理（#27261）。
*   **AscendStore 启动失败修复**：修复了在使用流水线并行部署 Qwen4 且存在层级 Memcache 时，由于某些缓存组（如 PLE state）为空导致 AscendStore 初始化失败的问题（#27258）。

**3. 文档与测试**
*   **FAQ 补充**：新增非交互式 Shell 下 `vllm: command not found` 和 `npu-smi: error while loading libc_sec.so` 报错的解决指南，并提供了可加载的环境脚本（#27260）。
*   **DCP 块缓存未命中解释**：解释了共享前缀在最后一个 DCP 块内发生部分缓存未命中的原因，并建议通过设置 `"use_layerwise` 等参数来缓解（#27254，并回传至 v0.34.0 #27257）。
*   **文档结构优化**：将侧边栏中平铺的 58 篇模型教程按家族（Qwen、DeepSeek、GLM、Kimi 等）进行分组归类，提升浏览体验（#27262）。
*   **测试代码重构**：在 E2E 测试中共享合成张量生成和检查点准备逻辑（#27263）。

**4. 依赖升级**
*   **[v0.34.0]** 将 `memfabric-hybrid` 和 `memcache-hybrid` 的构建和运行依赖升级至 `1.5.0.dev20261219`（#27259）。

### ❗ Issue
近期无 Issue 记录。

---

## 🔀 Pull Requests

### #27263 — [[Test][Weight Transfer] Share synthetic tensor generation and checkpoint preparation in E2E tests](https://github.com/vllm-project/vllm-ascend/pull/27263)
- **作者**: Liccol  **时间**: 2026-12-20 13:30 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Depends on #26932 (head `e8251df3b`). Please review the [two follow-up commits only](https://github.com/Liccol/vllm-ascend/compare/e8251df3b...46e594d02). Until the prerequisite lands, GitHub's main comparison also includes that PR.  The HF, DeepSeek V4.1 and…

### #27262 — [[Doc] Group model tutorials by family in the navigation](https://github.com/vllm-project/vllm-ascend/pull/27262)
- **作者**: doubinfx  **时间**: 2026-12-20 13:13 CST
- **标签**: documentation
- **摘要**: ### What this PR does / why we need it?  The Model Tutorials sidebar lists 58 guides at the same level. Group them under Qwen, DeepSeek, GLM, Kimi, MiniMax, Hunyuan and Other Models. Keep the overview first and preserve existing tutorial titles and URLs. The Chinese sidebar uses 混元 and 其他模型 for the …

### #27261 — [[BugFix] Rebase 2 MiB-aligned KV cache slices to zero storage_offset for static kernel cache reuse](https://github.com/vllm-project/vllm-ascend/pull/27261)
- **作者**: pbhfcycssjlmm  **时间**: 2026-12-20 13:08 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it  When KV transfer (`kv_transfer_config`, e.g., `MooncakeConnectorV2`) is enabled alongside `enable_static_kernel=True`, `_allocate_int8_cache_tensor()` and the Mamba/hybrid path in `vllm_ascend/worker/v2/attn_utils.py` align the raw HBM allocation to 2 MiB (`KV…

### #27260 — [[Docs] FAQ: explain non-interactive shell failures (vllm not found / libc_sec.so) with a loadable env script](https://github.com/vllm-project/vllm-ascend/pull/27260)
- **作者**: star5251-sudo  **时间**: 2026-12-20 12:09 CST
- **标签**: documentation
- **摘要**: ### What this PR does / why we need it?  Adds a General FAQ entry (#29) covering two failure modes that only appear in non-interactive shells — `vllm: command not found` and `npu-smi: error while loading shared libraries: libc_sec.so` — and gives a copy-paste env script (`ascend-env.sh`) as the fix.…

### #27259 — [[Misc][v0.34.0] Upgrade memfabric-hybrid and memcache-hybrid to 1.5.0.dev20261219](https://github.com/vllm-project/vllm-ascend/pull/27259)
- **作者**: tangdafu  **时间**: 2026-12-20 12:00 CST
- **标签**: documentation, ready-precise
- **摘要**: ### What this PR does / why we need it?  Upgrade the build and runtime pins for `memfabric-hybrid` and `memcache-hybrid` from `1.5.0.dev20261218` to `1.5.0.dev20261219`. Update the dependency version guide and its Chinese translation.  ### Does this PR introduce _any_ user-facing change?  Yes. Build…

### #27258 — [[BugFix][KV Pool] Fix AscendStore startup with empty pipeline-stage cache groups](https://github.com/vllm-project/vllm-ascend/pull/27258)
- **作者**: zhao-stack  **时间**: 2026-12-20 11:39 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  On a pipeline-parallel Qwen4 deployment with layerwise Memcache, a prefill worker failed to initialize AscendStore. A cache group such as the PLE state can live entirely on another stage. After #26385 the coordinator tried to read the first spec from an empty…

### #27257 — [[Doc][v0.34.0][KV Pool] Explain partial prefix cache misses in the final DCP block (#27254)](https://github.com/vllm-project/vllm-ascend/pull/27257)
- **作者**: hechengkai  **时间**: 2026-12-20 11:38 CST
- **标签**: documentation
- **摘要**: ### What this PR does / why we need it?  Backports #27254 to `releases/v0.34.0`. The AscendStore FAQ explains why a shared prefix can miss within the final DCP block and recommends setting `"use_layerwise": false` in `kv_connector_extra_config` and starting vLLM with `--enable-prefix-caching`.  The …

### #27256 — [[v0.34.0] [Feature][KV Pool] Default Mooncake and Memcache transfer QoS to 4](https://github.com/vllm-project/vllm-ascend/pull/27256)
- **作者**: zouyida2052  **时间**: 2026-12-20 11:30 CST
- **标签**: documentation, module:tests
- **摘要**: ### What this PR does / why we need it?  Give AscendStoreConnector workers a consistent transfer priority across Mooncake and Memcache when deployments leave QoS unspecified. Use the existing connector option first, then the backend environment, then priority 4. This preserves explicit zero, top-lev…

### #27255 — [[Feature][KV Pool] Default Mooncake and Memcache transfer QoS to 4](https://github.com/vllm-project/vllm-ascend/pull/27255)
- **作者**: zouyida2052  **时间**: 2026-12-20 11:30 CST
- **标签**: documentation, module:tests
- **摘要**: ### What this PR does / why we need it?  Give AscendStoreConnector workers a consistent transfer priority across Mooncake and Memcache when deployments leave QoS unspecified. Use the existing connector option first, then the backend environment, then priority 4. This preserves explicit zero, top-lev…

### #27254 — [[Doc][KV Pool] Explain partial prefix cache misses in the final DCP block](https://github.com/vllm-project/vllm-ascend/pull/27254)
- **作者**: hechengkai  **时间**: 2026-12-20 11:14 CST
- **标签**: documentation, ready-precise
- **摘要**: ### What this PR does / why we need it?  The AscendStore FAQ now explains why a shared prefix that ends inside a DCP block may be reused only up to the preceding block boundary. It recommends disabling layerwise transfers (`"use_layerwise": false` in `kv_connector_extra_config`) and enabling local p…
