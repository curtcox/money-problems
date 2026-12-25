# Series bible

The plan for **Money Problems**: what each episode teaches, the visuals that recur, the
house style, and the facts the scripts rest on. Scripts follow the format in
[README.md](README.md), "Reading a script".

## The arc

Part 1, **The problem** (episodes 1–5): why a computer can't store ten cents, how a
double is built, where the error shows up, what it costs, and why every mainstream
language behaves the same way.

Part 2, **Living with it** (episodes 6–10): rounding as a deliberate policy, the
fractions-of-a-penny scheme from *Office Space*, splitting money so it always adds up,
how to do money right, and how the standard fixes still go wrong.

Each video makes two or three points and leaves the rest out. The viewer has no context, may
not have seen any other episode, and watches once, quickly, without pausing.

The one sentence the whole series earns: **floats are for measuring; money is counted.**
Episode 10 says it out loud; earlier episodes set it up without stating it.

## Recurring visuals

Build these once (as reusable Manim helpers) and reuse them across episodes, so the
viewer recognises them.

1. **The cent grid.** A 10 × 10 grid of the hundred cent values $0.00 to $0.99. Exact
   values glow `GREEN` (only 0.00, 0.25, 0.50 and 0.75). Every other cell carries a tiny
   arrow, up (`BLUE`) when the stored double is above the true value and down (`RED`)
   when it is below. Introduced in episode 1.
2. **The float line.** A horizontal number line whose tick marks are the representable
   doubles. The true value is a `YELLOW` diamond; an arrow snaps it to the nearest tick.
   Zooming in reveals ever-finer ticks; sliding right makes them spread apart. Introduced
   in episode 1 (segment 1.4), developed in episode 2.
3. **The ledger.** A two-column T-account (debits, credits) with a balance-scale icon above
   it. When the columns differ by a cent, the scale tips and the difference glows `RED`.
   Available for episodes 4, 7 and 10.
4. **The receipt.** A paper receipt strip with line items, subtotal, tax and total, in a
   monospaced font. Used wherever line items and totals disagree (6, 8).
5. **The penny.** A plain stylised coin marked "1¢" (no real coin design, no national
   symbols). A penny cut into slices stands for "fractions of a cent" (6, 7, 8).
6. **Code and console.** Code panel (monokai `Code` mobject, left) and console panel
   (right or below) showing the exact printed output. The console types out line by line.

Colour roles: `BLUE` stored values, `YELLOW` pointer and true values, `GREEN` exact or
correct, `RED` error or lost money, `GOLD` money itself, `GREY` scaffolding.

## House style for scripts

- **Two or three ideas per episode**, named in the metadata table's **Ideas** row. If a point
  isn't one of them, cut it, however interesting it is. Its snippet can stay on the QR wall.
- **No context assumed.** Every episode stands alone. Say what a float is in a sentence, in
  every episode, and explain any other term the moment it comes up, or do without it. Don't
  lean on "as we saw in episode three". Avoid jargon the point doesn't need (significand,
  exponent, ulp, reconciliation, invariant).
- **One watch, no pausing.** Say at the start what the video will cover. Use one example per
  idea and at most a few numbers per example. Put one thing on screen at a time.
- **Talk like a friend explaining it.** Contractions, ordinary words, sentences that follow on
  from each other. Read it aloud: if you wouldn't say it across a table, rewrite it.
- **Save the punchy lines.** One or two per episode, at the moments that matter (usually the
  ones with a pause before them). Don't end paragraphs on slogans.
- Follow episode 1 exactly for structure: title line, the published-video line left out
  until published, the metadata table, **Learning goals**, `## Script`, segments
  `### N.M Title · ≈ m:ss`, then `## Fact check before recording`.
- 5–6 segments; 650–850 narrated words (about 4–5 minutes; the voice reads about 180 words
  per minute). The last segment is always "Recap and challenge": two or three sentences of
  recap, one thing to try, the QR wall, and a one-line teaser for the next episode (episode
  10 ends with a farewell instead).
- Each episode has five QR codes. Those that belong to its ideas appear during the video; any
  others appear only on the QR wall, and the narration doesn't mention them.
- Every segment has a **Visual.** paragraph with shot ids `[Vn.ma]`, `[Vn.mb]` ….
  Visuals carry the explanation: describe exactly what moves, what is highlighted, and
  what the numbers on screen are.
- Narration: warm, curious, plain words, second person. Short sentences. No symbols:
  write "zero point one", "two to the fifty-third", "times", "equals equals" only when
  the code itself matters. Spell out ambiguous numbers. Describe long decimals instead of
  reading them. Read Python in words ("Decimal of the string zero point one").
- Every number the narration states either comes from a snippet's recorded output or is
  listed under **Fact check before recording**. Don't round a number the snippet prints
  unless you say "about".
- Never claim something is true of "all" languages, banks or regulations unless it is;
  prefer "most", "typically", "in Python". Real incidents, films, laws and prices are
  stated carefully and listed in the fact check.
- `**On screen**` blocks: ` ```python ` excerpts must be lines from one snippet of the same
  episode (the checker enforces this; drop comments or reorder only by cutting whole
  lines). ` ```output ` blocks must be lines the episode's snippets print. Other languages
  use their own fence (` ```javascript `, ` ```java `, ` ```c `, ` ```sql ` …) and aren't
  checked, so verify them by hand (episode 5).
- QR cue format: `**QR q03-02** appears at [V3.4b], 8 seconds. Caption: "q03-02 · Title".`
  The caption title must equal the snippet's header title. For a code that is only on the
  wall: `**QR q03-04** is on the wall only. Caption: "q03-04 · Title".`

## Snippet rules

- One file per QR code: `snippets/epNN/MM-slug.py`, first line
  `# Money Problems · qNN-MM · Title`. The second and third lines may be comments that tell
  the viewer what to try. Keep the title short (it is also the on-screen caption).
- Python standard library only (`decimal`, `fractions`, `math`, `struct`, `json`, `random`
  with a fixed seed …). No `numpy`, no network, no `input()`, no files, no `sqlite3`.
- Deterministic output: seed any randomness, never print sets of strings, ids, times or
  platform details.
- Short: under about 25 lines of code and 1,500 bytes, under 1 second natively, at most
  about 25 lines of output. Python Online stops an Auto-run after 5 seconds and Pyodide
  is slower than native Python.
- Print labelled results (`print("0.1 + 0.2 =", 0.1 + 0.2)`) so the console reads well on
  screen. Align columns with format specs where a table helps.
- Each episode's last snippet is a challenge: it runs as written and prints something,
  and comments say what to change.
- Since Python 3.12, built-in `sum()` of floats uses compensated summation, so it hides
  order-of-addition effects. Use an explicit `total += x` loop to show them.
- Decimal arithmetic still rounds to the context's 28 significant digits; quantize
  intermediate amounts before summing many of them.
- After writing or changing a snippet: `python3 tools/check_snippets.py --record epNN`,
  read the `.out` file, then use only those numbers in the script.

## Office Space

Episode 7 discusses the 1999 film *Office Space* (written and directed by Mike Judge) and
its explicit nod to *Superman III* (1983). Commentary and criticism only:

- No film clips, stills, posters, logos, character likenesses or soundtrack. Visuals are
  our own diagrams (pennies, ledgers, code).
- Name the film and characters factually. Paraphrase the plot; quote at most a few words.
- Thumbnail and title may name the film in text; no film imagery.

## Episode briefs

The briefs below are the plan each script follows. Numbers marked ✓ were verified by
running Python 3; others go in that episode's fact check. "Wall only" lists snippets that keep
their QR code but aren't part of the video. The longer first drafts (8–11 segments each, with
the topics listed as "left out") are in git history before December 2026.

### 0 · Trailer: Ten cents that don't exist (≈ 1.5 min, 1 QR)

Two surprises from q00-01: `0.1 + 0.2` (0.30000000000000004 ✓) and `int(1.15 * 100)`
(114 ✓). Then what the series covers, in a few sentences, and that the videos are short and
assume nothing.

### 1 · The dime that doesn't exist

1. Some numbers never end when you write them down: one third in decimal.
2. Computers count in halves, quarters and eighths, so ten cents never ends either. The
   computer stores the closest number it can (0.1 is 5.55 × 10⁻¹⁸ too high ✓), and that's why
   0.1 + 0.2 misses 0.3.
3. Only 4 of the 100 cent amounts are exact: 0, 25, 50, 75 ✓.

The last segment carries the synthetic-voice disclosure. Left out: which decimals terminate,
long division in binary, 53 bits, ties to even.
Snippets: q01-01, q01-03, q01-04, q01-05. Wall only: q01-02.

### 2 · Inside a double

1. A float has a fixed number of digits, shared between dollars and cents, like a calculator
   display.
2. So the gaps grow with the amount: a hundredth of a cent at a trillion dollars, three cents
   at $140 trillion (2⁴⁷), where adding a cent does nothing ✓.
3. The small, 32-bit kind runs out at about $131,000 (2¹⁷) ✓.

Left out: sign, exponent and fraction bits; ties to even; what print hides; negative zero.
Snippets: q02-02, q02-03, q02-05. Wall only: q02-01, q02-04.

### 3 · Where it bites

1. The error is tiny and usually stays tiny: a cent added a million times gives
   10000.000000171856 ✓.
2. A yes-or-no question at the limit turns it into a wrong answer: a $50.00 cart that misses
   free shipping ✓.
3. Chopping instead of rounding turns it into a whole cent: 573 of 10,000 amounts ✓.

Left out: rates, order of addition, system boundaries, very large and very small amounts.
Snippets: q03-01, q03-02, q03-03, q03-05. Wall only: q03-04.

### 4 · What goes wrong

1. A leftover sliver keeps a paid-off loan open ✓.
2. Two systems disagree by a cent, and a person has to find out why.
3. Errors that all go one way add up: chopping loses $500.48 in a day ✓. The Vancouver Stock
   Exchange index (1982–83; 1000 to about 524.811, recalculated to about 1098.892) is the
   real example, and the script says that it's chopping, not floating point.

Left out: loops that skip zero, totals that don't foot, irreproducible reports, the Patriot
missile.
Snippets: q04-01, q04-03, q04-04, q04-05. Wall only: q04-02.

### 5 · Every language, the same answer

1. Languages agree because the chip does the adding, and chips follow one standard (IEEE 754,
   1985).
2. What's on the screen can hide the error: C shows 0.300000, spreadsheets show 15 digits.
3. There's a decimal kind of number for money, but you have to ask for it, because floats were
   built for science.

Left out: the history before 1985, `sys.float_info`, JavaScript's integer limit, SQLite's
`DECIMAL`, the Excel 2007 bug, COBOL.
Snippets: q05-01, q05-02, q05-05. Wall only: q05-03, q05-04.

### 6 · Rounding is a policy

1. The number being rounded may not be the one you typed: 2.675 is stored as 2.67499… ✓, so it
   rounds to 2.67.
2. A tie can go either way, and that's a rule somebody picks: always up adds $5.00 over 10,000
   amounts, half to even adds nothing ✓.
3. Each line or the total: tax of $0.24 or $0.25 on the same receipt ✓.

The challenge uses the euro conversion rules (Council Regulation (EC) No 1103/97) as a rule set
by law: 335.38 or 335.39 francs for 100 marks ✓. Left out: all eight modes, cash rounding.
Snippets: q06-01, q06-03, q06-04, q06-05. Wall only: q06-02.

### 7 · Fractions of a penny: what Office Space got right and wrong

1. Right: fractions of a cent are real and add up. Half a cent from 100,000 accounts is $500.88
   in a day ✓.
2. Wrong: that needs a bank that always rounds down. Round to the nearest cent and $0.59 is left
   ✓; and proper bookkeeping makes the money show up somewhere.
3. Right: the misplaced decimal point, 96 times too much ✓.

Left out: a float version of the virus, salami slicing, the *Superman III* reference.
Snippets: all five.

Fact check: the film's year, the amount in the account (commonly quoted as $305,326.13) and
how long it took. Watch the film before recording.

### 8 · Splitting the penny

1. The parts have to add up to the whole: $100 three ways leaves a cent over ✓.
2. Round everyone down, then hand out the leftover cents, starting with whoever lost the most
   (largest remainder). The same method on a $5.00 coupon: $5.01 becomes $5.00 ✓.
3. Who gets the extra cent is a choice, and it can have odd results: with shares 1 : 3 : 3, a
   bigger pot gives the first person less ✓ (the Alabama paradox, after the 1880 census).

Left out: percentages, twelve payments, rotating the extra cent.
Snippets: q08-01, q08-02, q08-03, q08-05. Wall only: q08-04.

### 9 · Doing money right

1. Count whole cents.
2. Use decimals for percentages, made from text, and round once.
3. Check what comes in from outside (JSON, files, databases).

The payoff is q09-05's test: dividing and rounding fails 7,431 of 10,000 splits, whole cents
fail none ✓. Left out: the seven-rule checklist, currencies (now in episode 10), the Money
type.
Snippets: q09-01, q09-02, q09-04, q09-05. Wall only: q09-03.

### 10 · When the fixes fail

1. A decimal made from a float copies the float's error: `Decimal(0.1)` ✓.
2. Whole cents can run out of room (32 bits stop at $21,474,836.47 ✓) or lose track of what
   they're counting (cents or dollars; yen has no cents).
3. Floats are fine for estimates and wrong for records. The series' one sentence goes here:
   "floats are for measuring; money is counted".

Then a short farewell. Left out: precision contexts, mixing types, cryptocurrencies, floats
sneaking back in (now in episode 9), the episode-by-episode recap.
Snippets: q10-01, q10-03, q10-04, q10-05. Wall only: q10-02.
