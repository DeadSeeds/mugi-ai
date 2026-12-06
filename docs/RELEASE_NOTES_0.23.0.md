# Mugi 0.23.0 — Public Beta

This release is a major **architecture simplification, security hardening, and
local-model upgrade**: Mugi collapses 281 fragmented built-in tools into a
clean, self-describing **35-tool native toolset** with zero probabilistic chat
steering, brings **Qwen 4 35B-A3B** to the recommended Apple Silicon lineup,
adds **adversarial prompt-injection and MCP supply-chain hardening**, ships a
**native macOS web-verification unlock window**, adds **isolated CLI software
intake**, and introduces **7-day undo for forgotten memories** plus **encrypted
Remote Access** for the iOS companion.

**Requirements:** Apple Silicon (M-series) Mac required — Intel Macs are not
supported · macOS 26.2 or later.

## What's new

### Cleaner, faster native agent architecture

- **Consolidated 35-tool native toolset** — built-in capabilities now live in
  clean, action-based resource tools with explicit JSON-schema enums (`board`,
  `file_tools`, `jobs`, `knowledge`, `mac`, `mail`, `media`, `schedule`,
  `skills`, `web_tools`, `cli_tools`, `mugi_doctor`, `sandbox`), replacing 281
  fragmented tools.
- **No more silent chat hijacking** — probabilistic steering classifiers and
  hidden pre-execute redirects are gone. Ordinary messages stay in fast direct
  chat; multi-step task plans run only when you ask with `/plan` or when a
  conversation explicitly files Kanban work.
- **Faster follow-up turns & retired utility model** — compressed prompts,
  sticky thinking-off within a turn for KV prefix cache reuse, and retirement
  of the separate utility model (embeddings stay local on MLX; background
  helpers reuse your active chat model when idle).

### Qwen 4 35B-A3B recommended MLX lineup

- **Qwen 4 35B-A3B on 32 GB+ Apple Silicon Macs** — recommended across 32 GB
  (4-bit), 36 GB (4-bit MTP), 48 GB (6-bit MTP), and 64 GB+ (8-bit) unified
  memory tiers on `mlx-serve 26.12.1+`, with RAM-aware preflight that accounts
  for SSD-streamed n-gram tables and Qwen 4's published thinking/non-thinking
  sampling recipes.
- **Inkling 2 Mini (8-bit)** stays recommended for 24 GB Macs and remains
  available as an optional download for every Mac.

### Adversarial security hardening & native web unlock

- **Prompt-injection & exfiltration defenses** — untrusted external content
  (web pages, email, MCP responses, attachments) taints the active turn, strips
  hidden HTML and invisible Unicode instructions, wraps payloads in a per-turn
  cryptographic nonce envelope, blocks silent exfiltration to novel URLs, and
  auto-switches the Scratch Computer sandbox offline when tainted.
- **MCP schema pinning & web automation DLP** — approved MCP tool schemas are
  SHA-256 pinned with description quarantine, and `web_act` runs behind a host
  allowlist, SSRF-blocking proxy, and outbound DLP gate.
- **Native macOS web unlock window** — bot-protected pages escalate cleanly
  through Chrome TLS impersonation and an inline **Unlock site** card powered
  by a native macOS `WKWebView` window, followed by silent offscreen follow-up
  reads once verified (clear cookies anytime in **Settings → Connections → Web
  & Search**).

### CLI software intake, 7-day memory undo & Remote Access

- **Isolated CLI software intake** — install CLI tools into isolated Mugi
  Homebrew, prebuilt Apple Silicon binary, isolated npm, or Python venv roots
  with confirmation, inspect/remove them in **Settings → Permissions → Shell &
  Local Tools → Installed CLI Tools**, or paste a tool URL/repo in chat for
  Mugi to inspect, set up, and learn subcommands.
- **7-day undo for forgotten memories** — forgotten facts hide immediately from
  prompts and search while staying restorable for 7 days under **Settings → You
  → Recently forgotten**, alongside fact-based deictic forget and durable Touch
  ID unlock tickets.
- **Remote Access (connect from anywhere)** — pair the iOS companion over LAN
  with pinned TLS, direct Tailscale, or an opt-in end-to-end encrypted
  Cloudflare blind relay that never sees plaintext.

## After you update

- Sparkle updates replace `Mugi.app` in `/Applications`; conversations, Vault,
  Knowledge, and personal memory stay untouched.
- If you run a 32 GB+ Apple Silicon Mac, open **Settings → Models** to explore
  the new **Qwen 4 35B-A3B** recommendations (and update `mlx-serve` to
  `26.12.1+` when prompted).
- Everything in the [0.22.1 notes](RELEASE_NOTES_0.22.1.md) still applies
  (Bookshelf expert, pausable local VLM / Apple Vision OCR, Curated Looks,
  Activity Animations, Scratch Computer, Quick Panel, Today, and Vault).

## Known limitations

- **Apple Silicon required** — Intel Macs are not supported.
- **macOS 26.2 or later** is required.
- Mesh networking and Remote Access relay remain opt-in and off by default.

Feedback welcome via GitHub issues.
