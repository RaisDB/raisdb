<div align="center">
  <a href="./README.md">English</a> | <a href="./README.zh-CN.md">简体中文</a>
</div>

---

<p align="center">
  <img src="https://raisdb.com/logo.svg" alt="RaisDB" width="128" />
</p>

<h1 align="center">RaisDB — The database workbench for the AI era</h1>

<p align="center">
  <strong>Unified Data Workbench, For Agents & Humans.</strong>
  <br />
  40+ engines · Native AI Agent · MCP-native · CLI & TUI · Rust core · Local-first
  <br />
  <a href="https://raisdb.com/download">Download</a> ·
  <a href="https://raisdb.com">Website</a> ·
  <a href="https://raisdb.com/docs">Docs</a> ·
  <a href="https://github.com/RaisDB/raisdb/discussions">Discussions</a> ·
  <a href="https://github.com/RaisDB/raisdb/releases">Releases</a>
</p>

<p align="center">
  <a href="https://github.com/RaisDB/raisdb/stargazers"><img src="https://img.shields.io/github/stars/RaisDB/raisdb?style=social" alt="GitHub Stars" /></a>
  <a href="https://github.com/RaisDB/raisdb/releases"><img src="https://img.shields.io/github/v/release/RaisDB/raisdb?color=blue" alt="Latest Release" /></a>
  <a href="https://raisdb.com/download"><img src="https://img.shields.io/badge/platform-macOS%20%C2%B7%20Linux%20%C2%B7%20Windows-blue" alt="Platforms" /></a>
  <a href="https://raisdb.com/pricing"><img src="https://img.shields.io/badge/pricing-Free%20%E2%80%A2%20%249%2Fmo%20Pro-success" alt="Pricing" /></a>
</p>

<p align="center">
  <img src="https://raisdb.com/screenshot/s2.png" alt="RaisDB Screenshot" width="260" />
  &nbsp;&nbsp;
  <img src="https://raisdb.com/screenshot/s7.png" alt="RaisDB ER Diagram" width="260" />
  &nbsp;&nbsp;
  <img src="https://raisdb.com/screenshot/s6.png" alt="RaisDB SSH Connections" width="260" />
</p>

---

> **This repository is the official home of RaisDB** — issues, discussions,
> releases, and changelog. The application is **fully closed-source** (no source
> code is distributed in any form). If you want to report a bug, request a
> connector, or chat with the team, you're in the right place.

## What is RaisDB?

A **unified data workbench** for the modern stack. One app for PostgreSQL, MySQL,
MongoDB, Redis, Qdrant, ClickHouse, Supabase, Neon, Turso, CSV — and many more, 40+ engines in all.
Built on a blazing-fast **Rust core**, runs locally on your machine, and free
forever for up to 3 connections.

Traditional tools were built for humans clicking around. RaisDB is designed for
**both AI agents and humans** — with native AI Agent, MCP, vector databases, CLI,
TUI, SSH, and 20+ built-in tools.

## Built for AI

- **Native AI Agent** — Chat with your data in plain language. The agent reads
  schema, writes SQL in the correct dialect, executes queries, interprets results,
  and chains multiple operations (query → transform → export). *"Top 10 customers
  by revenue last quarter"* → `Writing query → running → 10 rows · 142 ms`.
  Supports Claude, OpenAI GPT, Gemini, Ollama (local), and any OpenAI-compatible endpoint.
- **MCP Integration** — Works as a Model Context Protocol server (`raisdb mcp`).
  AI clients like Claude Desktop and Cursor can query your databases directly
  through RaisDB. Sensitive columns are masked server-side before results are returned.
- **CLI & TUI** — Full terminal interface: `raisdb` (desktop app), `raisdb cli`
  (interactive CLI), `raisdb tui` (terminal UI), `raisdb mcp` (MCP server).

<p align="center">
  <img src="https://raisdb.com/screenshot/s5.png" alt="AI Agent" width="720" />
</p>

## Why switch from DBeaver / DataGrip / Navicat

- **AI-native** — DBeaver doesn't speak to your vector DB or run an MCP server. RaisDB does both.
- **40+ engines, one app** — stop juggling pgAdmin + RedisInsight + Compass + DataGrip.
  Relational, NoSQL, vector, analytics, serverless, and local files in one workspace.
- **Local-first & secure** — credentials are encrypted and stored locally; queries
  go client → database directly, never through third-party servers. 100% local
  credential encryption.
- **Faster** — Rust core, sub-1s cold start, `<10ms` typical query response.
- **Cheaper** — $9/mo (or $85/yr) vs. $255/yr (DBeaver Pro) or $89/yr (DataGrip),
  with the AI agent and MCP server that neither has.

## Install

Download from [raisdb.com/download](https://raisdb.com/download) or the
[Releases](https://github.com/RaisDB/raisdb/releases) page:

| Platform | Requirement | Asset |
|---|---|---|
| macOS (Apple Silicon) | macOS 12.0 or later | `*_aarch64.dmg` |
| macOS (Intel) | macOS 12.0 or later | `*_x64.dmg` |
| Windows | Windows 10 or later · 64-bit | `*_x64-setup.exe` |
| Linux x64 | Ubuntu 20.04+, Debian 11+, or compatible | `*_amd64.AppImage` |
| Linux arm64 | same | `*_aarch64.AppImage` |

Free download · No account required · Local-first.

## Connect any database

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

<p align="center"><em>… and many more — 40+ engines in total</em></p>

Full list: [raisdb.com/docs/connectors](https://raisdb.com/docs/connectors)

## Pricing

| Tier | Price | Highlights |
|---|---|---|
| **Starter** | Free forever | 3 connections · 5 AI requests/day · all 40+ engines · AI Agent · MCP · CLI/TUI · SSH terminal |
| **Pro** | $9/mo · $85/yr (save 20%) | Everything in Starter, unlimited connections + AI, data sync, ER diagram, SSH tunnel |
| **Team** | Contact us | Private deployment · B/S architecture · SSO · RBAC · audit logs · dedicated support |

> DBeaver Pro is $255/yr. DataGrip is $89/yr. RaisDB Pro is $85/yr — and bundles
> the AI agent and MCP server that neither has.

## Get help

- 🐞 **Found a bug?** [Open an issue](https://github.com/RaisDB/raisdb/issues/new?template=bug.yml)
- 🔌 **Want a connector?** [Request one](https://github.com/RaisDB/raisdb/issues/new?template=connector.yml)
- 💡 **Feature idea?** [Suggest it](https://github.com/RaisDB/raisdb/issues/new?template=feature.yml)
- 💬 **Questions & discussion:** [GitHub Discussions](https://github.com/RaisDB/raisdb/discussions)
- 🔒 **Security issue:** See [SECURITY.md](./SECURITY.md) · security@raisdb.com

## Roadmap

Public roadmap lives in [ROADMAP.md](./ROADMAP.md). Top-voted feature requests
get shipped first — vote with 👍 on the linked issues.

## Changelog

[CHANGELOG.md](./CHANGELOG.md) — every release since v0.1.

## License

RaisDB is **proprietary software**. This repository contains the product home,
changelog, and community-feedback channels only — no source code is distributed
in any form. See [TERMS](./TERMS.md) for use of the application. The RaisDB name
and logo are trademarks of RaisDB.
