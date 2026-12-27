# Mugi 0.26.0 — Public Beta

This release brings a **Unified Library** with instant lossless document indexing,
dramatic **app-wide speed and KV-cache responsiveness gains**, **Everyday Routines**
and the **Save to Mugi Library** macOS Service, smarter **Personal Memory**,
upgraded **voice echo cancellation and on-device dictation**, **Desktop UI safety
guards**, and a full **macOS accessibility & HIG polish pass**.

**Requirements:** Apple Silicon (M-series) Mac required — Intel Macs are not
supported · macOS 26.2 or later.

## What's new

### Unified Library & Instant Document Indexing

- **One Library for Notes, Sources, and Reports** — Vault, Knowledge, and Results
  now live together in a unified **Library** with drag-and-drop and Copy/Move
  menus between Notes, Sources, and Reports, plus **Save to Mugi Library** right
  from macOS Services and Quick Panel.
- **Instant lossless indexing + background AI summaries** — dropped documents
  become searchable immediately without waiting on blocking LLM calls, while
  background Stage-2 summaries, continuous Reading layout, native text/Markdown
  rendering, and Explore Connections fill in quietly behind the scenes.
- **Cleaner search ranking** — Stage-1 placeholder overviews are excluded from
  search results so your actual source passages rank first.

### Major Speed, Streaming & KV-Cache Improvements

- **Much faster long conversations** — expanded KV-cache trim headroom for
  128k–256k context windows and sticky thinking headers on deep threads eliminate
  repeated mid-turn full-prefill stalls; RAM-tiered prefix-cache defaults seed
  automatically on setup.
- **Responsive UI & backend under load** — moved all sync-only HTTP routes off
  the asyncio event loop, pooled model HTTP connections, cut cold tool load by
  over a second, migrated Kanban and Results to Swift `@Observable`, hoisted
  regex/formatter caches, and added typed in-place sidebar SSE updates.

### Everyday Routines, Onboarding & macOS Accessibility (HIG Polish)

- **Everyday Routines & humanized workspace** — built-in routine presets,
  decluttered Chat and Today chrome linked to the floating Dashboard, empty
  Kanban columns hidden by default, and a smoother first-run onboarding that
  overlaps Meet Your Assistant and Look selection with model download.
- **Accessibility, Dynamic Type & Reduce Transparency** — full macOS HIG polish
  across Library, Today, Activity, Kanban, Dashboard, Preferences, Mesh, and
  core shell controls, with proper labels, Dynamic Type scaling, and Reduce
  Transparency surfaces.

### Voice, Personal Memory & Desktop UI Reliability

- **Duplex voice & dictation** — dual-stream echo cancellation with
  ScreenCaptureKit system-audio reference, automatic headphone bypass, and
  contextual vocabulary hints for on-device SpeechAnalyzer dictation.
- **Smarter Personal Memory** — tighter separation between automatic post-turn
  capture and explicit `remember` calls, protection against overwriting real
  partner names or hometowns with vague words, cleaner same-thread tail recall,
  and fewer unnecessary background captures on simple greetings.
- **Desktop UI guards** — occlusion detection refuses clicks when another window
  covers the target, AXObserver-backed tree caching speeds up post-action settle,
  and budgeted closed-menu discovery helps Mugi inspect macOS menus safely.

## After you update

- Restart Mugi if Sparkle asks you to.

Feedback welcome via GitHub issues.
