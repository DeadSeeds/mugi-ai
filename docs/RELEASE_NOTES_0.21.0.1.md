# Mugi 0.21.0.1 — Public Beta

A hotfix on **0.21.0** so Quick Panel and the rest of the app scale cleanly on
MacBooks using macOS **Default** and **Larger Text** display resolutions, not
only **More Space** or wide external monitors.

---

## Fixed

### Quick Panel no longer overflows its rounded glass on Default-scaled MacBooks

On MacBook displays running at **Default** scaling, Quick Panel opened narrower
than its SwiftUI composer's 560 pt minimum width, pushing the `+` button, send
button, and footer tip outside the rounded glass and clipping them at the window
edge. Quick Panel now sizes consistently for the active display, never imposes a
larger SwiftUI minimum than its host frame, and refreshes its bounds when you
move across monitors or change display scaling.

### Main window, Dashboard, and first-run adapt to smaller displays

- **Main window (Modern):** Opening a wide inspector (such as Knowledge Chat) on
  a 1100 pt default or narrowed window now yields width so the centre pane keeps
  its minimum reading width instead of sliding behind floating panels.
- **Saved window frames:** Restoring a window last used on a wide external
  display or **More Space** now shrinks and clamps inside the current display's
  visible frame.
- **Dashboard & First-run setup:** Dashboard min/max bounds no longer invert on
  narrower displays, and the setup/license window clamps to shorter laptop
  screens so action buttons never sit behind the Dock.

---

## Upgrade notes

- Sparkle will offer this build to anyone on **0.21.0** or earlier (build 32 → 33).
- Everything in the [0.21.0 notes](RELEASE_NOTES_0.21.0.md) still applies.

---

## Known limitations

- Mugi requires **Apple Silicon** (M-series) and macOS 26.2+; Intel Macs are not
  supported.

---

Feedback welcome via GitHub issues.
