# Work log

Moved from STATUS.md on 2026-12-12, when work moved to [TASKS.md](../TASKS.md). Kept as
history; new work is recorded as notes on tasks and in commit messages.

Newest first. One line per session: date, who, what changed, what was left unfinished.

- 2026-11-20 · Claude, directed by Curt Cox · Generated narration for all 95 segments and
  re-rendered every episode at 480p15 with its soundtrack (trailer 1.4 min, episodes 9.3 to
  11.7 min). Fixed phrase matching across paragraph breaks, added `check_holds.py` and
  lengthened the 2.4, 5.5 and 9.1 QR holds to 8 s. Script headings now carry the measured
  segment lengths. Left: listening pass, 1080p renders, director review.
- 2026-11-20 · Claude · Built the production pipeline (production/common.py, render.py,
  credits.py, check_qr.py; tools/narrate.py, make_qr_svgs.py, descriptions.py) and Manim
  scenes for the trailer and all ten episodes; all render at 480p15 and all QR cards
  decode. Corrected the V1.5b note (0.1's kept bits end …1001 and round up to …1010) and
  the 6.5 fact-check wording (8.17¢). Reviewed every episode on contact sheets; fixed an
  overlapping label in 6.3 and a 7.1 icon that resembled a car badge. Left: narration audio,
  1080p renders, director review.
- 2026-11-13 · Claude · Added AGENTS.md, CLAUDE.md and this file to orient agents and
  track work. Ran the snippet checker (0 problems), regenerated links (no change) and
  narration counts. HashBin `--check` was rate-limited partway; payloads it reached were
  MISSING.
- 2026-11-12 · Claude, directed by Curt Cox · Wrote the series bible, all eleven scripts,
  51 snippets with recorded output, the tools, the pronunciation dictionary and the
  generated QR link files (commit 161bf60).
