# AGENTS.md

## Overview
Static Reveal.js slide deck (**Agentic Coding**) and portable follow-along hands-on kit (`OpenCode` + `Google Antigravity`). Zero build step; everything runs offline once served.

## Tech Stack
- **Presentation:** Plain HTML5, CSS3 (custom properties, light/dark themes, `prefers-reduced-motion`), vanilla JavaScript, and vendored **Reveal.js 5.2.1** (`RevealNotes`, `RevealHighlight`).
- **Fonts:** Self-hosted `Fraunces`, `IBM Plex Sans`, and `JetBrains Mono` under `deck/vendor/fonts/`.
- **Tooling / Verification:** Python 3 standard library (`http.server`, `scripts/check_site.py`).
- **Deployment:** `nginx:alpine` container (`Dockerfile`) published to GHCR via GitHub Actions.

## Folder Structure
- `deck/index.html` & `deck/style.css` — Main Reveal.js slide deck (speaker notes via `S`, AVP animated background via `A` or top-right button, theme selector).
- `deck/kit/index.html` — Follow-along exercise page with setup steps, QR code (`deck/kit/qr.svg`), and copyable prompts.
- `deck/kit/vibe-demo/` — Starter kit source files (`AGENTS.md`, `.agents/skills/`, `.opencode/`).
- `deck/kit/vibe-demo.tar.gz` — Packaged archive of `deck/kit/vibe-demo/` (must stay in sync with source).
- `deck/vendor/` — Vendored Reveal.js, plugins, and offline fonts (do not edit).
- `scripts/check_site.py` — Smoke test: serves `deck/`, validates local links/assets on `/` and `/kit/`, and verifies `vibe-demo.tar.gz` matches `deck/kit/vibe-demo/`.
- `.github/workflows/` — `ci.yml` (runs `check_site.py`) and `deploy.yml` (builds/pushes multi-arch Docker image to GHCR).
- `assets/` & `docs/screenshots/` — Repo icon and README screenshots.

## Commands
- **Run locally:**
  ```bash
  python3 -m http.server 4791 --bind 127.0.0.1 --directory deck
  ```
  - Slides: `http://127.0.0.1:4791/`
  - Kit: `http://127.0.0.1:4791/kit/`
- **Rebuild starter kit archive** (required after any edit to `deck/kit/vibe-demo/`):
  ```bash
  tar -czf deck/kit/vibe-demo.tar.gz -C deck/kit vibe-demo
  ```
- **Run checks / tests:**
  ```bash
  python3 scripts/check_site.py
  ```
- **Build container:**
  ```bash
  docker build -t kss2026 .
  ```

## Conventions & Guardrails
- Keep `deck/` self-contained with no external CDN dependencies so the presentation works offline.
- Whenever files under `deck/kit/vibe-demo/` change, regenerate `deck/kit/vibe-demo.tar.gz` (with LF line endings if on Windows) so CI (`scripts/check_site.py`) passes.
- Support both dark and light themes via CSS custom properties in `deck/style.css`, and respect `@media (prefers-reduced-motion: reduce)` for animations.
- Do not modify vendored files under `deck/vendor/`.
