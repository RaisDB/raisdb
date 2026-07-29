<div align="center">
  <a href="./README.md">English</a> | <a href="./README.zh-CN.md">简体中文</a>
</div>

---

<p align="center">
  <img src="https://raisdb.com/logo.svg" alt="RaisDB" width="128" />
</p>

<h1 align="center">RaisDB — AI 时代的数据库工作台</h1>

<p align="center">
  <strong>统一数据工作台，为 Agent 与人类而建。</strong>
  <br />
  40+ 引擎 · 原生 AI Agent · MCP 原生 · CLI & TUI · Rust 核心 · 本地优先
  <br />
  <a href="https://raisdb.com/download">下载</a> ·
  <a href="https://raisdb.com">官网</a> ·
  <a href="https://raisdb.com/docs">文档</a> ·
  <a href="https://github.com/RaisDB/raisdb/discussions">讨论区</a> ·
  <a href="https://github.com/RaisDB/raisdb/releases">发布</a>
</p>

<p align="center">
  <a href="https://github.com/RaisDB/raisdb/stargazers"><img src="https://img.shields.io/github/stars/RaisDB/raisdb?style=social" alt="GitHub Stars" /></a>
  <a href="https://github.com/RaisDB/raisdb/releases"><img src="https://img.shields.io/github/v/release/RaisDB/raisdb?color=blue" alt="Latest Release" /></a>
  <a href="https://raisdb.com/download"><img src="https://img.shields.io/badge/平台-macOS%20%C2%B7%20Linux%20%C2%B7%20Windows-blue" alt="Platforms" /></a>
  <a href="https://raisdb.com/pricing"><img src="https://img.shields.io/badge/价格-免费%20%E2%80%A2%20%249%2F%E6%9C%88%20Pro-success" alt="Pricing" /></a>
</p>

<p align="center">
  <img src="https://raisdb.com/screenshot/s2.png" alt="RaisDB 截图" width="800" />
  <br /><br />
  <img src="https://raisdb.com/screenshot/s7.png" alt="RaisDB ER 图" width="800" />
  <br /><br />
  <img src="https://raisdb.com/screenshot/s6.png" alt="RaisDB SSH 连接" width="800" />
</p>

---

> **本仓库是 RaisDB 的官方主页** —— 包含 Issues、讨论区、发布版本与更新日志。
> RaisDB 是**完全闭源**的商业软件（不以任何形式分发源代码）。如果你需要提交 Bug、
> 请求新数据库引擎或与团队交流，来这里就对了。

## RaisDB 是什么？

一个为现代技术栈打造的**统一数据工作台**。一个应用连接 PostgreSQL、MySQL、MongoDB、
Redis、Qdrant、ClickHouse、Supabase、Neon、Turso、CSV —— 以及更多，共 40+ 引擎。
基于极速 **Rust 核心**，完全在本地运行，永久免费支持最多 3 个连接。

传统工具是为人类手动操作设计的。RaisDB 同时面向 **AI Agent 和人类** —— 内置原生 AI
Agent、MCP、向量数据库、CLI、TUI、SSH 以及 20+ 种生产力工具。

## 为 AI 而生

- **原生 AI Agent** —— 用自然语言和数据对话。Agent 自动读取表结构、用正确的 SQL 方言
  生成查询、执行、解读结果，并串联多步操作（查询 → 转换 → 导出）。*"查询上季度消费最高的
  10 个客户"* → `正在生成查询 → 执行中 → 10 行 · 142 ms`。支持 Claude、OpenAI GPT、
  Gemini、Ollama（本地）及任何 OpenAI 兼容接口。
- **MCP 集成** —— RaisDB 可作为 MCP（Model Context Protocol）服务运行（`raisdb mcp`）。
  Claude Desktop、Cursor 等 AI 客户端可以直接通过 RaisDB 查询你的数据库。敏感列在返回
  结果前于服务端自动脱敏。
- **CLI & TUI** —— 完整的终端体验：`raisdb`（桌面应用）、`raisdb cli`（交互式 CLI）、
  `raisdb tui`（终端界面）、`raisdb mcp`（MCP 服务）。

<p align="center">
  <img src="https://raisdb.com/screenshot/s5.png" alt="AI Agent" width="720" />
</p>

## 为什么从 DBeaver / DataGrip / Navicat 切换

- **AI 原生** —— DBeaver 不认识你的向量库，也没有 MCP 服务。RaisDB 两者都有。
- **40+ 引擎，一个应用** —— 不再在 pgAdmin + RedisInsight + Compass + DataGrip 之间来回切换。
  关系型、NoSQL、向量、分析型、Serverless 及本地文件，全部在同一个工作台里。
- **本地优先，安全可靠** —— 连接凭证本地加密存储；查询走客户端 → 数据库直连，不经过任何
  第三方服务器。100% 本地凭证加密。
- **更快** —— Rust 核心，冷启动 <1s，常见查询响应 `<10ms`。
- **更便宜** —— $9/月（年付 $85），对比 DBeaver Pro $255/年、DataGrip $89/年 —— 而且后者
  都没有 AI Agent 和 MCP。

## 安装

从 [raisdb.com/download](https://raisdb.com/download) 或
[Releases](https://github.com/RaisDB/raisdb/releases) 页面下载：

| 平台 | 系统要求 | 安装包 |
|---|---|---|
| macOS (Apple Silicon) | macOS 12.0 或更高 | `*_aarch64.dmg` |
| macOS (Intel) | macOS 12.0 或更高 | `*_x64.dmg` |
| Windows | Windows 10 或更高 · 64 位 | `*_x64-setup.exe` |
| Linux x64 | Ubuntu 20.04+、Debian 11+ 或兼容发行版 | `*_amd64.AppImage` |
| Linux arm64 | 同上 | `*_aarch64.AppImage` |

免费下载 · 无需注册 · 本地优先。

## 支持的数据库

<p align="center">
  <img src="https://raisdb.com/logos/postgresql.svg" width="44" alt="PostgreSQL" />
  &nbsp;&nbsp;
  <img src="https://raisdb.com/logos/mysql.svg" width="44" alt="MySQL" />
  &nbsp;&nbsp;
  <img src="https://raisdb.com/logos/redis.svg" width="44" alt="Redis" />
  &nbsp;&nbsp;
  <img src="https://raisdb.com/logos/mongodb.svg" width="44" alt="MongoDB" />
  &nbsp;&nbsp;
  <img src="https://raisdb.com/logos/clickhouse.svg" width="44" alt="ClickHouse" />
  &nbsp;&nbsp;
  <img src="https://raisdb.com/logos/elasticsearch.svg" width="44" alt="Elasticsearch" />
  &nbsp;&nbsp;
  <img src="https://raisdb.com/logos/sqlite.svg" width="44" alt="SQLite" />
  &nbsp;&nbsp;
  <img src="https://raisdb.com/logos/qdrant.svg" width="44" alt="Qdrant" />
  &nbsp;&nbsp;
  <img src="https://raisdb.com/logos/milvus.svg" width="44" alt="Milvus" />
  &nbsp;&nbsp;
  <img src="https://raisdb.com/logos/pinecone.svg" width="44" alt="Pinecone" />
  &nbsp;&nbsp;
  <img src="https://raisdb.com/logos/supabase.svg" width="44" alt="Supabase" />
  &nbsp;&nbsp;
  <img src="https://raisdb.com/logos/neon.svg" width="44" alt="Neon" />
</p>

<p align="center"><em>… 以及更多，共 40+ 引擎</em></p>

完整列表：[raisdb.com/docs/connectors](https://raisdb.com/docs/connectors)

## 价格

| 版本 | 价格 | 包含 |
|---|---|---|
| **Starter** | 永久免费 | 3 个连接 · 每天 5 次 AI 请求 · 全部 40+ 引擎 · AI Agent · MCP · CLI/TUI · SSH 终端 |
| **Pro** | $9/月 · $85/年（省 20%） | Starter 全部功能，不限连接数和 AI 请求，数据同步、ER 图、SSH 隧道 |
| **Team** | 联系我们 | 私有部署 · B/S 架构 · SSO · RBAC · 审计日志 · 专属支持 |

> DBeaver Pro $255/年，DataGrip $89/年。RaisDB Pro $85/年 —— 还自带 AI Agent 和 MCP。

## 获取帮助

- 🐞 **发现 Bug？** [提交 Issue](https://github.com/RaisDB/raisdb/issues/new?template=bug.yml)
- 🔌 **想要支持的数据库？** [提交请求](https://github.com/RaisDB/raisdb/issues/new?template=connector.yml)
- 💡 **功能建议？** [告诉我们](https://github.com/RaisDB/raisdb/issues/new?template=feature.yml)
- 💬 **问题与讨论：** [GitHub Discussions](https://github.com/RaisDB/raisdb/discussions)
- 🔒 **安全问题：** 参见 [SECURITY.md](./SECURITY.md) · security@raisdb.com

## 路线图

公开路线图见 [ROADMAP.md](./ROADMAP.md)。高票功能请求优先开发 —— 用 👍 投票。

## 更新日志

[CHANGELOG.md](./CHANGELOG.md) —— 自 v0.1 以来的全部版本记录。

## 许可

RaisDB 是**专有软件**。本仓库仅包含产品主页、更新日志和社区反馈渠道 —— 不以任何形式
分发源代码。软件使用条款详见 [TERMS](./TERMS.md)。RaisDB 名称和徽标归 RaisDB 所有。
