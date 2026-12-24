# Spartina Technology (米草科技)

Our browser extension keeps conversations moving. The optional Windows bridge gives an agent tools on a computer. Our email server lets a team review a draft before it leaves a mailbox. Each project below links to its source and setup guide.

[Website Preview](https://spartina-technology.github.io/spartina-tech-preview/) · [Team](https://spartina-technology.github.io/spartina-tech-preview/team) · [Agent Continue Docs](https://spartina-technology.github.io/agent-continue/) · [Ecosystem Map](#ecosystem-map) · [Public Repositories](#public-open-source-repositories) · [Worked Safety Trace](#worked-trace-read-only-default-to-approved-action) · [Safety Architecture](#fail-closed-agent-safety-architecture) · [Advisor: Zhentong (Tony) Ye](https://1235357.github.io/)

---

## Ecosystem Map

![Spartina Open-Source Ecosystem](../assets/figures/01-spartina-ecosystem-map.svg)

*Figure 1 — Local-to-cloud layers across Spartina's public open-source tools ([editable `.drawio` source](../assets/figures/01-spartina-ecosystem-map.drawio)). Edge browser/CLI clients connect through MCP JSON-RPC or OAuth 2.1 to fail-closed tool planes backed by offline mock fixtures and GitHub Actions CI.*

---

## Public Open-Source Repositories

| Repository | Primary Role | Runtime & Protocol Surface | Offline Verification & Links |
| :--- | :--- | :--- | :--- |
| **[`agent-continue`](https://github.com/Spartina-Technology/agent-continue)** | Browser task scheduler and optional Windows bridge (`v6.3.0`). | Up to eight chats per profile and three concurrent dispatches. The Windows bridge offers 18 core tools and eight optional desktop tools. | [`v6.3.0` Release](https://github.com/Spartina-Technology/agent-continue/releases/tag/v6.3.0) · [Docs](https://spartina-technology.github.io/agent-continue/) · [Engineering Blog](https://github.com/Spartina-Technology/agent-continue/blob/main/docs/ENGINEERING-BLOG.md) |
| **[`universal-email-mcp`](https://github.com/Spartina-Technology/universal-email-mcp)** | Provider-agnostic email MCP server & multi-account serverless email engine (`v0.2.0`). | **9-tool** local stdio MCP (`node:sqlite`, zero open ports) + **27-tool** Streamable HTTP `/mcp` + REST `/api/v1/*` + OAuth 2.1 (`PKCE S256`) on Vercel + Neon Postgres. | [Repository](https://github.com/Spartina-Technology/universal-email-mcp) · [Architecture Guide](https://github.com/Spartina-Technology/universal-email-mcp/blob/main/docs/ARCHITECTURE-BLOG.md) · [Engineering Note](https://1235357.github.io/agent-delivery-handbook/notes/blog-universal-email-mcp.html) · [Isolation Policy](https://github.com/Spartina-Technology/universal-email-mcp/blob/main/docs/ARCHITECTURE_ISOLATION.md) |
| **[`spartina-tech-preview`](https://github.com/Spartina-Technology/spartina-tech-preview)** | Static public preview of the Spartina Technology website and team directory. | Pre-rendered static bilingual site (`EN`/`ZH`) hosted on GitHub Pages with verified asset integrity checks. | [Live Preview](https://spartina-technology.github.io/spartina-tech-preview/) · [Team](https://spartina-technology.github.io/spartina-tech-preview/team) · [Advisor Portfolio](https://1235357.github.io/) |

---

## Worked Trace: Read-Only Default to Approved Action

Start with a mock mailbox. The inspector lists the local tools. The test suite checks how drafts and approvals work without sending a real message.

```bash
git clone https://github.com/Spartina-Technology/universal-email-mcp.git
cd universal-email-mcp
npm ci && npm run build

# 1. Inspect the 9 local stdio tools against deterministic mock fixtures (read-only default)
npx --yes @modelcontextprotocol/inspector --cli   env EMAIL_MCP_CONFIG="$PWD/examples/mock-accounts.json"       EMAIL_MCP_DATA_DIR="$(mktemp -d)"   node dist/index.js --method tools/list

# 2. Run the repository tests
npm test
```

1. **Discovery & Sanitized Read**: The MCP client enumerates accounts and reads a message; external HTML is stripped and tagged `untrusted-external` before entering model context.
2. **Local Tamper-Evident Draft**: `email_create_draft` or `email_reply` writes a `0600` local draft (`drft_...`) and computes a SHA-256 content hash without contacting any outbound server.
3. **Out-of-Band Human Approval**: An operator mints a single-use approval token outside the agent shell (`node dist/cli/approve.js`) bound to the exact account, draft ID, and SHA-256 hash.
4. **Policy-Gated Execution**: Outbound delivery succeeds only when global `EMAIL_ENABLE_SEND=true`, per-account `send.enabled=true`, allowlists, and submission budgets all pass—and the token is burned *before* SMTP submission so retries cannot replay.

---

## Fail-Closed Agent Safety Architecture

![Fail-Closed Agent Safety Architecture](../assets/figures/02-agent-safety-and-mcp-architecture.svg)

*Figure 2 — Six-stage defense chain separating untrusted external data from irreversible outbound actions ([editable `.drawio` source](../assets/figures/02-agent-safety-and-mcp-architecture.drawio)).*

---

## Engineering Standards

| Principle | Concrete Mechanism | Observable Guarantee |
| :--- | :--- | :--- |
| **Access controls** | The email service checks send policy and approval. The Windows bridge has a separate desktop-control setting. | Check the effective tool list on each installation before granting access. |
| **Untrusted-Input Isolation** | External message bodies are sanitized and labeled `untrusted-external`; private/loopback IMAP/SMTP hosts and header CRLF injections are blocked before sockets open. | Prompt injection inside inbound content cannot self-mint approval tokens or pivot into internal networks. |
| **Secret Redaction & Least Privilege** | Credentials stay server-side or in OS key storage; tokens, passwords, and URL credentials are scrubbed before logs hit `stderr` or audit files. | Stdio MCP streams remain clean JSON-RPC and CI logs expose only masked addresses and SHA-256 fingerprints. |
| **Editable figures** | Edit the Draw.io sources and regenerate their SVGs. | Run `python scripts/render_sunlit_drawio_svg.py --check` to catch a stale export. |

---

## Team & Public Preview

Explore the [Spartina Technology Website Preview](https://spartina-technology.github.io/spartina-tech-preview/) and [Team Directory](https://spartina-technology.github.io/spartina-tech-preview/team) (founders, core team, academic advisors, and External Advisor [Zhentong (Tony) Ye](https://1235357.github.io/)).
