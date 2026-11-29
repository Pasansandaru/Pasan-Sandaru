# Pasan Sandaru — Portfolio Website

Personal portfolio of **Pasan Sandaru** — Software Engineering & Network Engineering.

A single-file, zero-dependency static portfolio: landing page, about, technologies,
experience, contact — plus **7 project detail pages**. No frameworks, no build step,
fully offline-capable.

## Contents

| Path | What it is |
|---|---|
| `index.html` | The complete portfolio (HTML + CSS + JS + embedded images in one file) |
| `Pasan-Sandaru-CV.pdf` | Printable CV |
| `images/` | Original source images (profile photo, app screenshots, project visuals) |
| `.nojekyll` | Tells GitHub Pages to serve files as-is (do not delete) |

## Deploy on GitHub Pages

1. Create a new GitHub repository and push (or upload) everything in this folder.
2. Go to **Settings → Pages**.
3. Under *Build and deployment*, set **Source: Deploy from a branch**, **Branch: `main`**, **Folder: `/ (root)`**, then **Save**.
4. The site goes live at `https://<your-username>.github.io/<repo-name>/`.

## Featured projects

| # | Route | Project |
|---|---|---|
| 01 | `#/it-management` | IT Management & Work Report System |
| 02 | `#/credential-manager` | NeoN Credential Manager |
| 03 | `#/neon-browser` | NeoN Browser |
| 04 | `#/enterprise-it-infrastructure` | Enterprise System Administration & IT Infrastructure |
| 05 | `#/network-engineering` | Enterprise Network Engineering & Infrastructure Management |
| 06 | `#/cctv-surveillance` | CCTV Installation & Video Surveillance System Administration |
| 07 | `#/esms` | Engineering Store Management System (ESMS) — Windows Desktop Application |

## Images

All images are embedded inside `index.html` as base64, so the single file works
anywhere (double-click it, host it, no assets to lose). The `images/` folder keeps
the original source files for reuse:

| File | Used for |
|---|---|
| `profile-portrait.png` | Hero portrait |
| `app-it-management.jpg` | Project 01 — app screenshot |
| `app-credential-manager.jpg` | Project 02 — app screenshot |
| `app-neon-browser.jpg` | Project 03 — app screenshot |
| `enterprise-lab.jpg` | Project 04 — laboratory visual |
| `network-server-room.png` | Project 05 — server room |
| `network-industrial-panel.png` | Project 05 — control panel wiring |
| `network-control-panel.png` | Project 05 — device wiring |
| `cctv-cleanroom.png` | Project 06 — cleanroom CCTV |
| `esms-signin.png` | Project 07 — ESMS sign-in screen |
| `esms-dashboard.png` | Project 07 — ESMS dashboard |

## Editing

Everything lives in `index.html` — open it in any editor:

- **Colors** — CSS variables in the `:root` block at the top.
- **Text / sections / projects** — plain HTML, each view marked with comments
  (`<!-- VIEW: ... -->`), sections numbered (`01.`, `02.` …).
- **Images** — replace the base64 values, or swap `var(--img-*)` URLs in the
  `:root` block to point at files in `images/` instead.

## Tech

HTML5 · CSS3 · vanilla JavaScript (hash router, screenshot lightbox, reveal-on-scroll,
particle background) — no frameworks, no build step, no external requests.

---

© 2026 Pasan Sandaru · Designed & built by Pasan Sandaru
