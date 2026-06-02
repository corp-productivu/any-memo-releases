# AnyMemo — Releases & Site

Public home for **AnyMemo**, a macOS overlay for focused reading: one hotkey
drops a laser pointer, pen, and sticky notes over any window, then clears away.

- **Download:** see the [latest release](https://github.com/corp-productivu/any-memo-releases/releases/latest) (notarized, Apple Developer ID–signed DMG).
- **Landing page:** served from this repo via GitHub Pages — <https://corp-productivu.github.io/any-memo-releases/>.
- **Privacy:** [PRIVACY.md](PRIVACY.md) — AnyMemo collects nothing and needs no permissions.

> This repository hosts only the distributable artifacts (DMG) and the marketing
> site. The application **source code is private** and lives in
> `corp-productivu/any-memo`. Releases here are published from that private
> repo's notarization pipeline (`scripts/build_app.sh` → `make_dmg.sh` → `notarize.sh`).

Requires macOS 12+ · Apple Silicon & Intel.
