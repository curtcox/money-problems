# Decisions

Record decisions that later work depends on, with the date.

- 2026-11-12: Series structure fixed at trailer + ten episodes in two parts (The problem,
  Living with it); five QR codes per episode, one for the trailer.
- 2026-11-12: QR codes point at python.hashbin.page via HashBin CIDs, with lz-string
  fallback links in descriptions.
- 2026-11-20: Manim scenes live in this repository under `production/`, following the
  ManimOnline video series' pipeline (render.py, narrate.py, credits card). No TeX: all
  text is `Text`. The disclosure now credits Claude with animation code and production
  tooling too (README and the credits card; segment 1.8's narration names no roles).
