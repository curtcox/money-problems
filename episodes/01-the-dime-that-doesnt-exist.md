# Episode 1 · The dime that doesn't exist

| | |
|---|---|
| Part | The problem |
| Target length | about 4 min (estimate; set final timing from the narration audio) |
| Builds on | Nothing |
| Ideas | 1. Some numbers never end, and which ones depends on how you write them. 2. For a computer, ten cents is one of those, so it stores something close. 3. Only 4 of the 100 cent amounts are exact. |
| QR codes | q01-01, q01-03 … q01-05 in the video; q01-02 on the QR wall |

## Learning goals

By the end, the viewer can:

- explain why a computer can't store ten cents exactly, using one third as the comparison;
- explain why `0.1 + 0.2` isn't equal to `0.3`;
- look at a price and say whether a computer can store it exactly.

## Script

### 1.1 Ten cents plus twenty cents · ≈ 0:44

**Visual.** [V1.1a] Black canvas. A gold coin labelled "10¢" and a gold coin labelled "20¢"
slide together; a plus sign appears between them. [V1.1b] The coins dissolve into the q01-01
code. The console prints `a + b        = 0.30000000000000004`; the final `4` pulses `RED`.
[V1.1c] The next line prints `a + b == 0.30: False`; the word False glows `RED`. [V1.1d] The
quarter-and-half lines print `0.75` and `True` in `GREEN`. Hold. [V1.1e] The "10¢" coin
returns, alone, with a `YELLOW` question mark.

**On screen**

```python
a = 0.10
b = 0.20
print("a + b        =", a + b)
print("a + b == 0.30:", a + b == 0.30)
```

```output
a + b        = 0.30000000000000004
a + b == 0.30: False
0.25 + 0.50 = 0.75
0.25 + 0.50 == 0.75: True
```

**QR q01-01** appears at [V1.1c], 8 seconds. Caption: "q01-01 · Ten cents plus twenty cents".

> Ask Python, one of the most popular programming languages, to add ten cents and twenty cents. It doesn't say thirty cents. It says zero point three, then fifteen zeros, then a four. And if you ask whether that's equal to thirty cents, it says no.
>
> Now try a quarter plus fifty cents. That comes out to exactly seventy-five cents, and Python agrees that they're equal.
>
> So the computer can add. It just has trouble with some amounts and not with others. In the next few minutes we'll see why, and by the end you'll be able to look at a price and tell which kind it is.
>
> The surprising thing is that the adding isn't the problem. It goes wrong before that, as soon as you type in ten cents.

### 1.2 Numbers that never end · ≈ 0:40

**Visual.** [V1.2a] "1/3" appears in `YELLOW`. An arrow leads to "0.3", then "0.33", then
"0.333", trailing into "0.3333333…". [V1.2b] A bar one third long, as a dashed outline.
Beneath it, boxes labelled "tenths", "hundredths", "thousandths". Three tenths slide into the
outline, then three hundredths, then three thousandths; each time a smaller `RED` gap is
left at the end. [V1.2c] The bar becomes a pie, cut cleanly into three equal slices.

> Let's start with a number you already know is awkward: one third. Write it as a decimal and you get zero point three three three, and the threes never stop. Wherever you decide to stop writing, you're a little bit short.
>
> That's because of how we write numbers. The places after the decimal point are tenths, then hundredths, then thousandths. Each one is the last one cut into ten pieces. And you can't build exactly one third out of those pieces, however many you use.
>
> There's nothing wrong with one third. You can cut a pie into three slices. It just doesn't fit the way we write numbers down.
>
> Computers have the same problem, but with different numbers.

### 1.3 Counting in halves · ≈ 0:51

**Visual.** [V1.3a] The boxes from 1.2 come back, and their labels change from "tenths,
hundredths, thousandths" to "½, ¼, ⅛, 1/16 …". [V1.3b] A dollar-long bar fills in `BLUE`:
½ for "50¢", ¼ for "25¢", ½ + ¼ for "75¢". Each lands exactly on its mark and turns `GREEN`.
[V1.3c] A dashed outline for "10¢". The 1/16 piece slides in, then 1/32. The 1/64 and 1/128
pieces are tried, stick out past the end in `RED`, and are put back. Then 1/256 and 1/512
slide in. The camera zooms in on the end each time: there's always a gap. [V1.3d] "1/3 in
decimal: 0.3333…" and "1/10 in binary: 0.000110011…" appear one above the other.

> We write numbers with ten digits. Computers use two, zero and one. So inside a computer, the places after the point aren't tenths and hundredths. They're halves, then quarters, then eighths, and so on. Each one is half as big as the one before.
>
> Some amounts fit that nicely. Fifty cents is half a dollar. Twenty-five cents is a quarter. Seventy-five cents is a half plus a quarter.
>
> Now try to make ten cents, which is a tenth of a dollar. A sixteenth is too small, so add a thirty-second. That's closer, but still short. The next two pieces are both too big for the gap, so you skip them and use smaller ones. And you can keep going like that forever, getting closer and closer to a tenth without ever landing on it.
>
> <break time="0.4s" /> For a computer, ten cents is like one third is for us. The digits never end.

### 1.4 What gets stored instead · ≈ 1:04

**Visual.** [V1.4a] The endless string `0.0001100110011…` scrolls right until a `YELLOW`
line drops across it: "stop here and round". Everything past the line falls away. [V1.4b]
The console prints the q01-03 line. The first `1` is `YELLOW`; the tail after the run of
zeros is `RED`. [V1.4c] The float line: a short piece of number line near 0.3 with two tick
marks. An arrow labelled "0.30, as typed" points to the left tick; an arrow labelled "0.10 +
0.20" points to the right one, labelled `0.30000000000000004`. [V1.4d] The console shows a
bare `0.1` (typed on screen, not from a snippet); a small `RED` dot pulses behind it.

**On screen**

```python
print("Decimal(0.1)  =", Decimal(0.1))
```

```output
Decimal(0.1)  = 0.1000000000000000055511151231257827021181583404541015625
```

**QR q01-03** appears at [V1.4b], 8 seconds. Caption: "q01-03 · What the computer really stores".

> A computer can't store digits that go on forever, so at some point it has to stop, and round. The usual kind of number with a decimal point is called a floating-point number, or a float for short. It keeps a fixed number of digits, and the rest get rounded off.
>
> So when you type in ten cents, the computer stores the closest number it can. We can ask Python to show us that number in full. It's zero point one, then sixteen zeros, and then a lot of digits that shouldn't be there. It's too big, by a few billionths of a billionth of a dollar.
>
> Twenty cents is stored a little too high as well, and thirty cents is stored a little too low. So when you add ten and twenty, you don't land on the number that's stored for thirty. You land right next to it. That's where the four on the end came from.
>
> Most of the time you'd never notice. Ask Python to print ten cents, and it tidies it up and shows you zero point one. But the error is still in there.

### 1.5 Which prices are exact? · ≈ 0:33

**Visual.** [V1.5a] A 10 × 10 grid of cells labelled $0.00 to $0.99 builds row by row (the
cent grid). All cells start `GREY`. [V1.5b] As the code tests them, cells turn dim `RED` one
after another, except $0.00, $0.25, $0.50 and $0.75, which glow `GREEN`. [V1.5c] Everything
but the four green cells fades back; "4 of 100" appears large. Hold in silence for a second.
[V1.5d] Two price tags: "$9.75" turns `GREEN`, "$9.99" turns `RED`.

**On screen**

```python
for cents in range(100):
    true_value = Fraction(cents, 100)
    stored = Fraction(cents / 100)       # the exact value of the double
    if stored == true_value:
        exact.append(cents)
```

```output
exact: [0, 25, 50, 75]
4 of 100 cent values are stored exactly
```

**QR q01-04** appears at [V1.5c], 8 seconds. Caption: "q01-04 · Which cents are exact?".

> So which amounts can a float store exactly? Here's every amount from zero to ninety-nine cents. The code goes through them one at a time, and checks whether the stored number is exactly right.
>
> Out of a hundred amounts, it's right for four. <break time="0.6s" /> Zero, twenty-five cents, fifty cents and seventy-five cents.
>
> Those are the ones you can make out of halves and quarters. Every other amount is stored slightly wrong, and that goes for bigger prices too. Nine seventy-five is exact. Nine ninety-nine isn't. So now you can tell just by looking at the cents.

### 1.6 Recap and challenge · ≈ 0:55

**Visual.** [V1.6a] Two lines appear, one at a time: "Computers count in halves, so 10¢ never
comes out even" and "Only .00, .25, .50 and .75 are exact". [V1.6b] The q01-05 code and its
output, with the number `1000` outlined in `YELLOW`. [V1.6c] For the disclosure, a small
caption: "synthetic voice". [V1.6d] QR wall: q01-01 to q01-05 for 10 seconds. **QR q01-02** is
on the wall only. Caption: "q01-02 · Ten cents in binary". [V1.6e] Teaser: a house with the
price tag "$1,000,000.01"; the cent falls off.

**On screen**

```python
STEPS = 1000
exact = [n for n in range(STEPS) if Fraction(n / STEPS) == Fraction(n, STEPS)]
print(len(exact), "of", STEPS, "are exact:", exact[:10])
```

```output
8 of 1000 are exact: [0, 125, 250, 375, 500, 625, 750, 875]
```

**QR q01-05** appears at [V1.6b], 10 seconds. Caption: "q01-05 · Challenge: other denominators".

> So that's why ten cents plus twenty cents comes out wrong. A computer counts in halves and quarters, and ten cents can't be built out of those, so it stores something very close instead. The same is true of nearly every price you'll ever type in.
>
> If you'd like to play with it, scan the code in the corner. It opens a program that does the same check for tenths of a cent. It finds eight exact amounts out of a thousand. Change the one thousand to sixty-four, and before you run it, guess how many will be exact.
>
> One quick note. The voice you're hearing is synthetic. It's text-to-speech, built from a model of Curt Cox's voice, and it reads names from code as ordinary English words, so some of them may sound different from the way programmers say them.
>
> Next time, we'll see what happens to that tiny error when the amounts get big. At some point, the cents disappear completely.

## Fact check before recording

- 1.3: 1/10 = 1/16 + 1/32 + 1/256 + 1/512 + … (binary 0.000110011…); 1/64 and 1/128 are each
  larger than the gap left after 1/16 + 1/32.
- 1.4: "a few billionths of a billionth of a dollar": the stored 0.1 is 5.55 × 10⁻¹⁸ too high
  (q01-03's output). 0.20 above and 0.30 below: q01-04's output.
- 1.4: `print(0.1)` shows `0.1` (shortest round-trip repr, Python 3.1 and later).
- 1.5: 9.75 is stored exactly and 9.99 isn't: `Decimal(9.75)`, `Decimal(9.99)`.
- 1.6: challenge answer (don't say it): all 64 are exact.
- 1.6: confirm the narration voice before generating, and keep the disclosure wording
  in step with README.md, "How this series was made".
