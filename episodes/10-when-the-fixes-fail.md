# Episode 10 · When the fixes fail

| | |
|---|---|
| Part | Living with it |
| Target length | about 4 min (estimate; set final timing from the narration audio) |
| Builds on | Stands alone; episode 9 introduces decimals and whole cents |
| Ideas | 1. A decimal made from a float copies the float's error. 2. Whole cents can run out of room, or lose track of what they're counting. 3. Floats are fine for estimates, and wrong for records. |
| QR codes | q10-01, q10-03 … q10-05 in the video; q10-02 on the QR wall |

## Learning goals

By the end, the viewer can:

- explain why `Decimal(0.1)` isn't one tenth, and how to fix it;
- name two ways that storing whole cents can go wrong: running out of room, and mixing up units;
- say when floating point is the right choice.

## Script

### 10.1 The fix that brought the bug back · ≈ 1:07

**Visual.** [V10.1a] A card with two ticked boxes, "decimals" and "whole cents". The first tick
flickers. [V10.1b] The line `from_float = Decimal(0.1)`. The console prints the long value, with
the tail after `0.10000000000000000` in `RED`. [V10.1c] The path the number took: "0.1" → "float"
→ "Decimal", with a small `RED` smudge picked up at "float" and carried along. [V10.1d] Quotation
marks appear around the number. The path skips the float box, and the console prints a clean
`0.1` in `GREEN`.

**On screen**

```python
from_float = Decimal(0.1)        # the float's error comes along
from_text = Decimal("0.1")       # exactly one tenth
```

```output
Decimal(0.1)   = 0.1000000000000000055511151231257827021181583404541015625
Decimal("0.1") = 0.1
```

**QR q10-01** appears at [V10.1b], 8 seconds. Caption: "q10-01 · The Decimal(0.1) trap".

> If you've ever read that you shouldn't use floating-point numbers for money, you've probably also read what to use instead: decimals, or whole cents. That's good advice. But both of those can go wrong, so in this last video we'll look at how. And then we'll look at when you can ignore the advice altogether.
>
> Let's start with decimals. A decimal is a kind of number that stores exactly the digits you give it. So we ask Python for a decimal of zero point one. And we get zero point one, then sixteen zeros, and then a lot of junk.
>
> What happened is that Python saw zero point one, and stored it the usual way, before the decimal ever got hold of it. The usual way is a floating-point number, or a float for short, and a float can't store one tenth exactly. So the decimal was handed a number that was already slightly off, and it made a perfect copy.
>
> The fix is to put the number in quotation marks, so that it's text. Then there's no float involved, and you get exactly one tenth. If you use Java, it has the same problem, and the same fix.

### 10.2 Running out of room · ≈ 0:41

**Visual.** [V10.2a] The second tick flickers. An odometer labelled "cents", with a limit mark:
"2,147,483,647". The q10-03 line prints the same number as `$21,474,836.47`. [V10.2b] A balance of
"$20,000,000.00" fills most of a bar. A deposit of "$2,000,000.00" slides in, reaches the end of
the bar and wraps around to the other side. [V10.2c] The balance reads `-20,949,672.96` in `RED`.
Hold in silence for a second. [V10.2d] The bar is replaced by a far longer one that runs off the
screen: "64 bits".

**On screen**

```output
largest 32-bit amount: 2147483647 cents = $21,474,836.47
$20,000,000.00 + $2,000,000.00 = -20,949,672.96 dollars
```

**QR q10-03** appears at [V10.2c], 8 seconds. Caption: "q10-03 · When cents overflow".

> Now for whole cents. Whole numbers are exact, but in a lot of programs, they can only get so big. One very common kind stops at a little over two billion. That sounds like plenty. But if you're counting cents, it's only about twenty-one million dollars.
>
> So here's an account with twenty million dollars in it, and somebody deposits two million more. The number hits its limit and wraps around, a bit like the odometer in an old car. <break time="0.4s" /> And now the balance is minus twenty point nine million dollars.
>
> The answer is to use a bigger kind of whole number. The next size up has room for about ninety-two quadrillion dollars, so you should be all right.

### 10.3 Cents of what? · ≈ 0:40

**Visual.** [V10.3a] A bare number, "1234", with a `YELLOW` question mark. Two readings appear:
"$12.34" in `GREEN` and "$1,234.00" in `RED`. [V10.3b] A price tag, "¥1000". It goes through a box
labelled "assume two decimal places" and comes out as "¥10.00" in `RED`. The q10-04 line prints.
[V10.3c] Two tags with the currency attached: "1234 US cents", "1000 yen". Both turn `GREEN`.

**On screen**

```output
Wrong exponent: 1000 JPY stored as cents shows as 10 JPY
```

**QR q10-04** appears at [V10.3b], 8 seconds. Caption: "q10-04 · Minor units that don't fit".

> There's another problem with whole cents, and it's an easy one to miss. A plain number doesn't tell you what it's counting.
>
> Say your database has the number one thousand two hundred and thirty-four in it. Is that cents, or is it dollars? If one part of your program guesses wrong, a twelve dollar charge turns into a twelve hundred dollar one.
>
> And not every currency has cents. The Japanese yen doesn't, so a thousand yen is stored as a thousand. If your program assumes there are always two digits after the point, it'll show that as ten yen.
>
> So keep the currency right next to the amount, wherever it goes. Then nobody has to guess.

### 10.4 When floats are fine · ≈ 0:50

**Visual.** [V10.4a] A forecast chart: a line with a wide shaded band around it, in `BLUE`. The
band is far wider than a tiny marked dot labelled "float error". [V10.4b] A ledger with exact
amounts, in `GOLD`. [V10.4c] A value moves from the chart to the ledger and passes through a gate
labelled "round once"; it comes out as a `GOLD` amount with two decimal places. [V10.4d] Both
fade. The sentence "Floats are for measuring. Money is counted." writes itself across an empty
screen. Hold.

> After all that, you might think floats are bad. They're not. They're just made for a different job.
>
> Say you're working out how much your company might make next year. That's a guess. It could easily be off by ten percent, so a tiny error at the far end of the number makes no difference. It's the same with averages, forecasts and simulations. Floats are fast, and they're everywhere, so go ahead and use them.
>
> It's different when you're writing down what somebody actually paid. That has to be right to the cent, and it has to match everybody else's records. So when a guess turns into a real bill, round it once, right then, and store it as whole cents or as a decimal.
>
> If you only remember one thing from this whole series, it could be this. <break time="0.6s" /> Floats are for measuring. Money is counted.

### 10.5 One last challenge · ≈ 0:47

**Visual.** [V10.5a] The gold "10¢" coin from episode 1 returns with its question mark, which turns
into a tick as `Decimal("0.1")` types beneath it. [V10.5b] The q10-05 round trip for $1000.00:
dollars to euros, a snap to the nearest cent, euros to dollars, another snap, and "−$0.02" in
`RED`. The line prints. [V10.5c] QR wall: q10-01 to q10-05 for 10 seconds. **QR q10-02** is on the
wall only. Caption: "q10-02 · One third, to 28 places". [V10.5d] The coin again, solid `GOLD`,
alone. Fade to the credits card.

**On screen**

```output
$1000.00 -> €857.10 -> $999.98   change: -0.02
```

**QR q10-05** appears at [V10.5b], 10 seconds. Caption: "q10-05 · Challenge: there and back again".

> We started this series with a computer that couldn't store ten cents. Now you know why, and you know what to do about it. Count in whole cents. Use decimals for percentages, and make them from text. Check what comes in from outside. And decide how you're going to round before it matters.
>
> Here's one last thing to try. Scan the code in the corner, and you can change dollars into euros and back again. The amounts get rounded to the cent, and the exchange rate for the way back has been rounded too, so a thousand dollars comes back two cents short. Can you find an exchange rate where you always get back exactly what you started with?
>
> That's the end of Money Problems. Thanks for watching, and may everything you add up come out right.

## Fact check before recording

- 10.1: Java's `new BigDecimal(0.1)` prints the full 55-digit value; `new BigDecimal("0.1")`
  prints `0.1`. Verified with OpenJDK 27.0.1.
- 10.2: "one very common kind" of whole number is the 32-bit signed integer (`int` in C, Java
  and C#; SQL `INTEGER` in several databases). 64-bit limit: 2⁶³ − 1 cents ≈ $92.2 quadrillion.
- 10.3: the yen has no minor unit in ISO 4217 (check the current list).
- 10.4: "off by ten percent" is an illustration.
- 10.5: the rate 0.8571 in q10-05 is made up; its inverse is rounded to 1.1667, which is where the
  two cents go. Challenge answer (don't say it): a rate of 1, or a
  whole number like 2 with an exact inverse.
