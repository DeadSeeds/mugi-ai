# Mugi 0.22.0 — Public Beta

This release is a **whole-app craft and personality** update: curated **Looks**
that color every room the same way, **Activity Animations** you can swap or
install yourself (including asking Mugi to build a pack), calmer chat and
Activity surfaces, and the display-scaling fixes from **0.21.0.1**.

**Requirements:** Apple Silicon (M-series) Mac required — Intel Macs are not
supported · macOS 26.2 or later.

## What's new

### Curated Looks across the whole app

- **Eight Looks** in **Settings → General → Appearance** — Studio, Paper,
  Botanical, Harbor, Nocturne, Obsidian, Tactile, and Slate — with live mini-card
  swatches, circular Accent picks, and a Prose control (System / Sans / Serif).
- The same Look now carries through Chat, Activity, Quick Panel, Today, Command
  Palette, Dashboard, Knowledge, Vault, Kanban, and Agents — cards, ink, and
  accents feel like one instrument instead of a pile of panes.

### Activity Animations & Animation Packs

- **Activity presence** offers **Ambient orb**, **Animations**, or **Hidden**
  at the top of the Activity rail (and from the Look switcher).
- Built-in packs: **Mugi Cat** (pixel-art cutout scenes, Look-aware ink) and
  **Kinetic Orbit** (smooth non-pixel-art orbital ribbons tuned to your Look and
  accent).
- Drop GIF, WebP, APNG, MP4/MOV, or PNG-sequence packs into
  `~/.mugi/AnimationPacks/`, or ask Mugi to install one with
  **`create_animation_pack`**. Reveal and Reload live in Settings.

### Calmer chat, Activity, and craft polish

- Chat work cards keep a steady height, name concrete tool sources (Brave,
  SearXNG, Terminal, Scratch computer…), and treat routine tool misses quietly
  instead of as alarms.
- Look/Trust pills left the chat header; rare settings stay in Settings.
- Light-mode verb sheen stays readable; Attention Strip focuses on real failures
  you can dismiss.

### Carried forward from 0.21.0.1

- Quick Panel, Modern main window, Dashboard, and first-run setup scale cleanly
  on MacBooks using macOS **Default** and **Larger Text** display resolutions.

## After you update

- Sparkle updates replace `Mugi.app` in `/Applications`; conversations, Vault,
  Knowledge, and personal memory stay untouched.
- Try a Look under **Settings → General → Appearance**, then set **Activity
  presence** to **Animations** and pick **Mugi Cat** or **Kinetic Orbit**.
- Everything in the [0.21.0 notes](RELEASE_NOTES_0.21.0.md) still applies
  (Scratch Computer, task splits, Quick Panel, Today, Vault, Knowledge).

## Known limitations

- **Apple Silicon required** — Intel Macs are not supported.
- **macOS 26.2 or later** is required.
- Custom Animation Packs play media you provide; Reduce Motion and the Animations
  switch still freeze motion to a still frame.

Feedback welcome via GitHub issues.
