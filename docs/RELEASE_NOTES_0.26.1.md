# Mugi 0.26.1 — Public Beta

This release strengthens **multi-step tool chaining** so Mugi can combine search,
files, Calendar, Notes, Mail, Reminders, sandbox code, and subagents in one
coherent workflow, alongside a comprehensive **security, reliability, and
performance hardening pass** and **cleaner chat code-block legibility**.

**Requirements:** Apple Silicon (M-series) Mac required — Intel Macs are not
supported · macOS 26.2 or later.

## What's new

### Multi-Step Tool Chaining & Parallel Execution

- **Compound multi-tool turns** — retired artificial lookup caps and premature
  turn-stop cutoffs on foreground macOS, file, and search tools so Mugi can
  chain reads, edits, notes, reminders, and follow-up lookups cleanly in a
  single turn, while preserving clean handoff to background Kanban workers.
- **Parallel read-only tool batches** — independent read calls run concurrently
  with thread-safe catalog and inspector-trace propagation, cutting latency on
  multi-source research and inspection tasks.
- **Smoother long-file and multi-turn workflows** — fixed truncated file
  continuation on workspace-relative paths, enriched cross-turn tool receipts
  and spill handles, aligned tool parameter hints, and increased subagent
  delegation depth.
- **Taint-safe sandbox recovery** — after reading untrusted web content, the
  sandbox reliably switches to offline mode, detects blocked egress even inside
  shell pipelines, and offers interactive online recovery when you explicitly
  approve re-enabling network access.

### Security, Reliability & Performance Hardening

- **Tighter local & network boundaries** — bound the macOS bridge strictly to
  loopback, hardened WebViews, URL opens, CSP, webhooks, relays, mesh, and
  shell/AppleScript/path guards, moved relay tokens to Keychain, added
  WebSocket first-frame authentication, and pinned the bundled Python SHA-256.
- **Faster, steadier backend & UI** — offloaded blocking FastAPI routes off the
  event loop, switched file uploads to streaming, fixed SQLCipher error paths,
  JSONL write races, MLX lock handling, SSE updates, and Swift memory leaks.

### Chat UI Polish

- **Readable code blocks & Copy button** — lightened fenced code-block
  backgrounds so code sits comfortably on both Light and Dark themes, removed
  the heavy blue link override from the `Copy` action so it renders cleanly
  without an underline, and ensured code-block surfaces recolor immediately on
  appearance changes.

## After you update

- Restart Mugi if Sparkle asks you to.

Feedback welcome via GitHub issues.
