# Episode 6 · Rounding is a policy

| | |
|---|---|
| Part | Living with it |
| Target length | about 4 min (estimate; set final timing from the narration audio) |
| Builds on | Stands alone; episode 1 says why most prices are stored inexactly |
| Ideas | 1. The number being rounded may not be the one you typed. 2. A tie can go either way, and that's a rule somebody picks. 3. Rounding each line and rounding the total give different answers. |
| QR codes | q06-01, q06-03 … q06-05 in the video; q06-02 on the QR wall |

## Learning goals

By the end, the viewer can:

- explain why Python rounds 2.675 down to 2.67;
- explain why some rules send a tie to the even number instead of always up;
- explain how two correct receipts can differ by a cent, and what to do about it.

## Script

### 6.1 The five that rounds down · ≈ 0:29

**Visual.** [V6.1a] A price tag reading "$2.675" swings in. A `YELLOW` arrow points at the final
5. [V6.1b] A pencil-and-paper version rounds it up to "$2.68". [V6.1c] The console prints
`round(2.675, 2) = 2.67`. The 7 pulses `RED`.

**On screen**

```output
round(2.675, 2) = 2.67
```

> Let's say something costs two dollars, sixty-seven and a half cents. You can't charge half a cent, so you have to round it. In school, most of us learned that a five rounds up. So that's two sixty-eight.
>
> Python says it's two sixty-seven.
>
> To see why, we'll look at what number is really being rounded, and then at what to do when a number is exactly halfway. After that there's one more choice, and it's the one that causes the most arguments: when to round.

### 6.2 It isn't the number you typed · ≈ 0:47

**Visual.** [V6.2a] A number line with "2.67" on the left, "2.68" on the right and a bold line
marked "halfway" in the middle. A `YELLOW` diamond for 2.675 sits on the line. [V6.2b] The
diamond is swapped for a `BLUE` dot, "what's stored", a hair to the left. A magnifier shows the
gap. [V6.2c] The q06-01 line for the stored value prints, with `2.67499` in `RED`. The dot
slides to 2.67. [V6.2d] The decimal version: the diamond stays exactly on the halfway line and
moves up to 2.68, in `GREEN`.

**On screen**

```output
stored 2.675 = 2.67499999999999982236431605997495353221893310546875
Decimal('2.675') half-up = 2.68
```

**QR q06-01** appears at [V6.2c], 8 seconds. Caption: "q06-01 · Why 2.675 rounds down".

> When you type two point six seven five, Python stores it as a floating-point number, or a float. That's what you get whenever you type a decimal point. But a float only has room for certain numbers, and most prices aren't among them, so you get the closest one that does.
>
> Here, the closest one is two point six seven four nine nine nine, and so on. It's just under halfway. So when Python rounds it, it isn't looking at a five at all. It's looking at a number that really is closer to two sixty-seven.
>
> Python rounded that correctly. It just wasn't given the number you typed.
>
> To get around that, use a decimal type, which stores the digits exactly as you wrote them. Now round it the way you learned in school, and you get two sixty-eight.

### 6.3 What to do with a tie · ≈ 1:00

**Visual.** [V6.3a] The number line from 12¢ to 13¢, with a dot exactly halfway: "stored
exactly". It moves left to 12, which is labelled "even". [V6.3b] The line from 37¢ to 38¢; the
dot moves right to 38, "even". [V6.3c] Two meters, "always up" and "to the even one". A
thousand ties stream past. "Always up" climbs to "+$5.00" in `RED`; "to the even one" wobbles
and ends at "0" in `GREEN`.

**On screen**

```output
round(0.125, 2) = 0.12
round(0.375, 2) = 0.38
half-up   total error +5.000 (all from ties: +5.000)
half-even total error +0.000 (all from ties: +0.000)
```

**QR q06-03** appears at [V6.3c], 8 seconds. Caption: "q06-03 · The bias of half-up".

> But what if a number really is halfway? Twelve and a half cents is one eighth of a dollar, and a float can store that exactly. Python rounds it down, to twelve. Then take thirty-seven and a half cents. Python rounds that one up, to thirty-eight.
>
> The rule is that a tie goes to the even number. Twelve is even, so you go down to twelve. Thirty-eight is even, so you go up to thirty-eight. It's called rounding half to even.
>
> It sounds odd, but there's a good reason for it. If you round every tie up, you're always adding a little bit. We tried it on ten thousand amounts. A thousand of them were ties, and rounding those up added five dollars that shouldn't have been there. When the ties went to the even number, half of them went up, half went down, and it all evened out.
>
> That doesn't mean the school rule is wrong. Plenty of financial rules tell you to round ties up. What matters is knowing which rule you're supposed to be using.

### 6.4 Round each line, or the total? · ≈ 0:56

**Visual.** [V6.4a] A receipt with three lines at $0.99. Each line gets a tax tag, "8.17¢ → 8¢".
The tags add up to "24¢" in `BLUE`. [V6.4b] A second copy of the receipt. The three prices add
up first, to $2.97, and get one tax tag: "24.5¢ → 25¢". [V6.4c] The receipts sit side by side,
"24¢" and "25¢", and a single penny hovers between them. Both get a `GREEN` tick. [V6.4d]
Labels appear over them: "your website", "your accounting software".

**On screen**

```output
rounded per line:   0.08 + 0.08 + 0.08 = 0.24
exact tax on total: 0.245025
rounded on total:   0.25
```

**QR q06-04** appears at [V6.4c], 8 seconds. Caption: "q06-04 · Per line or per invoice".

> Now for that last choice: when do you round?
>
> Here's a receipt with three things on it. They're ninety-nine cents each, and the sales tax is eight and a quarter percent. The tax on one of them is a little over eight cents, so it rounds to eight. Three of those makes twenty-four cents.
>
> Or you can add up the prices first, and work out the tax once, on the total. That's just over twenty-four and a half cents, so it rounds to twenty-five.
>
> It's the same three things, the same tax, and the same way of rounding. We get two different answers, <break time="0.4s" /> and neither one is a mistake.
>
> The trouble starts when your website does it one way and your accounting software does it the other. Some orders will be off by a cent, and you can't fix it by finding the bug, because there isn't one. Somebody has to pick a rule, write it down, and make sure everything uses it.

### 6.5 Recap and challenge · ≈ 0:45

**Visual.** [V6.5a] Three questions appear, one at a time: "Is it really the number I typed?",
"Where do ties go?", "Each line, or the total?" [V6.5b] A triangle of labels: "German marks",
"euros", "French francs". A gold "100 marks" token goes up through euros and down to "335.38
francs" in `GREEN`; a second token takes the direct edge and arrives as "335.39" in `RED`.
[V6.5c] QR wall: q06-01 to q06-05 for 10 seconds. **QR q06-02** is on the wall only. Caption:
"q06-02 · Eight ways to round". [V6.5d] Teaser: a gold penny is cut into thin slivers, and one
sliver slides off into a jar labelled "?".

**On screen**

```output
100 DEM via the euro:   335.38 FRF
100 DEM by cross rate:  335.39 FRF
```

**QR q06-05** appears at [V6.5b], 10 seconds. Caption: "q06-05 · Challenge: the euro triangle".

> When you round money, check that you've got the number you think you've got. Know where your ties go. And decide whether you're rounding each line or just the total. Math won't answer those last two for you. Somebody has to choose.
>
> Sometimes the law chooses. When Europe switched to the euro, there were rules for exactly how to turn one country's old money into another's. If you scan the code in the corner, you can follow those rules for a hundred German marks, and then try a shortcut. The answers come out slightly different. Try every amount from one to a thousand marks, and see how often they disagree.
>
> Next time: the movie Office Space, where three programmers try to get rich on the fractions of a cent that rounding leaves behind.

## Fact check before recording

- 6.2: 2.675 is stored as 2.67499999999999982… (q06-01's output).
- 6.3: Python's built-in `round()` uses round-half-to-even (Python 3). The ten thousand amounts
  are $0.000 to $9.999 in steps of a tenth of a cent; q06-03 rounds them as exact decimals.
- 6.3: "plenty of financial rules tell you to round ties up": e.g. the euro conversion rules
  in 6.5 (halves rounded up); keep it general unless a further source is named.
- 6.4: 0.081675 dollars is "a little over eight cents"; 0.245025 is "just over twenty-four and
  a half cents".
- 6.5: Council Regulation (EC) No 1103/97, Articles 4 and 5: conversion between national
  currencies goes through the euro amount, rounded to not less than three decimals; results
  rounded to the nearest cent, halves up. Check the text on EUR-Lex. The rates (DEM 1.95583,
  FRF 6.55957) were fixed by Council Regulation (EC) No 2866/98.
- 6.5: challenge answer (don't say it): 162 of the amounts 1 to 1000 DEM differ.
- 6.5: the teaser's "three programmers": confirm against the film (episode 7's fact check).
