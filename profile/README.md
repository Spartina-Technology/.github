# Spartina Technology (米草科技)

[Website preview](https://spartina-technology.github.io/spartina-tech-preview/) · [Team](https://spartina-technology.github.io/spartina-tech-preview/team.html) · [Tony Ye’s portfolio](https://1235357.github.io/)

## Public open-source repositories

**[Agent Continue](https://github.com/Spartina-Technology/agent-continue)** schedules browser chats. One profile can track eight chats and dispatch up to three at once. The optional Windows bridge can answer a health check while an operator pause blocks a command. [Trace a command](https://spartina-technology.github.io/agent-continue/) · [v6.8.3 release](https://github.com/Spartina-Technology/agent-continue/releases/tag/v6.8.3)

**[Universal Email MCP](https://github.com/Spartina-Technology/universal-email-mcp)** searches mail and prepares replies. Local sending requires a single-use approval for the saved draft. The cloud service also accepts jobs within an active `auto_send` grant. [Try a mock mailbox](https://github.com/Spartina-Technology/universal-email-mcp#2-run-the-offline-worked-trace-local-stdio) · [Compare local and cloud settings](https://github.com/Spartina-Technology/universal-email-mcp/blob/main/docs/ARCHITECTURE-BLOG.md)

**[Spartina Tech Preview](https://github.com/Spartina-Technology/spartina-tech-preview)** is a static, bilingual snapshot of the website. [Browse the preview](https://spartina-technology.github.io/spartina-tech-preview/)

## Worked trace: read-only default to approved action

What happens if someone fixes a typo after approving a local email? The draft changes, so its original approval no longer matches. The operator has to review the revised text.

![Local email draft: review the saved content, check approval and sending policy, then inspect the provider receipt.](https://raw.githubusercontent.com/Spartina-Technology/.github/main/assets/figures/02-agent-safety-and-mcp-architecture.svg)

<details>
<summary>Run the local checks with mock data</summary>

Use Node.js 22.5 or later. The test suite uses fixtures; no mailbox credentials are needed.

```bash
git clone https://github.com/Spartina-Technology/universal-email-mcp.git
cd universal-email-mcp
npm ci
npm run build
npm test
```

[Read the approval example](https://1235357.github.io/agent-delivery-handbook/notes/blog-email-02-sha256-approval.html) · [Edit the diagram](https://github.com/Spartina-Technology/.github/blob/main/assets/figures/02-agent-safety-and-mcp-architecture.drawio)

</details>

## Ecosystem map

<details>
<summary>Browser and mail clients, local tools, cloud service and tests</summary>

![Spartina project map, from clients to tools and offline checks](https://raw.githubusercontent.com/Spartina-Technology/.github/main/assets/figures/01-spartina-ecosystem-map.svg)

[Editable source](https://github.com/Spartina-Technology/.github/blob/main/assets/figures/01-spartina-ecosystem-map.drawio) · [Diagram checks](https://github.com/Spartina-Technology/.github/blob/main/scripts/render_sunlit_drawio_svg.py)

</details>
