# Spartina Technology (米草科技)

We build tools that let AI assistants run tasks on a PC and work with email. Here’s what to check when a chat returns the wrong marker or a meeting time changes after approval.

[Agent Continue v6.8.6](https://github.com/Spartina-Technology/agent-continue) · [Universal Email MCP](https://github.com/Spartina-Technology/universal-email-mcp) · [Website preview](https://spartina-technology.github.io/spartina-tech-preview/) · [Team](https://spartina-technology.github.io/spartina-tech-preview/team) · [Tony Ye’s portfolio](https://1235357.github.io/)

![Two examples. The chat returns PEAR for a file containing PLUM, so the read is unverified. An email changes from 10 am to 11 am and needs fresh approval.](https://raw.githubusercontent.com/Spartina-Technology/.github/main/assets/figures/03-two-checks.svg)

**Did this chat read the file?** [Verify client read](https://spartina-technology.github.io/agent-continue/#ac-steps-title) creates a fresh marker on the PC. Give the chat only the path. If the reply differs, check which folder the client can reach.

**Is this still the draft I approved?** Editing the meeting time changes the draft’s SHA-256 hash. The local mail server rejects the old approval before contacting the provider. [Follow one draft](https://1235357.github.io/agent-delivery-handbook/notes/blog-email-02-sha256-approval.html) · [Edit the diagram](https://github.com/Spartina-Technology/.github/blob/main/assets/figures/03-two-checks.drawio)

## Replay a failed tool call

From an [Agent Continue](https://github.com/Spartina-Technology/agent-continue) checkout at [`v6.8.6`](https://github.com/Spartina-Technology/agent-continue/releases/tag/v6.8.6) (which includes `v6.8.5` and [9dde5ce](https://github.com/Spartina-Technology/agent-continue/commit/9dde5ceaf8327bd5e81ebb1742ddb137085690e9)) with Node.js 22.13 or later, run

```sh
node --test --test-name-pattern="a second session rejection" bridge/upstream-mcp-federation.test.mjs
```

The test simulates four pairs of session errors. After one retry, the bridge reports the last reply. [v6.8.4](https://github.com/Spartina-Technology/agent-continue/releases/tag/v6.8.4) reported 404 even when the second call returned 400. [Switch the second reply](https://1235357.github.io/agent-delivery-handbook/notes/blog-ac-03-l1-l6-recovery.html#last-session-reply).

<details>
<summary>Browser scheduling and the Windows bridge (Agent Continue v6.8.6)</summary>

Chrome, Edge and Firefox can each track up to 8 chats per profile. The scheduler starts up to 3 dispatches at once and spaces them at least 1.2 seconds apart on the same origin. `v6.8.5`–`v6.8.6` add a pre-write `unknown` guard, no-composer TDZ fix, zero-PII pre-write telemetry, persisted memory-warn cooldowns, seeded auto-update generation, live EN/ZH `/ui` browser policy card sync, Gemini approval deadlock recovery (`v6.8.4`), and `keepWarm` session persistence alongside 18 core tools and 8 opt-in desktop tools. [Installation and diagnostics](https://spartina-technology.github.io/agent-continue/)

</details>

<details>
<summary>Run the mail tests without a real mailbox (480 offline tests)</summary>

Use Node.js 22.5 or later and npm 10 or later. All 480 tests across 51 suites use stand-ins for mail servers.

```sh
git clone https://github.com/Spartina-Technology/universal-email-mcp.git
cd universal-email-mcp
npm ci && npm run build && npm test
```

[Local mode](https://github.com/Spartina-Technology/universal-email-mcp#2-run-the-offline-worked-trace-local-stdio) exposes 9 tools over standard input and output. [Cloud mode](https://github.com/Spartina-Technology/universal-email-mcp/blob/main/docs/ARCHITECTURE-BLOG.md) exposes 27 tools, emits RFC 8058 one-click unsubscribe headers on single-recipient outreach mail (isolated from transactional receipts), clears resolved IMAP `last_error` on sync recovery, and reports rolling 7-day quota counts in `email_daily_report`.

![Local email draft: review the saved content, check approval and sending policy, then inspect the provider receipt.](https://raw.githubusercontent.com/Spartina-Technology/.github/main/assets/figures/02-agent-safety-and-mcp-architecture.svg)

[Editable mail diagram](https://github.com/Spartina-Technology/.github/blob/main/assets/figures/02-agent-safety-and-mcp-architecture.drawio)

</details>

<details>
<summary>Trace three requests through access checks, actions and results</summary>

![Three independent paths. Compare a client reply with its file, inspect a cloud send result, or find a rejected approval after editing a local draft.](https://raw.githubusercontent.com/Spartina-Technology/.github/main/assets/figures/01-spartina-ecosystem-map.svg)

[Editable `.drawio`](https://github.com/Spartina-Technology/.github/blob/main/assets/figures/01-spartina-ecosystem-map.drawio) · [SVG compiler & validator](https://github.com/Spartina-Technology/.github/blob/main/scripts/render_sunlit_drawio_svg.py)

</details>

<details>
<summary>Shipped platform systems: Studio V27, Forge R42, and WeFlow / Grass R42</summary>

- **Spartina Studio V27.** Built by Yingda Yu and the Spartina Technology team. Ships a unified hover-live gallery, 16:9 desktop series, `2,417` tests, `20/20` Museum Rooms, Post #18 EN/ZH, and the 3D bare-phone/with-case PBR customizer ([case study](https://1235357.github.io/projects/spartina-studio.html) · [live customizer](https://studio.spartina.tech/customize)).
- **Forge R42 and WeFlow / Grass R42.** Built by Yingda Yu and the Spartina Technology team. Forge R42 cuts console text noise by `80%`, removes all raw ports behind a same-origin `/api/wb/` proxy, and passes `493` frontend and `1,521` backend tests. Grass R42 adds the unified project asset router, 3-state local vision circuit breaker, MCP `404` single-retry discovery, and bounded poller backoff, open-sourced in `weflow/agentops/asset_router_cb.py` alongside the append-only DAG + SQLite FTS5 ledger ([repository](https://github.com/1235357/weflow-harness)).
- **Northwestern Forge × Zebra v1.2.2.** Evidence-based documentation verification archive ([case study](https://1235357.github.io/projects/zebra-techdocs.html)).

</details>
