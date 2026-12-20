# verl-project/verl-recipe — 动态追踪

> 生成时间: 2026-12-20 13:32 CST

## AI 总结

以下是 GitHub 仓库 **verl-project/verl-recipe** 近期动态的简洁摘要：

### 📝 Issue 动态
- **#209 硬编码内网 LLM 判定地址与空密钥**
  - **问题说明**：代码文件 `deepeyes/deepeyes.py` 中默认的 LLM judge 地址被硬编码为明文的 HTTP 内网 IP，且 `api_key` 被固定为空（EMPTY）。
  - **影响**：该硬编码不仅导致程序在非内网环境下无法正常使用，还存在泄露内部网络拓扑结构的安全隐患。

### 🔀 PR 动态
- 近期暂无公开的 Pull Request 活动。

### 🚀 Release 动态
- 近期暂无新版本发布。

---

## 🐛 Issues

### #209 — [硬编码内网 LLM 判定地址与空密钥](https://github.com/verl-project/verl-recipe/issues/209)
- **作者**: Runningwater2357  **时间**: 2026-12-19 16:02 CST
- **摘要**: deepeyes/deepeyes.py:31     默认 judge 地址为明文 http 内网 IP，api_key 固定 EMPTY 影响：环境外不可用且泄露内网拓扑
