# Wilderness Ready — course site (GitHub Pages)
Ting Dec 12, 2026: "Build it correctly please from GitHub."
Pattern: CourseForge (tinglott.github.io/courseforge). NOT published yet — parent browser task publishes.

## Publish pack
- Account: tinglott (tinglott@gmail.com) — confirm account before creating
- New public repo: `wilderness-ready`
- Upload entire contents of this `site/` folder to repo root (index.html at root, .nojekyll included)
- Settings → Pages → Deploy from branch: main / (root)
- Live URL will be: https://tinglott.github.io/wilderness-ready/
- Verify live: modules, both videos play, audio plays, quiz works, field-guide.html opens, PDF links open

## Size warning
Site total ~138MB. Largest: analog-land-navigation.mp4 38MB, manuals 22MB + 25MB, audiobook ~47MB.
All under GitHub's 100MB per-file limit, but web-UI upload of files this size is slow/fragile.
Preferred: git push from a machine with credentials, or upload in batches (index+field-guide+notion+images first, then manuals, then video/audio).
Optional later: compress manual PDFs and video to shrink repo.

## Structure
- index.html — course home: 5 modules w/ progress (localStorage), 2 embedded videos, 7 audiobook chapters, quick-reference chart, 5 Notion templates, 10-question interactive quiz, downloads. No external dependencies (only outbound link: shop.artistrystore.com).
- field-guide.html — Lights-Out Field Guide offline app
- assets/manuals/ 4 PDFs · assets/video/ 2 MP4 · assets/audio/ 7 MP3 (Parts 1–6 + companion; Part 7 study-guide script exists, audio not yet rendered) · assets/notion/ 5 templates MD+CSV + setup guide · assets/images/ chart

## Copy rules kept
Education-only disclaimer up top + footer, no survival/income guarantees, safety-correct bleach/tourniquet/snakebite/solar guidance.
Price/name still Ting's call ($37 vs $27 launch) — site carries no price, works for JVZoo/Whop delivery link either way.
Flagged bonuses (IUL, Ancient Wisdom) NOT included.
