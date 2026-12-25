# Episode 7 · Fractions of a penny: what Office Space got right and wrong

| | |
|---|---|
| Part | Living with it |
| Target length | about 4 min (estimate; set final timing from the narration audio) |
| Builds on | Stands alone; episode 6 covers rounding |
| Ideas | 1. Right: fractions of a cent are real, and they add up. 2. Wrong: round to the nearest cent and there's almost nothing to take. 3. Right: the misplaced decimal point. |
| QR codes | q07-01 … q07-05 |

Commentary and criticism only: no film clips, stills, posters, logos, character
likenesses or music. Every visual below is our own diagram. See series-bible.md,
"Office Space".

## Learning goals

By the end, the viewer can:

- explain where fractions of a cent come from, and how they could add up to real money;
- explain why the scheme only works if the bank always rounds down;
- recognise a misplaced decimal point as the most realistic part of the plot.

## Script

### 7.1 The plan · ≈ 0:44

**Visual.** [V7.1a] Title card in plain type: "Office Space (1999)". No imagery from the film.
[V7.1b] Three plain grey desks with monitors. A thin stream of tiny penny slivers flows from a
box labelled "transactions" into a small jar labelled "our account". [V7.1c] The stream turns
into a flood; the jar overflows. A `RED` decimal point bounces across the screen and lands in
the wrong place on a price tag.

> In the movie Office Space, from 1999, three programmers who hate their jobs come up with a plan to get even. Their company's software deals with amounts that include fractions of a cent. So they write a program that takes every one of those little fractions, and puts it in their own bank account. It's always less than a penny, so they figure nobody will notice.
>
> Then it goes wrong. One of them puts a decimal point in the wrong place, and within a few days, there's more than three hundred thousand dollars in the account.
>
> It's a comedy, so it doesn't have to make sense. But a surprising amount of it does. Let's check the math, and see if you really could get rich on fractions of a penny.

### 7.2 Right: the fractions are real · ≈ 0:56

**Visual.** [V7.2a] A savings passbook: "$1,234.56 at 3.5% a year". One day's interest appears
as a bar on a cent ruler, reaching to 11.8¢. [V7.2b] The bar is cut at 11. The whole cents go to
"customer"; the sliver, "0.8¢", is lifted up in `GOLD`. The first q07-01 line prints. [V7.2c]
The same cut on a conveyor belt of accounts, faster and faster. A counter reaches 100,000. Each
sliver drops into the jar. [V7.2d] The jar's label reads "$500.88 in one day".

**On screen**

```output
$ 1234.56: interest 0.11838247  pay 0.11  left 0.8382¢
accounts:        100000
hidden account:  500.88
average slice:   0.501 cents
```

**QR q07-01** appears at [V7.2b], 8 seconds. Caption: "q07-01 · Where fractions of a penny come from".

**QR q07-02** appears at [V7.2d], 8 seconds. Caption: "q07-02 · The virus, in a few lines".

> First of all, are there really fractions of a cent lying around? Yes, there are. Say you've got about twelve hundred dollars in a savings account that pays three and a half percent a year. If you work out the interest for one day, it comes to about eleven point eight cents.
>
> The bank can't pay you point eight of a cent. So let's say it pays you eleven cents. The rest is the leftover that those programmers are after.
>
> The movie never shows their code, so we wrote our own version. We gave it a hundred thousand made-up bank accounts, and ran it for one day. It took about half a cent from each of them, and you'd never spot that on your statement. <break time="0.4s" /> But all together, it collected five hundred dollars.
>
> That's one day, so it's over a hundred and eighty thousand dollars a year. The movie gets that part right. Tiny amounts really can add up to a lot of money.

### 7.3 Wrong: there's almost nothing to take · ≈ 0:54

**Visual.** [V7.3a] The cent ruler again. 11.8¢ now moves up to 12¢, and a sliver flows out of
the jar to fill the gap. [V7.3b] Two streams of slivers, one into the jar and one out, about the
same size. [V7.3c] The q07-03 rows print. The first jar is full: "$500.88". The second is
nearly empty: "$0.59", rattling at the bottom. [V7.3d] A company's accounts drawn as labelled
boxes with money moving between them. Every arrow ends in a box. One box, "???", keeps growing,
and a magnifier stops on it.

**On screen**

```output
truncate  bank keeps  500.88  bank gives    0.00  net  500.88
half-up   bank keeps  125.18  bank gives  124.59  net    0.59
```

**QR q07-03** appears at [V7.3c], 8 seconds. Caption: "q07-03 · Round, don't truncate".

> But there's a catch. Our version only works because the bank always rounds down. Eleven point eight becomes eleven, so there's always something left over.
>
> A lot of systems don't do that. They round to the nearest cent, so eleven point eight becomes twelve. You get a tiny bit extra, and there's no leftover to take. If anything, the bank has to chip in.
>
> So we ran the same hundred thousand accounts again, rounding to the nearest cent. Some of the customers lost a little, some gained a little, and it nearly all cancelled out. Instead of five hundred dollars, there was fifty-nine cents.
>
> There's another problem. When a company keeps its books properly, money that leaves one account has to show up in another. So the stolen fractions would be sitting in an account with somebody's name on it, and it would grow every day for no good reason. That's exactly the kind of thing accountants look for.

### 7.4 Right: the decimal point · ≈ 0:47

**Visual.** [V7.4a] The line of q07-04 that sets the unit, `0.01`, enlarged. [V7.4b] On the cent
ruler, the cut sits just below one cent. The `0.01` changes to `1`; the ruler zooms out to
dollars and the cut jumps to the dollar mark. The piece being cut off grows from a hair to
almost the whole bar. [V7.4c] The console prints. "50.01" and "4823.71" appear as two jars, one
tiny and one enormous. [V7.4d] A price tag, "1999", read two ways: "$19.99" in `GREEN`,
"$1,999.00" in `RED`.

**On screen**

```python
meant = skim(Decimal("0.01"))      # keep fractions of a cent
oops = skim(Decimal("1"))          # keep fractions of a dollar
```

```output
meant: 50.01  oops: 4823.71  (96 times as much)
```

**QR q07-04** appears at [V7.4c], 8 seconds. Caption: "q07-04 · The decimal point mistake".

> And then there's the decimal point in the wrong place. It sounds like something a writer made up to keep the story moving. But it's probably the most realistic thing in the movie.
>
> In our program, there's one number that says what counts as a leftover. It's zero point zero one, so it takes anything below one cent. We changed that to a one. Now it takes anything below one dollar.
>
> We ran that on ten thousand accounts. It was supposed to collect fifty dollars. <break time="0.4s" /> It collected four thousand eight hundred.
>
> Mistakes like that do happen in real software. One program stores a price in cents, another one thinks it's dollars, and now everything costs a hundred times too much. So if you work with money, this is the part of the movie to take seriously.

### 7.5 Recap and challenge · ≈ 0:42

**Visual.** [V7.5a] Two columns build. "Right": "fractions of a cent add up", "one misplaced
decimal point". "Wrong": "there's always a leftover to take". [V7.5b] The q07-05 output, with
the comment `# Your check goes here.` outlined in `YELLOW`. [V7.5c] QR wall: q07-01 to q07-05
for 10 seconds. [V7.5d] Teaser: a hundred-dollar bill splits into three stacks, and one penny is
left over, spinning on the table.

**On screen**

```python
print("books balance:", sum(ledger.values()) == 0)
# Your check goes here.
```

**QR q07-05** appears at [V7.5b], 10 seconds. Caption: "q07-05 · Challenge: catch the virus".

> So how did Office Space do? The fractions of a penny are real, and with enough accounts, they add up. But that only works if the bank always rounds down, and nobody looks too closely at the books. And the misplaced decimal point, sadly, is completely believable.
>
> If you'd like to catch the thieves yourself, scan the code in the corner. It runs the scheme on a thousand accounts. Your job is to write the check that gives them away. Work out what each customer should have been paid, rounded to the nearest cent, compare it with what they got, and count how many came up short.
>
> Next time, three friends split a hundred dollars, and there's a cent left over. Who gets it?

## Fact check before recording

- Film details (watch the film before recording): *Office Space* (1999), written and
  directed by Mike Judge; the program diverts fractions of a cent per transaction into an
  account the characters control; one of the programmers blames a misplaced decimal point; the
  amount found in the account is commonly quoted as $305,326.13, after a few days. The script
  says "more than three hundred thousand dollars", "within a few days", "three programmers" and
  "their company's software"; confirm each, including whose accounting system it is.
- Narration must stay a paraphrase; no line of dialogue is quoted.
- 7.2: "about twelve hundred dollars" is $1,234.56; "about eleven point eight cents" is
  0.11838247 dollars (q07-01). "Over a hundred and eighty thousand dollars a year" is
  500.88 × 365 = $182,821.
- 7.3: "a lot of systems round to the nearest cent" is general on purpose; don't name one
  without a source.
- 7.5: challenge answer (don't say it): 508 of the 1,000 customers are short by one cent each.
