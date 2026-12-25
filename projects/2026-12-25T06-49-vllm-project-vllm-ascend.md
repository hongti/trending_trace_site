# vllm-project/vllm-ascend — 动态追踪

> 生成时间: 2026-12-25 14:49 CST

## AI 总结

以下是 GitHub 仓库 **vllm-project/vllm-ascend** 最近动态的中文摘要：

### 🐛 Issue 动态
1. **MiniMax-M3.1-Flash 配置与性能问题**：
   - **文档滞后问题**： recipes.vllm.ai 上的预设配置 `ascend_a2_w4a8_pd` 仍未同步 PR #28382 中已验证的 A2 六机 PD（2 Prefill + 4 Decode）最新配置（#28449）。
   - **性能波动 Bug**： 在 v0.35.0rc 版本中，使用上述六机 PD 部署（48 NPUs）时存在严重的运行间性能方差问题，尤其在纯解码场景下表现最差（#28448）。
2. **新模型支持提案 (RFC)**： 提议在 vLLM-Ascend 上支持 **MOBIUS-1 (30B) 决策模型**。该模型非传统生成式 LLM，没有 LM Head，而是使用 FP32 读出矩阵和六个扩展头替代 token 生成（#28444）。

### 🔧 Pull Request 动态
**新特性与模型支持**
- **GLM-5.4 多 Token 预测 (MTP)**：在 Ascend 平台上为 GLM-5.4 模型引入多 Token 预测功能支持（#28443）。

**性能优化**
- **Flash 模型加速**：优化 Flash 模型在 Ascend 950 上的宽残差读出操作，降低广播向量矩阵形式的计算开销（#28451）。
- **Mistral 5 计算提速**：避免 Mistral 5 模型在 Ascend 950 上每次目标投影时重复进行 FP32 词表权重转换，改用现有 NPU matmul 提速（#28441）。
- **EC Transfer 优化**：在排序相似性匹配前先过滤图像哈希，显著减少候选数量，提升图像相似度缓存检索性能（#28442）。

**Bug 修复**
- **Muse Glimmer 生成异常**：修复启用静态内核编译时，Muse Glimmer 1.5 30B 模型出现重复 token 且无法输出 EOS 的问题，将 KV cache 写入保持常规路径（#28445）。
- **EPLB 测试失败**：修复单卡 CI 环境下因未注册 'stair' 策略和未设置 NPU dist_backend 导致的 EPLB 测试报错（#28440）。
- **测试服务器端口同步**：修复 E2E 测试中 `RemoteOpenAIServer` 在 `auto_port=True` 时未正确同步端口的 Bug（#28447）。

**文档与测试**
- 更新 Ascend A3/A2 上的 GLM-5.4 W8A8 权重 checkpoint 链接（#28446）。
- 重新运行相关 issues 测试用例以验证修复（#28450）。
- 自动翻译并更新了 32 个中文文档文件（#28435）。

### 🚀 Release 动态
近期无新的 Release 版本发布。

---

## 🐛 Issues

### #28449 — [[Doc] MiniMax-M3.1-Flash recipe preset ascend_a2_w4a8_pd still ships the pre-#28382 A2 six-host PD configuration](https://github.com/vllm-project/vllm-ascend/issues/28449)
- **作者**: daltonaiwen-collab  **时间**: 2026-12-25 14:38 CST
- **摘要**: ### 📚 The doc issue  **Summary**  PR #28382 updates the A2 six-host (2P + 4D) PD scripts in the MiniMax-M3.1-Flash tutorial (§5.3.1) to the validated configuration. The recipes.vllm.ai preset `ascend_a2_w4a8_pd` — applied **by default** on `ascend_910b` + `pd_cluster` + `ascend_w4a8_a2`, source revi…

### #28448 — [[Bug] MiniMax-M3.1-Flash A2 six-host PD (v0.35.0rc): large run-to-run performance variance, worst on decode-only](https://github.com/vllm-project/vllm-ascend/issues/28448)
- **作者**: daltonaiwen-collab  **时间**: 2026-12-25 14:37 CST
- **摘要**: ### 🐛 The issue  **Summary**  On a six-host A2 W4A8 PD deployment of MiniMax-M3.1-Flash (2 Prefill + 4 Decode, 48 NPUs), running the **exact configuration introduced by #28382** (vLLM-Ascend v0.35.0rc line, nightly build 2026-12-21, `w4a8c8` checkpoint, MooncakeConnectorV2 + Ascend router), three co…

### #28444 — [[RFC]: Support the MOBIUS-1 decision model (vllm-sr/mobius-1) on vLLM-Ascend](https://github.com/vllm-project/vllm-ascend/issues/28444)
- **作者**: jiangyunfan1  **时间**: 2026-12-25 14:20 CST
- **标签**: RFC
- **摘要**: ## Motivation  MOBIUS-1 (30B) is a **decision model**, not a generative LLM. It has no LM head: an FP32 readout matrix and six extension heads replace token generation. One bidirectional read of the input answers 1–128 typed questions (Choice, Yes/No, Score; Extract, Span, Verify, Relation, Box, Tra…

## 🔀 Pull Requests

### #28451 — [[Performance][Model] Speed up Flash wide residual reads on Ascend 950](https://github.com/vllm-project/vllm-ascend/pull/28451)
- **作者**: do420  **时间**: 2026-12-25 14:44 CST
- **摘要**: ### What this PR does / why we need it?  Flash's wide residual readout contracts three BF16 residual streams. On Ascend 950, the broadcasted vector-matrix form is expensive for Flash's 5,632-wide prefill chunks. Express the same contraction as a batched matrix-vector product and keep the upstream re…

### #28450 — [[Test][Upstream] rerun issues test case](https://github.com/vllm-project/vllm-ascend/pull/28450)
- **作者**: meiling6226  **时间**: 2026-12-25 14:39 CST
- **标签**: ci/build
- **摘要**: ### What this PR does / why we need it? rerun issues test case  ### Does this PR introduce _any_ user-facing change? No  ### How was this patch tested? By running the test vllm version:v0.35.0  ---  ### Checklist  #### Testing  - [ ] **Boundary / edge-case coverage**: I reviewed whether this change …

### #28447 — [[BugFix][Test] Sync RemoteOpenAIServer.port when auto_port=True](https://github.com/vllm-project/vllm-ascend/pull/28447)
- **作者**: xuanwang0  **时间**: 2026-12-25 14:34 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Fixes a bug in `tests/e2e/conftest.py` where `RemoteOpenAIServer.__init__` appends `--port <get_open_port()>` to `vllm serve` when `auto_port=True` (the default), but never updates `server_port` before setting `self.port = int(server_port)`.  As a result, `vl…

### #28446 — [[Doc][Recipe] Update the GLM-5.4 W8A8 checkpoint link for Ascend A3 and A2](https://github.com/vllm-project/vllm-ascend/pull/28446)
- **作者**: Wyz-134  **时间**: 2026-12-25 14:30 CST
- **标签**: documentation, recipe
- **摘要**: ### What this PR does / why we need it?  Use [Eco-Tech/GLM-5.4-w8a8](https://www.modelscope.cn/models/Eco-Tech/GLM-5.4-w8a8) in the A3/A2 weight table, Chinese translation and shared Ascend W8A8 recipe variant. This keeps the download link and the generated Prefill, Decode and benchmark commands con…

### #28445 — [[BugFix][Compilation] Keep Muse Glimmer KV cache writes on the regular path with static kernels](https://github.com/vllm-project/vllm-ascend/pull/28445)
- **作者**: yaya159456  **时间**: 2026-12-25 14:26 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  Fixes #27414  Muse Glimmer 1.5 30B repeated tokens and failed to emit EOS when static kernel compilation was enabled. Three identical greedy code requests produced three different token sequences. The default compiler returned a single sequence and finished b…

### #28443 — [[Feature][Model] Support multi-token prediction for GLM-5.4 on Ascend](https://github.com/vllm-project/vllm-ascend/pull/28443)
- **作者**: lijiahang226  **时间**: 2026-12-25 14:17 CST
- **标签**: module:tests, module:ops, module:core, module:quantization
- **摘要**: ### What this PR does / why we need it?  Refs #28085 (R02) · [Review the MTP changes only](https://github.com/lijiahang226/vllm-ascend/compare/1842480277951f6a4367e2115c2091088326eb2f...8d80dbfc6df9b2cf225a4b6dc6955cc1e4eab4ab)  This draft depends on #28115 at `de574ef2a`. Please hold the merge unti…

### #28442 — [[Performance][EC Transfer] Filter image hashes before sorting similarity matches](https://github.com/vllm-project/vllm-ascend/pull/28442)
- **作者**: run1999  **时间**: 2026-12-25 14:09 CST
- **标签**: module:tests
- **摘要**: ### What this PR does / why we need it?  With the optional image similarity cache enabled, a single shared hash band makes an image a candidate. On a replay of UI screenshots, a query had 373 candidate hashes on average and only 6.6 passed the Hamming filter. Sorting the full set adds work under the…

### #28441 — [[Performance][Model] Avoid repeated FP32 vocabulary weight casts for Mistral 5 on Ascend 950](https://github.com/vllm-project/vllm-ascend/pull/28441)
- **作者**: do420  **时间**: 2026-12-25 13:59 CST
- **摘要**: ### What this PR does / why we need it?  With an FP32 vocabulary head, Mistral 5 on Ascend converts the BF16 weight shard to FP32 at every target projection. On Ascend 950, use the existing NPU matmul with BF16 operands and FP32 output for eligible unquantized heads. Keep upstream logits processing …

### #28440 — [[BugFix][EPLB] Register stair policy in upstream EPLB_POLICIES and set NPU dist_backend](https://github.com/vllm-project/vllm-ascend/pull/28440)
- **作者**: Andy-swag  **时间**: 2026-12-25 13:58 CST
- **标签**: module:tests, module:core
- **摘要**: ### What this PR does / why we need it?  Fixes #27659  `tests/distributed/test_eplb_utils.py` fails on single-card Ascend CI for two separate reasons:  1. **`KeyError: 'stair'` in upstream `EplbState.create_policy()`**: `NPUPlatform.check_and_update_eplb_config` rewrites `parallel_config.eplb_config…

### #28435 — [[Doc] Translated Doc files 2026-12-25](https://github.com/vllm-project/vllm-ascend/pull/28435)
- **作者**: wjunLu  **时间**: 2026-12-25 13:49 CST
- **标签**: documentation, ci/build, module:tests, merge-conflicts
- **摘要**: ## Auto-Translation Summary  Translated **32** file(s) using `deepseek-v4.1-flash`:  - <code>/home/runner/_work/vllm-benchmarks/vllm-benchmarks/docs/source/locale/zh_CN/LC_MESSAGES/community/slash-commands.po</code> - <code>/home/runner/_work/vllm-benchmarks/vllm-benchmarks/docs/source/locale/zh_CN/…
