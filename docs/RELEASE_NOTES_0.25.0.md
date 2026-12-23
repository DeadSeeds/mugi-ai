# Mugi 0.25.0 — Public Beta

This release introduces **Structured World Models** across web, desktop apps,
code repositories, MCP/APIs, and connected hardware devices, **Mugi Capture
v0.2.0** for Chrome with one-click pairing, **Modern experience & native AppKit
transcript performance**, **Desktop UI safety guards**, and a broad security and
reliability hardening pass.

**Requirements:** Apple Silicon (M-series) Mac required — Intel Macs are not
supported · macOS 26.2 or later.

## What's new

### Structured World Models (Learned Playbooks & Recipes)

- **Five-domain durable memory for how tools actually work** — Mugi passively
  learns maps, rules, and reusable recipes for websites (`web`), native macOS
  apps (`desktop`), local git/CLI repositories (`cli`), connected MCP/API tools
  (`api`), and USB/serial hardware devices (`device`).
- **Approve & inspect before replay** — review learned playbooks, inspect
  recipe source code, check untrusted-source rule badges, and approve or delete
  hash-pinned skills directly in **Settings → Learned Sites**.
- **Proactive hints & compressive consolidation** — learned domain playbooks
  surface automatically when Mugi returns to a familiar site, repo, or device,
  with AST-verified, SHA-256 hash-pinned skills and automatic drift demotion.

### Mugi Capture v0.2.0 (Browser Extension)

- **One-click pairing & instant long-poll** — pair the Chrome extension from
  Mugi without copying tokens by hand, with instant job pickup and explicit
  per-tab confirmation dialogs.
- **Hardened capture boundaries** — final redirected URLs are checked against
  sensitive/authentication hosts and punycode domains on both the extension and
  local backend, MV3 confirmation dialogs survive service-worker suspension, and
  unnecessary `tabs` permission has been removed.

### Modern Experience, Transcript Performance & Drag/Export

- **Native AppKit chat transcript** — long conversations stay responsive while
  streaming, with proper initial column reflow, theme/Dynamic Type updates,
  and zero off-screen row rebuilds.
- **Modern navigator, chat & daily workflows** — refined workspace layout,
  draggable deliverables and Markdown/RTF exports, and improved Quick Panel
  polish.
- **oMLX 0.8.7 runtime support** — pinned oMLX engine upgrades with safe PID
  and crash detection during startup.

### Desktop UI Safety, Voice & Security Hardening

- **Desktop UI & Accessibility guards** — macOS password/permission prompts,
  active user input, and secure-input fields (including child browser renderers)
  automatically pause automation; target window/bundle IDs are verified before
  every step and destroyed AX elements fail closed instead of clicking stale
  coordinates.
- **Voice & audio reliability** — isolated microphone level metering eliminates
  47 Hz chat view redraws during hands-free sessions; push-to-talk release
  during startup cleanly cancels instead of leaving the microphone open, and
  missing audio input devices are handled gracefully without crashing.
- **Fail-closed security & stability fixes** — closed error-shaped prompt-taint
  bypasses, enforced path/taint checks on clipboard and vision tools, hardened
  MCP config/Keychain writes, and fixed SSE overflow resync, idle-claim
  lifetimes, and release-archive notarization stapling.

## After you update

- Restart Mugi if Sparkle asks you to.
- If you use **Mugi Capture** in Chrome, reload the extension and re-pair from
  **Settings → Extensions → Browser Capture** to pick up v0.2.0.

Feedback welcome via GitHub issues.
