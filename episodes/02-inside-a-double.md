# Episode 2 · Inside a double

| | |
|---|---|
| Part | The problem |
| Target length | about 4 min (estimate; set final timing from the narration audio) |
| Builds on | Stands alone; episode 1 says why small amounts are inexact |
| Ideas | 1. A float has a fixed number of digits, and dollars and cents share them. 2. So the bigger the amount, the coarser it gets. 3. The small kind of float runs out at the price of a house. |
| QR codes | q02-02, q02-03, q02-05 in the video; q02-01, q02-04 on the QR wall |

## Learning goals

By the end, the viewer can:

- explain why a big amount can lose its cents while a small one keeps them;
- say roughly where that happens: far beyond a trillion dollars for the usual kind of float, but around $131,000 for the small kind.

## Script

### 2.1 The house that lost a cent · ≈ 0:43

**Visual.** [V2.1a] A simple house outline with a price tag: "$1,000,000.01". [V2.1b] The tag
goes into a narrow box labelled "small float" and comes out the other side as
"$1,000,000.00". The cent tumbles off the bottom of the screen as a gold coin. [V2.1c] The
house fades, leaving the two prices, one above the other, with the lost cent in `RED`.

> Here's a house for sale, for one million dollars and one cent. It's an odd price, but go with it. We store the price in one of the smaller kinds of number that computers use, and then we read it back. <break time="0.5s" /> One million dollars. The cent is gone.
>
> There was no error message. The computer just didn't have room for it.
>
> Numbers with a decimal point are usually stored as something called floating point, and programmers call one of those numbers a float. Most amounts don't fit in a float exactly, so you get something very close instead. How close depends on how big the amount is. That's what this video is about: why big amounts lose their cents, and whether you should worry about yours.

### 2.2 A fixed number of digits · ≈ 0:45

**Visual.** [V2.2a] A plain pocket calculator with an eight-digit display. It shows "12.34",
with the dollars in `GOLD` and the cents in `YELLOW`. [V2.2b] The dollars grow: "100000.34"
fills all eight places. [V2.2c] "1000000.3": the last digit is pushed off the right edge.
[V2.2d] "10000000": no room left after the point. [V2.2e] The display becomes a strip of
binary boxes with the same two colours, and the same thing happens.

> Think of a pocket calculator with room for eight digits. It can show twelve dollars and thirty-four cents, no problem. It can show a hundred thousand dollars and thirty-four cents, and now all eight digits are in use. But at a million dollars, there's only room for one digit after the point. At ten million, there's no room for cents at all.
>
> The calculator still has its eight digits. The dollars have just used them all up.
>
> A float works the same way. It has a fixed number of digits, and the dollars and the cents have to share them. Inside the computer they're ones and zeros instead of ordinary digits, but the idea is the same. The bigger the dollar part gets, the less room there is for the cents.

### 2.3 The gaps get wider · ≈ 0:56

**Visual.** [V2.3a] The float line, drawn as a ruler. A `YELLOW` diamond for the true amount
falls between two marks and slides to the nearest one. [V2.3b] The ruler slides right. Each
time the amount doubles, the marks spread to twice as far apart. [V2.3c] The ruler stops at
"$1 trillion": the marks are still far closer together than a `GOLD` one-cent bar. [V2.3d]
It slides on and stops at "$140 trillion". The gap is now wider than the one-cent bar. A cent
is added; the diamond moves a third of the way to the next mark, and snaps back. The console
line prints, with `True` in `RED`.

**On screen**

```output
$     1,000,000,000,000   gap 0.000122
2**47 = $140,737,488,355,328  gap 0.03125  x + 0.01 == x: True
```

**QR q02-02** appears at [V2.3d], 8 seconds. Caption: "q02-02 · The gaps between doubles".

> Here's another way to picture it. Imagine a ruler, where the marks are all the amounts the computer can store. If your amount falls between two marks, it gets moved to the nearest one.
>
> On a normal ruler, the marks are evenly spaced. On this one, they spread out. Near one dollar they're packed so closely that moving to the nearest one hardly matters. But every time the amount doubles, the marks get twice as far apart.
>
> The usual kind of float is called a double, and it has about sixteen digits. That's a lot. Even at a trillion dollars, the marks are only about a hundredth of a cent apart.
>
> But go up to a hundred and forty trillion, and they're three cents apart. So if you add one cent, it isn't enough to reach the next mark, and you get moved back to where you were. You can add a cent to that balance all day long, and it will never change.

### 2.4 The small kind of float · ≈ 0:55

**Visual.** [V2.4a] Two strips of boxes, one labelled "double: about 16 digits", and one half
as long labelled "small float: about 7 digits". [V2.4b] The q02-03 rows for $131,072.01 and
$1,000,000.01 print; the changed digits glow `RED`. [V2.4c] A pipeline of three boxes, "your
program", "somebody else's database", "your program". A price goes through the middle box and
comes out without its cent.

**On screen**

```output
$   131,072.01  stored as   131,072.015625
$ 1,000,000.01  stored as      1,000,000.0
```

**QR q02-03** appears at [V2.4b], 8 seconds. Caption: "q02-03 · A house price in 32 bits".

> Now, you probably don't have a hundred and forty trillion dollars. So with a double, your cents aren't going to vanish like that.
>
> But there's a smaller kind of float that takes up half the space, and it only has about seven digits. That's the one we used for the house.
>
> Seven digits isn't much for money. By about a hundred and thirty-one thousand dollars, the marks are already a cent and a half apart. So a price with one cent on the end comes back with a cent and a half. By a million dollars, the marks are six cents apart, and a single cent doesn't register at all.
>
> Hardly anyone would choose that kind of number for money. But it's popular for graphics and machine learning, because it's small and fast, and some databases have it too. So a price can pass through one without you knowing. And once the cents are gone, nothing further along can bring them back.

### 2.5 Recap and challenge · ≈ 0:40

**Visual.** [V2.5a] The calculator returns with "dollars" filling its display from the left and
"cents" being pushed off the right. One line of text: "Fixed digits. Bigger amount, fewer
cents." [V2.5b] The q02-05 code and its output, with `0.01` outlined in `YELLOW`. [V2.5c] QR
wall: q02-01 to q02-05 for 10 seconds. **QR q02-01** and **QR q02-04** are on the wall only.
Captions: "q02-01 · The bits of a double", "q02-04 · What print hides". [V2.5d] Teaser: a
shopping cart that says "$50.00", and under it "Add $0.00 more for free shipping".

**On screen**

```python
AMOUNT = 0.01

power = 0
while 2.0 ** power + AMOUNT != 2.0 ** power:
    power += 1
```

```output
2**47 = $140,737,488,355,328: adding 0.01 does nothing
```

**QR q02-05** appears at [V2.5b], 10 seconds. Caption: "q02-05 · Challenge: when a cent disappears".

> A float has a fixed number of digits, and the more of them you spend on dollars, the fewer you have left for cents. The usual kind has about sixteen, and that's plenty for nearly everyone. The small kind has about seven, and it starts losing cents at the price of a house.
>
> If you want to try it, scan the code in the corner. That program keeps doubling an amount until adding one cent makes no difference. Change the one cent to a whole dollar, and guess how much further it gets.
>
> Next time, we'll go back to everyday prices, and see how an error that's far too small to see can cost someone their free shipping.

## Fact check before recording

- 2.2: the calculator is an illustration; "100000.34" is eight digits.
- 2.3: 2⁴⁷ is about 140.7 trillion; the gap 0.03125 is "three cents" and 0.000122 dollars is
  "about a hundredth of a cent" (q02-02's output). A double carries 15–17 significant decimal
  digits.
- 2.4: single precision has 24 bits, about 7 decimal digits. The gap is 0.015625 at $131,072
  (q02-03's output) and 2⁻⁴ = $0.0625, "six cents", at $1,000,000 (not printed by a snippet).
- 2.4: "some databases have it too": e.g. PostgreSQL's `real` is a 4-byte float; confirm for
  any database named on screen.
- 2.5: challenge answer (don't say it): 2⁵³, sixty-four times further.
