# Mugi 0.24.0 — Public Beta

This release brings **native MCP OAuth 2.1 and Connected Tools**, an **Evolvable
Personal Harness**, **Declarative Workflow Skills and an in-app Extensions
Studio**, plus runtime and chat reliability upgrades.

**Requirements:** Apple Silicon (M-series) Mac required — Intel Macs are not
supported · macOS 26.2 or later.

## What's new

### Native MCP OAuth 2.1 & Connected Tools

- **OAuth 2.1 out of the box** — connect remote Streamable HTTP MCP servers with
  PKCE, Dynamic Client Registration, macOS Keychain token storage, and automatic
  refresh on `401`, plus legacy SSE fallback.
- **Direct sign-in from Chat & Settings** — clickable OAuth links in chat take
  you straight to **Settings → Extensions → Connected Tools**, alongside a Chat
  header MCP status pill, quick-add remote URL bar, per-server tool allowlists,
  and multi-app MCP import (TOML/JSONC).
- **Hardened & reliable tool calls** — SHA-256 schema pin re-approval alerts,
  same-server read-only chaining without confirmation nags (still fail-closed on
  cross-source taint or local data reads), dead-session auto-recovery, 300s SSE
  read timeouts, and unambiguous bare-name MCP tool resolution.

### Evolvable Personal Harness

- **Standing rules, routines & reasoning modes** — author and review personal
  guardrails, routines, and portable packs in Settings, with front-door review
  cards across Chat, Today, and Activity.
- **Safety & feedback built in** — live rule simulator and shadowed-rule lint
  warnings, post-accept impact receipts, seatbelt pinning, auto-revert,
  rejection cooldowns, and deterministic foreground friction mining.

### Declarative Workflow Skills & Extensions Studio

- **Staged Workflow Skills** — run declarative multi-stage workflows with
  parameterized inputs, hard gates, SHA-256 evidence receipts, hash-pinned
  `.mugi-skill` bundles, scheduled (cron) and webhook triggers, Named Job
  binding, 1-hop handoffs, and an in-app Skill Eval Runner.
- **In-app Extensions Studio** — built-in `SKILL.md` editor, `+ New Plugin`
  scaffold, `/skill` and `/plan` composer autocomplete, **Import from Harness**
  sheet, multi-skill GitHub repo picker, skill pinning, update diffs, and
  archive restore.

### Runtime & chat reliability

- **Updated local stack** — bundled standalone Python `3.12.16` and `mlx-serve`
  `26.12.4` (fixing Qwen 4 KV-cache corruption on long cached-prefix prompts on
  M5 Macs and expanding concurrent request / saved prefix capacity up to 64).
- **Chat & composer polish** — automatic recovery from blank TextKit 1 composer
  layouts, docked composer on system-event and active-run threads, trailing
  emoji sign-off handling, per-turn read-campaign caps, unacked confirmation
  fast-fail, and clean poller teardown on profile switch.
