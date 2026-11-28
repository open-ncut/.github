# Open NCUT

北方工业大学（NCUT）开源校园项目组，做简单好用的校园工具。

## 仓库一览

- [`open-campus`](https://github.com/open-ncut/open-campus)：校园社交主仓（Rust 后端 + Web 前端）
- [`dlxy-reader`](https://github.com/open-ncut/dlxy-reader)：读取哆啦校园「校圈」内容的 Rust 只读库
- [`social-app`](https://github.com/open-ncut/social-app)：基于 Bluesky 改的客户端（`open-campus` 分支）

数据流：`哆啦校园 → dlxy-reader → open-campus 后端 ↔ social-app 前端`

## 快速体验

```bash
git clone --recursive https://github.com/open-ncut/open-campus.git
cd open-campus && just dev
```

详细用法见 [`open-campus/README.md`](https://github.com/open-ncut/open-campus#readme)。

## 参与贡献

- **提建议或代码**：欢迎发 Issue 或 PR，提交信息写清楚，改完跑通本地检查和测试。
- **文档规范**：组织内所有文档必须用**简单直白的语言**，**单篇阅读 < 1 分钟**，**全部文档总阅读 < 10 分钟**。
- **隐私与安全**：只读公开信息，不收集、不提交个人账号和凭据。发现安全问题请看 [SECURITY.md](https://github.com/open-ncut/.github/blob/main/SECURITY.md)。
