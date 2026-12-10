# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-12-10 22:47 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm-ascend** 近期动态的中文摘要：

### 🐛 Issue 动态
*   **新特性请求**：呼吁在 Atlas A5 硬件上验证并启用 KDA RecoverSSM 的 Chunked Verify 功能，以支持 GLM-5.3-Flash 模型的解码批次（目前 A5 使用的是 recurrent Verify）。
*   **Bug 报告**：指出 `PunicaWrapperNPU.add_lora_logits` 读取了超出 `indices_len[1]` 的未初始化 `_sampler_indices`，在 Ascend 910B4 环境下导致 NPU 报错（507035）及 `bgmv_shrink` 崩溃。

### 🛠 PR 动态
*   **性能与新特性**
    *   为 Ascend A5 上的 GLM-5.3-Flash 模型新增并优化了统一的 TileLang chunk64 KDA prefill 后端。
    *   针对 A2/A3 架构的 HiSparse 驻留解析器进行了性能优化（动态 UB/windowing）并清理了硬编码。
*   **Bug 修复**
    *   修复了 KDA verifier fallback 中的 CI mypy 类型检查错误。
    *   修复了融合 MoE 路由支持的判断逻辑，将其改为基于专家数量而非 `hidden_size` 进行判断。
*   **重构与清理**
    *   重构了 vllm-ascend 的整体日志系统。
    *   全面清理并移除了项目中残留的 18 个无效或不存在的 `VLLM_ASCEND_*` 环境变量引用，并废弃了 `FLASHCOMM1` 环境通道。
*   **文档与构建**
    *   将 0.34.0 分支的 CANN 基础镜像时间戳更新至 `9.3.0_20261210144800`（涉及 Dockerfile 和 CI 配置），以配套最新的 CANN 9.3.0 镜像。
    *   利用 `deepseek-v4.1-flash` 自动翻译了 118 个文档文件，并修复了部分开发者指南和安装文档。

### 🚀 Release 动态
*   本周期内无新版本发布。

---

## 🐛 Issues

### #25557 — [[Feature]: Validate and enable KDA RecoverSSM Chunked Verify on Atlas A5](https://github.com/vllm-project/vllm-ascend/issues/25557)
- **作者**: YanpengDing  **时间**: 2026-12-10 22:01 CST
- **摘要**: ### The feature, motivation and pitch  PR #24619 introduces automatic Chunked Verify for eligible GLM-5.3-Flash RecoverSSM decode batches on Atlas A3. Atlas A5 uses recurrent Verify today. Qualify Chunked Verify on Atlas A5 and extend automatic dispatch if it meets the correctness and performance cr…

### #25554 — [[Bug]: PunicaWrapperNPU.add_lora_logits reads uninitialized _sampler_indices beyond indices_len[1], causing NPU 507035 / bgmv_shrink crash](https://github.com/vllm-project/vllm-ascend/issues/25554)
- **作者**: guohuiyuan  **时间**: 2026-12-10 21:39 CST
- **标签**: architecture-features, post-processing
- **摘要**: ### Your current environment  - **Hardware**: 8× Ascend 910B4-1 (64 GB HBM) - **Driver**: `npu-smi 25.3.rc1` - **Images** (both reproduce): `quay.io/ascend/vllm-ascend:v0.30.0.post2` (vLLM `v0.30.0`, Python `3.12.16`) & `v0.32.0rc1` - **Model / LoRA**: `Qwen3.5-9B` (`bfloat16`, `--language-model-onl…

## 🔀 Pull Requests

### #25559 — [[Doc] Translated Doc files 2026-12-10](https://github.com/vllm-project/vllm-ascend/pull/25559)
- **作者**: vllm-ascend-ci  **时间**: 2026-12-10 22:44 CST
- **标签**: documentation
- **摘要**: ## Auto-Translation Summary  Translated **118** file(s) using `deepseek-v4.1-flash`:  - <code>/home/runner/_work/vllm-ascend/vllm-ascend/docs/source/locale/zh_CN/LC_MESSAGES/community/ai-review.po</code> - <code>/home/runner/_work/vllm-ascend/vllm-ascend/docs/source/locale/zh_CN/LC_MESSAGES/communit…

### #25558 — [[BugFix][Kimi] Fix CI mypy errors in the KDA verifier fallback](https://github.com/vllm-project/vllm-ascend/pull/25558)
- **作者**: drslark  **时间**: 2026-12-10 22:10 CST
- **标签**: documentation, module:tests, module:ops, ready-precise, ci-run
- **摘要**: ### What this PR does / why we need it?  #23429 made the decay and normalized-key caches required by Triton KDA verify. The TileLang wrapper still forwards the removed `store_raw_gate` keyword when it falls back to Triton. This raises a TypeError on fallback and breaks the backend import signature c…

### #25556 — [[Perf] Add unified TileLang chunk64 KDA prefill backend for GLM-5.3-Flash on Ascend A5](https://github.com/vllm-project/vllm-ascend/pull/25556)
- **作者**: lijiahang226  **时间**: 2026-12-10 22:00 CST
- **标签**: documentation, module:tests, module:ops, module:core
- **摘要**: ### What this PR does / why we need it?  Adds and optimizes a TileLang chunk64 KDA prefill backend for GLM-5.3-Flash on Ascend A5, unified around precompiled CANN `npu_chunk_kda_fwd_prepare` and a single branchless direct-state TileLang recurrence kernel (`main_direct`).  Key design decisions and op…

### #25555 — [[Performance][BugFix][HiSparse] Dynamic UB/windowing and hardcode cleanup for A3 residency resolver](https://github.com/vllm-project/vllm-ascend/pull/25555)
- **作者**: weiguihua2  **时间**: 2026-12-10 21:40 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Follow-up optimization and hardcode cleanup for the arch22 (Ascend A2/A3) HiSparse residency resolver (`csrc/attention/hisparse_resolve_residency`), leaving A5 SIMT paths completely untouched:  1. **Dynamic UB budgeting & unified `workBuffer` slicing**    - P…

### #25553 — [[Feat][Refactor] Refactor the logging of vllm-ascend](https://github.com/vllm-project/vllm-ascend/pull/25553)
- **作者**: wenjinhust  **时间**: 2026-12-10 21:06 CST
- **标签**: module:core
- **摘要**: ### What this PR does / why we need it?  - Fixes #24070 #25549   ### Does this PR introduce _any_ user-facing change?  ### How was this patch tested?  ---  ### Checklist  #### Testing  - [ ] **Boundary / edge-case coverage**: I reviewed whether this change involves   boundary conditions (e.g. empty …

### #25552 — [[Doc][Misc] Modified md files](https://github.com/vllm-project/vllm-ascend/pull/25552)
- **作者**: sunshine202600  **时间**: 2026-12-10 21:03 CST
- **标签**: documentation
- **摘要**: ## AIDD Documentation Fixes  This PR includes changes to **8** files:  - `docs/source/developer_guide/Design_Documents/KV_Cache_Pool_Guide.md` - `docs/source/getting_started/installation/install_vllm_ascend.inc.md` - `docs/source/getting_started/installation/cann_image/atlas-a2.inc.md` - `docs/sourc…

### #25551 — [[BugFix] Gate fused MoE routing support on the expert count, not hidden_size](https://github.com/vllm-project/vllm-ascend/pull/25551)
- **作者**: saltyfishlbl-boop  **时间**: 2026-12-10 21:02 CST
- **标签**: module:tests, module:ops
- **摘要**: ## Problem  `AscendFusedTopKRouter.is_fused_supported()` decided whether the fused gating kernels (`npu_moe_gating_top_k` / `moe_gating_top_k_hash`) can be used by checking constraints against `hidden_states.shape[-1]` (hidden_size), but both kernels consume `router_logits` (`[num_tokens, num_expert…

### #25550 — [[Feature] Bump CANN base image timestamp to 9.3.0_20261210144800](https://github.com/vllm-project/vllm-ascend/pull/25550)
- **作者**: Notics-L  **时间**: 2026-12-10 21:02 CST
- **标签**: ci/build
- **摘要**: ## What this PR does / why we need it?  将 0.34.0 分支镜像构建使用的 CANN 基础镜像时间戳从 `20261203200000` 更新为 `20261210144800`，以配套本次发布的 CANN 9.3.0 镜像。  本次实际变更仅为镜像 tag 中的时间戳；镜像仓库、CANN 版本号、OS 与 Python 版本均保持不变：  ``` 9.3.0_20261203200000 -> 9.3.0_20261210144800 ```  同步范围包括所有 Dockerfile 变体，以及 CI 测试 runner、csrc 构建缓存和 mai…

### #25548 — [[Refactor][Config] Remove stale references to removed VLLM_ASCEND_* env vars and drop the FLASHCOMM1 env channel](https://github.com/vllm-project/vllm-ascend/pull/25548)
- **作者**: wangxiyuan  **时间**: 2026-12-10 20:52 CST
- **标签**: documentation, module:tests, module:core, recipe
- **摘要**: ### What this PR does / why we need it?  A full-project audit found 18 removed or never-existing `VLLM_ASCEND_*` environment variables still referenced across user-facing docs, deployment templates, recipe overlays, SIT case configs, e2e helpers, and the patch catalog. Only one `VLLM_ASCEND_*` varia…

### #25547 — [[Feature] Bump CANN base image timestamp in Dockerfiles to 9.3.0_20261210144800](https://github.com/vllm-project/vllm-ascend/pull/25547)
- **作者**: Notics-L  **时间**: 2026-12-10 20:40 CST
- **摘要**: ## What this PR does / why we need it?  将 0.34.0 分支镜像构建使用的 CANN 基础镜像时间戳从 `20261203200000` 更新为 `20261210144800`，以配套本次发布的 CANN 9.3.0 镜像。  本 PR **仅修改 Dockerfile**，不涉及 `.github/` 下的 CI 配置，用于与完整修改 版本 `update/0.34.0-cann-all` 分批提交、错开门禁。  ``` 9.3.0_20261203200000 -> 9.3.0_20261210144800 ```  本次实际变更仅为镜像 tag…
