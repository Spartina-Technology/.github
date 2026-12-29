# Spartina Technology (米草科技)

[Website preview](https://spartina-technology.github.io/spartina-tech-preview/) · [Team](https://spartina-technology.github.io/spartina-tech-preview/team.html) · [Tony Ye’s portfolio](https://1235357.github.io/)

## Public open-source repositories

**[Agent Continue](https://github.com/Spartina-Technology/agent-continue)** schedules browser chats across Chrome, Edge, and Firefox (`8` bound tabs, `3` concurrent dispatches, `1.2s` same-origin spacing). The optional `26`-tool Windows Bridge adds a self-healing OpenSSH tunnel supervisor, L1–L6 diagnostics (`200` listener vs `403` stale key vs `423` operator pause), and a `Verify client read` workspace marker check. [Guide & trace](https://spartina-technology.github.io/agent-continue/) · [v6.8.3 release](https://github.com/Spartina-Technology/agent-continue/releases/tag/v6.8.3)

**[Universal Email MCP](https://github.com/Spartina-Technology/universal-email-mcp)** runs one TypeScript mail core in two modes: a zero-port local `node:sqlite` stdio server (`9` tools) requiring an out-of-band SHA-256 draft approval token, and an isolated OAuth 2.1 cloud engine (`27` tools) enforcing `sending_enabled` account gates, rolling 7-day weekly cap cooldowns, and tiered `DT:SPM` provider breathers. [Offline mock trace](https://github.com/Spartina-Technology/universal-email-mcp#2-run-the-offline-worked-trace-local-stdio) · [Architecture guide](https://github.com/Spartina-Technology/universal-email-mcp/blob/main/docs/ARCHITECTURE-BLOG.md)

**[Spartina Tech Preview](https://github.com/Spartina-Technology/spartina-tech-preview)** is a static bilingual snapshot of our systems and engineering architecture notes. [Browse the preview](https://spartina-technology.github.io/spartina-tech-preview/)

## Worked trace: read-only default to approved action

Fix a typo after approving a local email draft and the SHA-256 content hash changes, invalidating the single-use token before SMTP opens (`APPROVAL_INVALID`).

![Local email draft: review the saved content, check approval and sending policy, then inspect the provider receipt.](https://raw.githubusercontent.com/Spartina-Technology/.github/main/assets/figures/02-agent-safety-and-mcp-architecture.svg)

<details>
<summary>Run the offline checks with mock fixtures</summary>

Requires Node.js `>= 22.5.0` (no live mailbox credentials needed):

```bash
git clone https://github.com/Spartina-Technology/universal-email-mcp.git
cd universal-email-mcp
npm ci && npm run build && npm test
```

[SHA-256 approval note](https://1235357.github.io/agent-delivery-handbook/notes/blog-email-02-sha256-approval.html) · [Editable `.drawio`](https://github.com/Spartina-Technology/.github/blob/main/assets/figures/02-agent-safety-and-mcp-architecture.drawio)

</details>

## Ecosystem map

<details>
<summary>Browser and mail clients, local tools, cloud service, and offline tests</summary>

![Spartina project map, from clients to tools and offline checks](https://raw.githubusercontent.com/Spartina-Technology/.github/main/assets/figures/01-spartina-ecosystem-map.svg)

[Editable `.drawio`](https://github.com/Spartina-Technology/.github/blob/main/assets/figures/01-spartina-ecosystem-map.drawio) · [SVG compiler & validator](https://github.com/Spartina-Technology/.github/blob/main/scripts/render_sunlit_drawio_svg.py)

</details>
