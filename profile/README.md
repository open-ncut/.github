# Open NCUT

面向 NCUT 校园的开源社区与基础设施项目组，致力于构建开放、轻量、可复用的校园应用与数据连接器。

## 项目一览

| 仓库 | 定位 | 技术栈 | 说明 |
| :--- | :--- | :--- | :--- |
| [`open-campus`](https://github.com/open-ncut/open-campus) | 应用主仓 | Rust (Axum + SQLite) / Expo Web | 校园社交软件主仓，集成 ATProto 兼容 XRPC 后端与前端工作流 |
| [`dlxy-reader`](https://github.com/open-ncut/dlxy-reader) | 数据源库 | Rust | 哆啦校园「校圈」只读客户端库，支持时间线、帖子详情、评论与热榜拉取 |
| [`social-app`](https://github.com/open-ncut/social-app) | 上游 Fork | TypeScript / React Native / Expo | 基于 `bluesky-social/social-app` 定制的客户端（`open-campus` 分支） |

## 架构关系

```mermaid
flowchart LR
  DLXY["哆啦校园 校圈"] --> Reader["dlxy-reader (Rust lib)"]
  Reader --> Server["open-campus / server (Axum + SQLite)"]
  Server <-->|ATProto XRPC| Client["social-app (open-campus 分支)"]
```

## 快速体验

```bash
git clone --recursive https://github.com/open-ncut/open-campus.git
cd open-campus
just dev
```

更多开发与部署说明请参见 [`open-campus/README.md`](https://github.com/open-ncut/open-campus#readme)。

## 参与贡献

- **提交问题或建议**：欢迎在对应仓库下提交 Issue。
- **提交代码**：Fork 目标仓库后基于默认开发分支创建特性分支，提交遵循 Conventional Commits（`feat:`、`fix:`、`docs:`、`chore:`），并确保本地检查与 CI 通过。
- **合规与隐私边界**：组织内所有校园数据源与工具均坚持只读优先、不收集/不提交个人敏感凭据的原则。如发现安全或隐私问题，请参阅 [SECURITY.md](https://github.com/open-ncut/.github/blob/main/SECURITY.md)。
