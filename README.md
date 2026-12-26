# 🧬 Project Acritarch — Agent-First Docs & MCP Gateway

<!-- github-badges:start -->
[![Stars](https://img.shields.io/github/stars/rttss-sahil/project-acritarch?style=flat-square&logo=github)](https://github.com/rttss-sahil/project-acritarch/stargazers) [![Forks](https://img.shields.io/github/forks/rttss-sahil/project-acritarch?style=flat-square&logo=github)](https://github.com/rttss-sahil/project-acritarch/network/members) [![Watchers](https://img.shields.io/github/watchers/rttss-sahil/project-acritarch?style=flat-square&logo=github)](https://github.com/rttss-sahil/project-acritarch/watchers) [![Issues](https://img.shields.io/github/issues/rttss-sahil/project-acritarch?style=flat-square)](https://github.com/rttss-sahil/project-acritarch/issues) [![Pull Requests](https://img.shields.io/github/issues-pr/rttss-sahil/project-acritarch?style=flat-square)](https://github.com/rttss-sahil/project-acritarch/pulls) [![Contributors](https://img.shields.io/github/contributors/rttss-sahil/project-acritarch?style=flat-square)](https://github.com/rttss-sahil/project-acritarch/graphs/contributors)

[![Last Commit](https://img.shields.io/github/last-commit/rttss-sahil/project-acritarch?style=flat-square)](https://github.com/rttss-sahil/project-acritarch/commits) [![Commit Activity](https://img.shields.io/github/commit-activity/m/rttss-sahil/project-acritarch?style=flat-square)](https://github.com/rttss-sahil/project-acritarch/pulse) [![Top Language](https://img.shields.io/github/languages/top/rttss-sahil/project-acritarch?style=flat-square)](https://github.com/rttss-sahil/project-acritarch) [![Repo Size](https://img.shields.io/github/repo-size/rttss-sahil/project-acritarch?style=flat-square)](https://github.com/rttss-sahil/project-acritarch) [![License](https://img.shields.io/github/license/rttss-sahil/project-acritarch?style=flat-square)](https://github.com/rttss-sahil/project-acritarch) [![Release](https://img.shields.io/github/v/release/rttss-sahil/project-acritarch?include_prereleases&style=flat-square)](https://github.com/rttss-sahil/project-acritarch/releases) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](https://github.com/rttss-sahil/project-acritarch/pulls) [![Upstream](https://img.shields.io/badge/Upstream-InforttsOrg%2Fproject-acritarch-blue?style=flat-square&logo=github)](https://github.com/InforttsOrg/project-acritarch)

[![CI: Ci](https://github.com/rttss-sahil/project-acritarch/actions/workflows/ci.yml/badge.svg)](https://github.com/rttss-sahil/project-acritarch/actions/workflows/ci.yml)
<!-- github-badges:end -->

> **Status:** Scaffolding & Requirements Layer Complete
> **Operational Domain:** `docs.infortts.com`
> **Private Container Network Port:** `8035`

---

## 🚀 Overview

Acritarch is the decentralized knowledge indexing engine and Model Context Protocol (MCP) gateway for the Infortts Autonomous Swarm. It translates architectural blueprints, code schemas, and active tasks into developer-friendly websites and LLM-scannable protocols, allowing Meeseeks to navigate the codebase with supreme precision.

---

## 📂 Project Directory Structure

```
projects/acritarch/
├── .version               # Semantic version tracking
├── README.md              # Project onboarding & setup instructions
├── task.md                # Core requirements & specifications
├── dev.sh                 # Local dev orchestration script
├── validate-release.sh    # Release verification script
├── server/                # Python/Go MCP Server
│   ├── main.py            # MCP stdio/SSE server
│   ├── requirements.txt
│   └── parser.py          # Markdown structure indexing compiler
└── client/                # High-fidelity static or Flutter web reader
    ├── index.html
    ├── index.css          # Rocky-Vision styling rules
    └── main.js
```

---

## ⚡ Developer Setup & Orchestration

### 1. Requirements Compilation
* **Python SDK:** Python `3.10+` with standard MCP server frameworks or `uv`.
* **Static Assets:** Serve via Caddy or lightweight NodeJS backend.

### 2. Run Local Stack
To build, compile, and run the documentation website alongside the active MCP server concurrently:
```bash
./dev.sh
```

### 3. Release Verification
To verify Markdown parsing, run JSON-RPC schema tests, and auto-bump the semantic version:
```bash
./validate-release.sh
```

<!-- github-insights:start -->

---

## Star History

<a href="https://star-history.com/#rttss-sahil/project-acritarch&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=rttss-sahil/project-acritarch&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=rttss-sahil/project-acritarch&type=Date" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=rttss-sahil/project-acritarch&type=Date" />
  </picture>
</a>

## Contributors & Activity

<a href="https://github.com/rttss-sahil/project-acritarch/graphs/contributors">
  <img alt="Contributors" src="https://contrib.rocks/image?repo=rttss-sahil/project-acritarch" />
</a>

- [Pulse & Summary](https://github.com/rttss-sahil/project-acritarch/pulse) · [Commit Activity](https://github.com/rttss-sahil/project-acritarch/graphs/commit-activity) · [Contributors Graph](https://github.com/rttss-sahil/project-acritarch/graphs/contributors) · [Network Graph](https://github.com/rttss-sahil/project-acritarch/network) · [Issues](https://github.com/rttss-sahil/project-acritarch/issues) · [Pull Requests](https://github.com/rttss-sahil/project-acritarch/pulls)

<!-- github-insights:end -->
