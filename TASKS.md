# Money Problems: work

The work list for this repository, in [Tasklines](https://github.com/curtcox/todo/blob/v0.2.0/docs/formats/tasklines.md):
what is done and what remains. Agents: see "Work tracking" in [AGENTS.md](AGENTS.md).
Decisions are in [docs/decisions.md](docs/decisions.md); the work log up to 2026-11-20 is in
[docs/work-log.md](docs/work-log.md). `@curt` is the director.

Last updated: 2026-12-25.

Pre-production writing is complete in draft: all eleven scripts and all 51 QR snippets
exist, and `tools/check_snippets.py` passes with 0 problems. The scripts were cut to two or
three ideas each on 2026-12-25 (`^script-simplify`), and the graphics and narration still
follow the longer versions (`^scene-recut`, `^renarrate`). Graphics are built in draft:
`production/` holds Manim Community scenes for the trailer and all ten episodes, one Scene
per segment. Narration audio exists for every segment (ElevenLabs, "Curt Cox 2"), and every
episode renders and stitches at 480p15 with its soundtrack (`render.py N -ql`), each beat
placed by the audio's character timings. All 51 QR cards decode at 1080p (`check_qr.py`)
and every card stays up at least 8 s (`check_holds.py`).

Per-episode stages are tasks with one part per episode, named `^<stage>-epN`. The table below
holds what is measured, not what is done. "Open" is the number of unconfirmed items in the
episode's **Fact check before recording** list (recount with the command in AGENTS.md).

| # | Episode | Snippets | Open fact checks | Words |
|---|---|---|---|---|
| 0 | Trailer | 1 ✓ | 1 | 257 |
| 1 | The dime that doesn't exist | 5 ✓ | 6 | 845 |
| 2 | Inside a double | 5 ✓ | 5 | 701 |
| 3 | Where it bites | 5 ✓ | 5 | 728 |
| 4 | What goes wrong | 5 ✓ | 5 | 788 |
| 5 | Every language, the same answer | 5 ✓ | 8 | 701 |
| 6 | Rounding is a policy | 5 ✓ | 7 | 698 |
| 7 | Fractions of a penny | 5 ✓ | 5 | 713 |
| 8 | Splitting the penny | 5 ✓ | 4 | 757 |
| 9 | Doing money right | 5 ✓ | 3 | 759 |
| 10 | When the fixes fail | 5 ✓ | 5 | 716 |

Script stages: **Draft** (written, passes the checker) → **Reviewed** (`^script-review`) →
**Locked** (`^script-lock`: fact checks closed, snippets frozen for QR upload). Snippets ✓
means they run natively and match their recorded output; it does not mean they have been
tried in Python Online. Graphics are **Draft** (every segment renders and was reviewed on
480p contact sheets) until `^render-1080p` makes them **Final**.

- @curt Director and owner can:decide,review,release,secrets,ops,legal
- @claude Coding agent can:python,js,tests,docs
- @hashbin hashbin.org, where QR payloads are stored

## Scripts

All eleven scripts are written and pass the checker.

- [ ] Director review of each script ^script-review needs:review who:curt
  - [ ] Episode 0: Trailer ^script-review-ep0 needs:review who:curt
  - [ ] Episode 1: The dime that doesn't exist ^script-review-ep1 needs:review who:curt
  - [x] Episode 2: Inside a double ^script-review-ep2 needs:review who:curt done:2026-12-31
    Owner 2026-12-31 (asked in session): read the trailer and episode 1, approve episodes 2 to 10 as written, then watch each finished episode once.
  - [x] Episode 3: Where it bites ^script-review-ep3 needs:review who:curt done:2026-12-31
    Owner 2026-12-31 (asked in session): read the trailer and episode 1, approve episodes 2 to 10 as written, then watch each finished episode once.
  - [x] Episode 4: What goes wrong ^script-review-ep4 needs:review who:curt done:2026-12-31
    Owner 2026-12-31 (asked in session): read the trailer and episode 1, approve episodes 2 to 10 as written, then watch each finished episode once.
  - [x] Episode 5: Every language, the same answer ^script-review-ep5 needs:review who:curt done:2026-12-31
    Owner 2026-12-31 (asked in session): read the trailer and episode 1, approve episodes 2 to 10 as written, then watch each finished episode once.
  - [x] Episode 6: Rounding is a policy ^script-review-ep6 needs:review who:curt done:2026-12-31
    Owner 2026-12-31 (asked in session): read the trailer and episode 1, approve episodes 2 to 10 as written, then watch each finished episode once.
  - [x] Episode 7: Fractions of a penny ^script-review-ep7 needs:review who:curt done:2026-12-31
    Owner 2026-12-31 (asked in session): read the trailer and episode 1, approve episodes 2 to 10 as written, then watch each finished episode once.
  - [x] Episode 8: Splitting the penny ^script-review-ep8 needs:review who:curt done:2026-12-31
    Owner 2026-12-31 (asked in session): read the trailer and episode 1, approve episodes 2 to 10 as written, then watch each finished episode once.
  - [x] Episode 9: Doing money right ^script-review-ep9 needs:review who:curt done:2026-12-31
    Owner 2026-12-31 (asked in session): read the trailer and episode 1, approve episodes 2 to 10 as written, then watch each finished episode once.
  - [x] Episode 10: When the fixes fail ^script-review-ep10 needs:review who:curt done:2026-12-31
    Owner 2026-12-31 (asked in session): read the trailer and episode 1, approve episodes 2 to 10 as written, then watch each finished episode once.
  Review the shorter scripts of 2026-12-25 (^script-simplify); the longer drafts are in git history before that.
- [ ] Close the 54 open fact-check items ^fact-checks
  Counts per episode are in the table above. Most can be settled by running code or citing a primary source; some need the director.
  - [ ] Episode 5: run `0.1 + 0.2` with each installed toolchain and confirm the on-screen output; check the TC39 Decimal proposal's current stage ^fact-ep5
    JavaScript, Java, C, Go, Rust, Ruby, Swift, SQLite.
    2026-12-25: the TC39 Decimal claim was cut from the script; only the toolchain runs are left.
  - [ ] Episode 7: watch *Office Space* and confirm film details ^fact-ep7 who:claude
    Amount, timeline, characters, *Superman III* reference.
    2026-12-25: the script no longer mentions Superman III or names the characters.
    Owner 2026-12-31 (asked in session): no need to watch the film. Check the amount and the timeline against published sources, and cut any detail that can't be confirmed.
  - [ ] Episodes 9 and 10: confirm error-message text and seeded output on Python 3.14 in Python Online ^fact-ep9-10
    2026-12-25: the error messages were cut from the scripts; only q09-05's seeded output is left.
  - [ ] Historical and legal claims in episodes 4, 6 and 8 ^fact-history
    Vancouver Stock Exchange, Patriot missile, Canadian penny, EU Regulation 1103/97, Alabama paradox.
    2026-12-25: the Patriot missile and Canadian penny were cut from the scripts; Vancouver, the EU regulation and Alabama are left.
- [ ] Lock each script once its fact checks are closed ^script-lock after:fact-checks,script-review
  - [ ] Episode 0: Trailer ^script-lock-ep0
  - [ ] Episode 1: The dime that doesn't exist ^script-lock-ep1
  - [ ] Episode 2: Inside a double ^script-lock-ep2
  - [ ] Episode 3: Where it bites ^script-lock-ep3
  - [ ] Episode 4: What goes wrong ^script-lock-ep4
  - [ ] Episode 5: Every language, the same answer ^script-lock-ep5
  - [ ] Episode 6: Rounding is a policy ^script-lock-ep6
  - [ ] Episode 7: Fractions of a penny ^script-lock-ep7
  - [ ] Episode 8: Splitting the penny ^script-lock-ep8
  - [ ] Episode 9: Doing money right ^script-lock-ep9
  - [ ] Episode 10: When the fixes fail ^script-lock-ep10
- [x] Rework every script for a viewer with no context who watches once: 2-3 ideas each, plain talk ^script-simplify who:claude done:2026-12-25
  All eleven rewritten to 2-3 ideas, about 740 words each; check_snippets.py reports 0 problems, no snippet or QR link changed; a cold read of the narration alone was done and its findings fixed.

## Code samples and QR codes

- [ ] Open every fallback link in [qr-links.md](qr-links.md) in Python Online and confirm each snippet runs within the 5-second Auto-run limit and prints its `.out` exactly ^python-online-check
- [ ] Freeze snippets, stage them and upload to hashbin.org with one long retention period ^qr-upload who:claude after:script-lock
  `node tools/qr-links.mjs --upload`, then upload `build/hashbin-upload/`.
  The director chooses the account and the retention period.
  Owner 2026-12-16 (asked in session): keep the snippets for 10 years (120 months)
  Owner 2026-12-31 (asked in session): use the owner's own HashBin account, 10 years, approved at sign-in. It shares the $25 total agreed for live checks; state the price before uploading.
- [ ] Confirm every QR payload is stored ^qr-stored after:qr-upload
  `node tools/qr-links.mjs --check` until every row is stored; it is rate-limited, so be patient.
  As of 2026-11-13 the check reported payloads MISSING.
- [-] Scan a few QR codes from a screen with a phone ^qr-phone-scan needs:ops who:curt after:qr-stored
  Owner 2026-12-31 (asked in session): folded into ^graphics-review.

## Narration

- [x] Voice "Curt Cox 2" confirmed by the director ^voice done:2026-11-20
- [x] Audio generated for all 95 segments ^narration-audio done:2026-11-20
  `python3 tools/narrate.py N`, about 101,500 characters, into `build/narration/audio/` (gitignored), with `durations.json`.
  `narrate.py` applies `pronunciations.pls` itself and skips unchanged segments, so a script edit regenerates only the segments it touches.
- [x] Segment timings in the scripts' headings set from the narrated renders ^segment-timings done:2026-11-20
- [-] Listen for mispronounced code names and other slips; extend `pronunciations.pls` and re-run `narrate.py` for the affected segments ^listening-pass needs:review who:curt after:renarrate
  By ear. Running `narrate.py` spends ElevenLabs credits: director's go-ahead.
  The existing audio is of the longer scripts; wait for ^renarrate.
  Owner 2026-12-31 (asked in session): read the trailer and episode 1, approve episodes 2 to 10 as written, then watch each finished episode once. Listening is part of ^graphics-review: note misread code names there, extend pronunciations.pls and re-run narrate.py for those segments.
- [ ] Narrate the shorter scripts ^renarrate who:claude after:script-review
  `python3 tools/narrate.py N`: every segment changed, about 42,000 characters in all; spends ElevenLabs credits. The first narration ran at 180 words per minute, which is quick for a viewer who watches once.
  Owner 2026-12-31 (asked in session): read the trailer and episode 1, approve episodes 2 to 10 as written, then watch each finished episode once. The ElevenLabs credits for the shorter scripts (about 42,000 characters) are approved once episodes 0 and 1 are read.

## Graphics

- [x] Manim code lives in this repository, `production/` ^manim-in-repo done:2026-11-20
- [x] Recurring visuals built once in `production/common.py` ^recurring-visuals done:2026-11-20
  Cent grid, float line, ledger, receipt, penny, code and console panels (`motifs.py` is a contact sheet).
- [x] Each episode's scenes built from its **Visual.** notes, one Scene per segment ^episode-scenes done:2026-11-20
  With QR cards and closing walls; all render at 480p15. `check_qr.py` decodes all 51 cards.
- [ ] Director review of the 480p renders ^graphics-review needs:review who:curt after:scene-recut,renarrate,qr-stored
  `build/episodes/epNN-480p15.mp4`. Departures from the Visual notes are listed in production/README.md, "Episode notes".
  - [ ] Episode 0: Trailer ^graphics-review-ep0 needs:review who:curt
  - [ ] Episode 1: The dime that doesn't exist ^graphics-review-ep1 needs:review who:curt
  - [ ] Episode 2: Inside a double ^graphics-review-ep2 needs:review who:curt
  - [ ] Episode 3: Where it bites ^graphics-review-ep3 needs:review who:curt
  - [ ] Episode 4: What goes wrong ^graphics-review-ep4 needs:review who:curt
  - [ ] Episode 5: Every language, the same answer ^graphics-review-ep5 needs:review who:curt
  - [ ] Episode 6: Rounding is a policy ^graphics-review-ep6 needs:review who:curt
  - [ ] Episode 7: Fractions of a penny ^graphics-review-ep7 needs:review who:curt
  - [ ] Episode 8: Splitting the penny ^graphics-review-ep8 needs:review who:curt
  - [ ] Episode 9: Doing money right ^graphics-review-ep9 needs:review who:curt
  - [ ] Episode 10: When the fixes fail ^graphics-review-ep10 needs:review who:curt
  The 480p renders follow the longer scripts that ^script-simplify replaced; wait for ^scene-recut.
  Owner 2026-12-31 (asked in session): read the trailer and episode 1, approve episodes 2 to 10 as written, then watch each finished episode once. This is the one review of each finished episode: picture, sound and pronunciation.
  Scan one QR code per episode from the screen with a phone while watching (from ^qr-phone-scan).
- [ ] Render each episode at 1080p, watch it end to end and check it ^render-1080p after:graphics-review
  `render.py N` (hours per episode); check that beats land on their phrases, then run `check_holds.py N 1080p60` and `check_qr.py --wall N`.
  At 480p with narration, every card already holds 8 s.
  - [ ] Episode 0: Trailer ^render-1080p-ep0
  - [ ] Episode 1: The dime that doesn't exist ^render-1080p-ep1
  - [ ] Episode 2: Inside a double ^render-1080p-ep2
  - [ ] Episode 3: Where it bites ^render-1080p-ep3
  - [ ] Episode 4: What goes wrong ^render-1080p-ep4
  - [ ] Episode 5: Every language, the same answer ^render-1080p-ep5
  - [ ] Episode 6: Rounding is a policy ^render-1080p-ep6
  - [ ] Episode 7: Fractions of a penny ^render-1080p-ep7
  - [ ] Episode 8: Splitting the penny ^render-1080p-ep8
  - [ ] Episode 9: Doing money right ^render-1080p-ep9
  - [ ] Episode 10: When the fixes fail ^render-1080p-ep10
- [ ] Thumbnails ^thumbnails
  No film imagery, no 3Blue1Brown branding.
- [ ] Re-cut the scenes to the shorter scripts ^scene-recut who:claude after:script-review
  Until then render.py stops at the first cue phrase that's gone. production/README.md, "Re-cutting to the shorter scripts", maps each new segment to the scene to start from.

## Publishing

- [x] `tools/descriptions.py` writes each description to `build/youtube/` ^descriptions
  Summary, chapters, QR URLs, the disclosure block. When fallback links would pass YouTube's 5,000 characters they go to a pinned-comment file instead (episodes 3, 4, 6–10).
- [ ] Final edit and upload ^final-edit who:claude after:render-1080p,qr-stored
  - [ ] Episode 0: Trailer ^final-edit-ep0 who:claude
  - [ ] Episode 1: The dime that doesn't exist ^final-edit-ep1 who:claude
  - [ ] Episode 2: Inside a double ^final-edit-ep2 who:claude
  - [ ] Episode 3: Where it bites ^final-edit-ep3 who:claude
  - [ ] Episode 4: What goes wrong ^final-edit-ep4 who:claude
  - [ ] Episode 5: Every language, the same answer ^final-edit-ep5 who:claude
  - [ ] Episode 6: Rounding is a policy ^final-edit-ep6 who:claude
  - [ ] Episode 7: Fractions of a penny ^final-edit-ep7 who:claude
  - [ ] Episode 8: Splitting the penny ^final-edit-ep8 who:claude
  - [ ] Episode 9: Doing money right ^final-edit-ep9 who:claude
  - [ ] Episode 10: When the fixes fail ^final-edit-ep10 who:claude
  Owner 2026-12-31 (asked in session): agents render, make the final edit and upload each video to the owner's channel as private, in a session where the owner signs in; the owner watches each episode once and presses Publish. Nothing goes public without the owner.
- [ ] Add each published episode's video line under its title, as the house style describes ^published-line after:publish
  - [ ] Episode 0: Trailer ^published-line-ep0
  - [ ] Episode 1: The dime that doesn't exist ^published-line-ep1
  - [ ] Episode 2: Inside a double ^published-line-ep2
  - [ ] Episode 3: Where it bites ^published-line-ep3
  - [ ] Episode 4: What goes wrong ^published-line-ep4
  - [ ] Episode 5: Every language, the same answer ^published-line-ep5
  - [ ] Episode 6: Rounding is a policy ^published-line-ep6
  - [ ] Episode 7: Fractions of a penny ^published-line-ep7
  - [ ] Episode 8: Splitting the penny ^published-line-ep8
  - [ ] Episode 9: Doing money right ^published-line-ep9
  - [ ] Episode 10: When the fixes fail ^published-line-ep10
- [ ] Publish the uploaded episodes ^publish needs:release who:curt after:final-edit
  Owner 2026-12-31 (asked in session): agents upload each video to the owner's channel as private; the owner watches each episode once and presses Publish.

## Housekeeping

- [ ] Pick one snippet size limit ^snippet-limit needs:python
  The series bible says under about 1,500 bytes; `check_snippets.py` enforces 2,000 (`MAX_BYTES`).
  Owner 2026-12-16 (asked in session): 1,500 bytes. Trim snippets/ep09/03-tiny-money-type.py (1,517) and lower MAX_BYTES
