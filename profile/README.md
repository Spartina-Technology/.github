# Spartina Technology (米草科技)

Applied AI infrastructure, cross-browser automation, and MCP tooling engineered with explicit security boundaries and machine-verified documentation.

[Agent Continue Docs](https://spartina-technology.github.io/agent-continue/) · [Agent Continue v5.6.0](https://github.com/Spartina-Technology/agent-continue/releases/tag/v5.6.0) · [Universal Email MCP](https://github.com/Spartina-Technology/universal-email-mcp) · [Maintainer Profile](https://github.com/1235357) · [Portfolio](https://1235357.github.io/)

---

## Public Open-Source Repositories

| Repository | Scope & Architecture | Verification & Links |
| :--- | :--- | :--- |
| **[`agent-continue`](https://github.com/Spartina-Technology/agent-continue)** | Manifest V3 multi-turn browser scheduler (Chrome, Edge, Firefox) paired with a reboot-resilient 26-tool Windows/Linux MCP bridge (`127.0.0.1:39140..39150`), OpenAI Tunnel stdio + OAuth 2.1 HTTPS relay security parity, DPAPI key protection, and redacted `audit.jsonl`. | [`v5.6.0` Release](https://github.com/Spartina-Technology/agent-continue/releases/tag/v5.6.0) · [Docs](https://spartina-technology.github.io/agent-continue/) · [Architecture Diagram](https://github.com/Spartina-Technology/agent-continue/blob/main/docs/figures/agent-continue-architecture.svg) · [Engineering Blog](https://github.com/Spartina-Technology/agent-continue/blob/main/docs/ENGINEERING-BLOG.md) |
| **[`universal-email-mcp`](https://github.com/Spartina-Technology/universal-email-mcp)** | Provider-agnostic MCP server (`27` MCP tools) and policy-bounded GitHub Actions / Vercel deployment control plane for reading, searching, threading, drafting, and sending email with masked address logging and SHA-256 fingerprint probes. | [Repository](https://github.com/Spartina-Technology/universal-email-mcp) · [Architecture Diagram](https://github.com/Spartina-Technology/universal-email-mcp/blob/main/docs/figures/universal-email-mcp-architecture.svg) · [Architecture Blog](https://github.com/Spartina-Technology/universal-email-mcp/blob/main/docs/ARCHITECTURE-BLOG.md) |

---

## Core Engineering Standards

- **Fail-Closed Permissions & Secret Redaction**: Scoped tool allowlists, default-off desktop execution guards (`COMPUTER_USE_TOOLS`), OS-protected Admin Keys (Windows DPAPI), and deterministic token/path redaction before persistence or logs leave the host.
- **Inspectable System Diagrams & Contracts**: Every active public repository ships bespoke Draw.io→SVG topology diagrams rendered cleanly with automated node-collision, edge-pill proximity, and privacy gates alongside grounded [`ARCHITECTURE-BLOG.md`](https://github.com/Spartina-Technology/universal-email-mcp/blob/main/docs/ARCHITECTURE-BLOG.md) / [`ENGINEERING-BLOG.md`](https://github.com/Spartina-Technology/agent-continue/blob/main/docs/ENGINEERING-BLOG.md) specifications.
- **Dual-OS Automated Verification**: Releases and public documentation pass deterministic build checks, Playwright UI/layout checks, and Windows/Linux unit suites before shipping.
