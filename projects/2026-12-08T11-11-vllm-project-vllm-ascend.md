# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-12-08 19:11 CST

## AI 总结

以下是 **vllm-project/vllm-ascend** 仓库近期动态的中文摘要：

### 🐛 Issue 动态
*   **A3 跨机 MRV2 PP 性能受阻问题 (#25149)**：反馈在昇腾 A3 跨机 PP 场景下，MRV2 的 AIV 采样广播会长时间等待，导致 Prefill 计算被阻塞。
*   **GLM5.2 部署文档/镜像报错 (#25146)**：反馈使用最新的 v0.34.0rc1-a5 镜像在 A5 单机混部 GLM5.2 时按默认脚本报错，但在 0.32 镜像下可正常运行，需文档修正或排查兼容性。

### 🔧 PR 动态
**重要 Bug 修复：**
*   **采样广播阻塞修复 (#25150)**：针对上述 #25149 问题，通过 `HardwareProfile` 启用 A3 专属策略，将跨机 PP 采样广播改用 AI CPU，避免阻塞 Prefill Conv。
*   **MooncakeConnectorV1 输出异常修复 (#25153)**：修复了 MRv2 结合 MXFP8 C8 时，消费端可能输出重复 `!` 字符并丢失 MTP acceptance 的问题。
*   **SWA KV 缓存清理 (#25144)**：修复 V2 warmup 后未清理 masked draft SWA KV pages 导致推理出现非有限值的问题。

**性能优化与重构：**
*   **Qwen4Exp 性能优化 (#25152, #25143)**：优化 QSA 压缩缓存、GBSA out binding 和 rotary 路径；Rebase MoE 与 HC 优化并重用 token-row kernel。
*   **xlite KV 缓存重构 (#25151, #25147)**：重构 `XliteModelRunnerV2`，改为通过 layer name 解析 KV cache 注册，取代原先按位置绑定的设计。

**杂项与文档：**
*   **依赖更新 (#25154)**：为 v0.34 版本添加 `flashinfer_ascend_a3` 依赖。
*   **CI 构建优化 (#25148)**：使临时镜像标签基于构建 digest 唯一化，防止被 GC 误回收。
*   **文档修正 (#25145)**：修正 A2 多节点部署 MiniMax-M3.1-Flash 教程中的 `weight_nz_mode` 参数为 1。

### 🚀 Release 动态
*   **v0.30.0.post2 发布**：这是 vLLM Ascend v0.30.0 的首个补充版本。该版本主要聚焦于修复已知 Bug、扩展硬件使能、更新依赖项以及完善相关文档。

---

## 🐛 Issues

### #25149 — [[Bug] 昇腾 A3 跨机 MRV2 PP 的 AIV 采样广播会阻塞 Prefill 计算](https://github.com/vllm-project/vllm-ascend/issues/25149)
- **作者**: linnea-lin-00638949  **时间**: 2026-12-08 18:26 CST
- **摘要**: ### 运行环境  - 昇腾 A3，Prefill 四机同超节点，TP16 × PP4，Model Runner V2，Prefill 使用 eager 模式。 - Kimi K3 W4A8，P/D 分离，`max_num_batched_tokens=8192`。 - vLLM `62d4bc3c7e33b1b6c906e233e6af2d3506c482ca`，vLLM-Ascend `6c6c551857ddd80f4ddd97126d03c4681cb275a3`，CANN `9.3.0.P253`，TorchNPU `2.13.0.post1`。 - 全局 `HCCL_OP_EXPA…

### #25146 — [[Doc]: Feedback for `/zh-cn/latest/tutorials/models/GLM5.2.html`](https://github.com/vllm-project/vllm-ascend/issues/25146)
- **作者**: ij4ust  **时间**: 2026-12-08 18:04 CST
- **标签**: documentation, glm5, llm-model
- **摘要**: ### 📚 The doc issue  使用最新的镜像v0.34.0rc1-a5，A5单机混部GLM5.2，采用社区提供的默认脚本报错，相同配置在0.32镜像环境中可以正常拉起。 (Worker_TP3_EP3 pid=3129388) ERROR 12-02 15:33:08 [multiproc_executor.py:1223] gm_result = self.run_kernel(*args, **kwargs) (Worker_TP3_EP3 pid=3129388) ERROR 12-02 15:33:08 [multiproc_executor.py:1223] ^^^^^^…

## 🔀 Pull Requests

### #25154 — [[Misc][v0.34] Add FlashInfer Ascend A3 to runtime requirements](https://github.com/vllm-project/vllm-ascend/pull/25154)
- **作者**: tangdafu  **时间**: 2026-12-08 19:03 CST
- **标签**: documentation
- **摘要**: Add flashinfer_ascend_a3===0.1.0.dev0 to requirements.txt. Document its version, nightly index and Linux aarch64 wheel in the English and Chinese dependency guides. Verified the dependency pin and git diff --check. Installation and NPU tests were not run. Corresponding main PR: #25018.  - vLLM main:…

### #25153 — [[BugFix][MRV2] Restore C8 V scales for MooncakeConnectorV1](https://github.com/vllm-project/vllm-ascend/pull/25153)
- **作者**: Kunkun066  **时间**: 2026-12-08 18:50 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  MooncakeConnectorV1 consumers using MRv2 and MXFP8 C8 can emit repeated `!` characters and lose MTP acceptance when generation enters an untransferred 512-token kernel block in the final hybrid cache page.  V1 imports the kernel blocks covered by the prompt, …

### #25152 — [[Performance][Qwen4Exp 3/5] Optimize QSA cache, GBSA and rotary paths](https://github.com/vllm-project/vllm-ascend/pull/25152)
- **作者**: Nothing-98  **时间**: 2026-12-08 18:44 CST
- **标签**: documentation, module:tests, module:ops
- **摘要**: Consolidate the QSA compressed-cache, GBSA out binding, and rotary preparation changes from vllm-project/vllm-ascend#24539 for handoff.  Source head: 906c4c6dd22868b0e2464d41d6ee84ce06eee8cc. Base and rollback point: c0c6407859d9e3977f62a6292fca475dd9fd460b.  The staged tree matches the upstream mer…

### #25151 — [[Refactor][v0.34.0][xlite] Resolve KV cache registration by layer name](https://github.com/vllm-project/vllm-ascend/pull/25151)
- **作者**: SijieFu  **时间**: 2026-12-08 18:29 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  `XliteModelRunnerV2` handed flat adapters a shape-filtered cache **list**, and `extract_kv_cache` bound layers **positionally** from it — the design behind the GLM-5.2 decode-only precision loss on this branch: shared-indexer layers alias a full layer's `inde…

### #25150 — [[BugFix] 昇腾 A3 跨机 MRV2 PP 的采样广播使用 AI CPU](https://github.com/vllm-project/vllm-ascend/pull/25150)
- **作者**: linnea-lin-00638949  **时间**: 2026-12-08 18:28 CST
- **标签**: module:tests, module:core, ci-run
- **摘要**: ### 改动与原因  修复 #25149。在昇腾 A3 跨机 PP 场景中，MRV2 的采样广播可能长时间在 AIV 上等待尾段，导致前段 Prefill 的 Conv 无法与广播重叠。  - 通过现有 `HardwareProfile` 启用 A3 专属策略。初始化时复用 PP CPU group 的同机探测，只有跨机的 `pp_broadcast` 子组会写入 `hccl_op_expansion_mode=2`（AI CPU）。 - 所有 rank 通过 CPU group 获取同一份子组选择结果，按相同顺序分批建组，支持单机与跨机 PP 子组共存。 - 沿用 #20821 的独立广播组…

### #25148 — [[Misc] Make temp image tags unique per build digest](https://github.com/vllm-project/vllm-ascend/pull/25148)
- **作者**: czc-unac  **时间**: 2026-12-08 18:24 CST
- **标签**: ci/build
- **摘要**: ### What this PR does / why we need it?  In `Tag digest to prevent GC` of `.github/workflows/_schedule_image_build.yaml`, the temporary tag used to protect a single-arch digest from GC was:  ```text nightly-<pattern><suffix>-<arch>-temp ```  The tag name is deterministic and contains no per-build id…

### #25147 — [[Refactor][xlite] Resolve KV cache registration by layer name](https://github.com/vllm-project/vllm-ascend/pull/25147)
- **作者**: SijieFu  **时间**: 2026-12-08 18:16 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  `XliteModelRunnerV2` handed flat adapters a shape-filtered cache **list**, and `extract_kv_cache` bound layers **positionally** from it — the design behind the GLM-5.2 decode-only precision loss: shared-indexer layers alias a full layer's `index_k_cache` (x u…

### #25145 — [[Doc][Bug] Set weight_nz_mode to 1 in A2 multi-node DSpark example](https://github.com/vllm-project/vllm-ascend/pull/25145)
- **作者**: BlackScorpio19921109  **时间**: 2026-12-08 17:51 CST
- **标签**: documentation
- **摘要**: ### What  In the MiniMax-M3.1-Flash tutorial (A2 series W8A8 tab, Section 5.2 Multi-Node Deployment), change `"weight_nz_mode": 2` to `"weight_nz_mode": 1` in both the node 0 and node 1 serving scripts.  ### Why  On CANN 9.2.1 (Ascend 910B3), `weight_nz_mode=2` fails at model load when DSpark specul…

### #25144 — [[BugFix] Clear masked draft SWA KV pages after V2 warmup](https://github.com/vllm-project/vllm-ascend/pull/25144)
- **作者**: zhangjinchi0013  **时间**: 2026-12-08 17:43 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Clear floating-point draft SWA K/V pages for reserved block zero before scheduled inference follows dummy execution in the V2 runner. This prevents non-finite values in masked cache pages from reaching attention. Use the manager and kernel block sizes to cove…

### #25143 — [[Performance][Qwen4Exp] Rebase MoE and HC optimizations with token-row kernel reuse](https://github.com/vllm-project/vllm-ascend/pull/25143)
- **作者**: muziyuhui666  **时间**: 2026-12-08 17:35 CST
- **标签**: documentation, module:tests, module:ops, module:core, module:quantization
- **摘要**: ### What this PR does / why we need it?  Successor to #24541, prepared in a contributor-owned branch at the user's request so that review fixes can be maintained independently. The original PR remains open; this draft is not a request to merge both implementations.  Retains the original MoE shared-e…

## 🚀 Releases

### [v0.30.0.post2](https://github.com/vllm-project/vllm-ascend/releases/tag/v0.30.0.post2)
- **作者**: zzzzwwjj  **时间**: 2026-12-08 12:07 CST
- **摘要**: This is the first post release of vLLM Ascend v0.30.0. It includes the bug fixes, hardware enablement, dependency updates, and documentation updates merged into the v0.30.0 release branch after the v0.30.0 tag. vLLM stays at v0.30.0; CANN 9.2.1, torch_npu 2.10.0.post7, and Triton Ascend 3.6.0.post2 …
