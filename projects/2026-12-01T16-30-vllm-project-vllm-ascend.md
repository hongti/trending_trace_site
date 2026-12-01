# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-12-02 00:30 CST

## AI 总结

# vllm-project/vllm-ascend 近期动态摘要

## 🐛 Issue（3 项）

- **#24165**（Bug）：`deepseekv4.1-flash-1017` 模型在 A5 950DT 硬件、vllm-ascend 0.32.0rc 版本压测过程中出现节点 crash，日志显示 multiproc_executor 在设备侧报错。
- **#24161**（Bug）：`npu_ring_mla` 在 32 头 MLA 模型（v_head_dim=192）上崩溃，`AtbRingMLAGetWorkspaceSize` 无诊断信息；希望补充 head-count 合法性检查，并提供兼容 prefix-cache 的 LSE-merge workaround。该问题与主 vLLM 仓库 #70181 为同源交叉贴。
- **#24157**（RFC）：提议构建"投机解码性能评估器"，用于评估 draft 接受率变化对吞吐量与算法选择的影响——尤其是验证窗口从 8 扩展到 16/32 tokens 时的代价。

## 🔧 Pull Request（11 项）

**性能与内核优化**
- **#24163**：在 A3 上将 DeepSeek V4.1 的 `HcPost`、上一层 `HcPre`、`RMSNorm` 三个算子融合执行，减少 attention 与 MoE 之间的 kernel launch 开销。
- **#24156**：单层私有 CPU KV offload 场景下，改用 `aclrtMallocHost` 按精确大小分配 pinned host slab，避免此前固定大小分配造成的浪费。

**BugFix**
- **#24164**：修复 ModelSlim 量化描述键兼容性——支持裸 Q/K 名称（无 `.weight` 后缀），修复 Gemma4 `k_eq_v` 层省略复制 V 权重时的解析问题。
- **#24162**：benchmark 启用 `ignore_eos` 时传入空参数被 CLI 拒绝，现统一以 `--ignore-eos` flag 形式传递。
- **#24160**：跳过 pinned host offload 区域的进程级 NUMA migration，避免 warmup/capture 后 `bind_cpus(migrate_memory=...)` 对已注册的 HOST_UVA 表和 CPU offload pinned 区域造成干扰。
- **#24159**：移除冗余的 Kimi RecoverSSM Mamba cache-mode 校验，使其仅依赖 `enable_prefix_caching`（此前与 AscendStore hybrid caching 的 `align` 模式冲突）。
- **#24155**：允许 GLM-5.3-Flash P/D serving 在 `--use-replayssm` + `--no-enable-prefix-caching` 时使用对齐的 AscendStore Decode Mamba pages。
- **#24154**：expert-parallel serving 前先初始化 Memcache Decode pool，避免 Decode worker 长时间分配 host 内存导致其他 rank 阻塞在 MoE expert dispatch。

**基础设施 / 文档**
- **#24158**：将 CANN 基础镜像时间戳从 `20261128161700` 更新为 `20261201230000`，配套当晚发布的 CANN 9.3.0 镜像；仓库、OS、Python 版本不变。
- **#24166**：使用 `deepseek-v4.1-flash` 自动翻译 34 个文档文件（zh_CN locale 下）。

## 📦 Release

本时段内未发布新版本。当前主线仍围绕 **0.32.0rc**（Issue #24165 提及的版本）进行稳定化与性能打磨，主要方向：
- DeepSeek V4.1 / GLM-5.3-Flash / Kimi RecoverSSM 等新模型在生产配置下的 crash 与 cache 一致性修复；
- A3 / A5 硬件上的算子融合与 KV offload 内存优化；
- 配套 **CANN 9.3.0** 的镜像升级。

**值得关注**：Issue #24165 与 #24161 都指向 A5/MLA 场景下的稳定性问题，是 0.32.0 正式发布前需要重点验证的项。

---

## 🐛 Issues

### #24165 — [[Bug]: deepseekv4.1-flash-1017模型在A5 0.32.0rc版本压测过程中出现节点crash](https://github.com/vllm-project/vllm-ascend/issues/24165)
- **作者**: zhoufei-tech  **时间**: 2026-12-01 23:58 CST
- **标签**: bug, llm-model, deepseek
- **摘要**: ### Your current environment  版本：vllm-ascend 0.32.0rc版本 硬件：A5 950DT  ### 🐛 Describe the bug  日志信息： (Worker_DP5_EP5 pid=44854) ERROR 11-16 11:12:04 [multiproc_executor.py:1063]        An error occurs on the device(chipId:0, dieId:0), the serial number is 4, the error is aivec error, core id is 52, er…

### #24161 — [[Bug]: vllm-ascend `npu_ring_mla` crashes on an MLA model with 32 heads (v_head_dim 192): AtbRingMLAGetWorkspaceSize, no diagnostics — head-count matrix, legality, workaround shim with LSE-merge (prefix-cache compatible)](https://github.com/vllm-project/vllm-ascend/issues/24161)
- **作者**: mrBenBern  **时间**: 2026-12-01 23:37 CST
- **摘要**: Note: cross-post of vllm-project/vllm#70181 (same report, same repro repo and HF model card). That issue was filed in the main vLLM repository under the mistaken assumption that this tracker had GitHub Issues disabled (HTTP 410); that was wrong - this tracker is open (verified 2026-12-01), and this …

### #24157 — [[RFC]: Speculative Decoding Performance Evaluator—Assessing how changes in draft acceptance rate affect throughput and algorithm choice.](https://github.com/vllm-project/vllm-ascend/issues/24157)
- **作者**: dawncc  **时间**: 2026-12-01 23:00 CST
- **标签**: RFC
- **摘要**: ### Motivation.  Target verification time varies with the verification window, batch size, and actual execution shape. When expanding the window from 8 to 16 or 32 tokens, we need to know how many additional tokens each round must emit to offset the added latency. The same metric can compare draftin…

## 🔀 Pull Requests

### #24166 — [[Doc] Translated Doc files 2026-12-01](https://github.com/vllm-project/vllm-ascend/pull/24166)
- **作者**: vllm-ascend-ci  **时间**: 2026-12-01 23:59 CST
- **标签**: documentation
- **摘要**: ## Auto-Translation Summary  Translated **34** file(s) using `deepseek-v4.1-flash`:  - <code>/home/runner/_work/vllm-ascend/vllm-ascend/docs/source/locale/zh_CN/LC_MESSAGES/community/versioning_policy.po</code> - <code>/home/runner/_work/vllm-ascend/vllm-ascend/docs/source/locale/zh_CN/LC_MESSAGES/d…

### #24164 — [[BugFix][Quantization] Accept bare Q/K metadata for replicated V shards](https://github.com/vllm-project/vllm-ascend/pull/24164)
- **作者**: do420  **时间**: 2026-12-01 23:55 CST
- **标签**: module:tests, module:quantization
- **摘要**: ### What this PR does / why we need it?  ModelSlim accepts quantization descriptions keyed by bare projection names or by names ending in `.weight`. When a Gemma4 `k_eq_v` layer omits its replicated V entry, the missing-V check only recognizes Q/K keys ending in `.weight`. Bare or mixed Q/K keys the…

### #24163 — [[Performance][Kernel] Fuse DeepSeek V4.1 post-attention hyper-connections on A3](https://github.com/vllm-project/vllm-ascend/pull/24163)
- **作者**: zzt93  **时间**: 2026-12-01 23:43 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  DeepSeek V4.1 currently launches HcPost, HcPre with the previous layer's pre-mix, and RMSNorm between attention and MoE. On A3 this change runs that sequence in one mixed kernel. The Vector cores mix and normalize activations with PTO. The coefficient project…

### #24162 — [[BugFix] Pass ignore_eos as a benchmark flag](https://github.com/vllm-project/vllm-ascend/pull/24162)
- **作者**: do420  **时间**: 2026-12-01 23:40 CST
- **标签**: module:tests, module:tools
- **摘要**: ### What this PR does / why we need it?  Pass `--ignore-eos` as a flag when the benchmark configuration enables it. The runner was appending an empty argument, which the benchmark CLI rejects. It also changed the caller's configuration, so a second run could silently drop the flag.  ### Does this PR…

### #24160 — [[BugFix] Skip process-wide NUMA migration for pinned host offload regions](https://github.com/vllm-project/vllm-ascend/pull/24160)
- **作者**: RonnieWang0223  **时间**: 2026-12-01 23:30 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  `NPUWorker` calls `bind_cpus(..., migrate_memory=...)` after warmup and capture. Engram HOST_UVA tables and the native CPU-offloading family register pinned host memory. When `enable_cpu_binding` is enabled, `bind_cpus` performs a process-wide `migratepages`;…

### #24159 — [[BugFix] Remove redundant Kimi RecoverSSM cache-mode validation](https://github.com/vllm-project/vllm-ascend/pull/24159)
- **作者**: MAyang38  **时间**: 2026-12-01 23:10 CST
- **摘要**: ### What this PR does / why we need it?  Kimi RecoverSSM derives its expected Mamba cache mode solely from `enable_prefix_caching`. AscendStore hybrid caching can select `align` while local prefix caching is disabled, so `--use-replayssm --no-enable-prefix-caching` is rejected during configuration v…

### #24158 — [[Feature] Bump CANN base image timestamp to 9.3.0_20261201230000](https://github.com/vllm-project/vllm-ascend/pull/24158)
- **作者**: Notics-L  **时间**: 2026-12-01 23:08 CST
- **标签**: ci/build
- **摘要**: ## What this PR does / why we need it?  将镜像构建使用的 CANN 基础镜像时间戳从 `20261128161700` 更新为 `20261201230000`，以配套今晚发布的 CANN 9.3.0 镜像。  本次实际变更仅为镜像 tag 中的时间戳；镜像仓库、CANN 版本号、OS 与 Python 版本均保持不变：  ``` 9.3.0_20261128161700 -> 9.3.0_20261201230000 ```  同步范围包括所有 Dockerfile 变体，以及 CI 测试 runner 和 csrc 构建缓存中引用 同一批镜像 tag…

### #24156 — [[Performance][KV Offload] Allocate exact-size pinned host slab via aclrtMallocHost](https://github.com/vllm-project/vllm-ascend/pull/24156)
- **作者**: Thymos2027  **时间**: 2026-12-01 22:56 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  For single-tier private CPU KV offloading (`NPUOffloadingSpec`, i.e., `NPUOffloadingWorker` with `mmap_region=None`), each canonical KV cache tensor was previously allocated via `torch.zeros((num_cpu_blocks, cpu_page_size_bytes), dtype=torch.int8, device="cpu…

### #24155 — [[BugFix] Allow GLM RecoverSSM with aligned AscendStore Decode](https://github.com/vllm-project/vllm-ascend/pull/24155)
- **作者**: drslark  **时间**: 2026-12-01 22:44 CST
- **标签**: module:tests, ready-precise
- **摘要**: ### What this PR does / why we need it?  In GLM-5.3-Flash P/D serving with MTP and `--use-replayssm`, hybrid AscendStore can select aligned Mamba pages on Decode while `--no-enable-prefix-caching` is set. The original RecoverSSM validator rejects this configuration during startup.  Remove the duplic…

### #24154 — [[BugFix][KV Pool] Initialize the Memcache Decode pool before expert-parallel serving](https://github.com/vllm-project/vllm-ascend/pull/24154)
- **作者**: zouyida2052  **时间**: 2026-12-01 22:22 CST
- **标签**: module:tests
- **摘要**: ﻿### What this PR does / why we need it?  A Decode worker can spend minutes allocating host memory for its Memcache KV pool while other ranks enter the next MoE expert dispatch. We observed this when a 1 GiB host-page allocation fell back to 2 MiB pages. Three workers took 637–641 seconds to allocat…
