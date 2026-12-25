# Episode 9 · Doing money right

| | |
|---|---|
| Part | Living with it |
| Target length | about 4 min (estimate; set final timing from the narration audio) |
| Builds on | Stands alone; episodes 1–8 show what goes wrong without these habits |
| Ideas | 1. Count whole cents. 2. Use decimals for percentages, and round once. 3. Check what comes in from outside. |
| QR codes | q09-01, q09-02, q09-04, q09-05 in the video; q09-03 on the QR wall |

## Learning goals

By the end, the viewer can:

- store money as whole cents, and turn it back into dollars only to show it;
- work out a percentage with decimals made from text, and round it once;
- keep floats from getting in through files, databases and other programs.

## Script

### 9.1 A million cents, two ways · ≈ 0:47

**Visual.** [V9.1a] A jar of pennies with a counter running to 1,000,000. [V9.1b] The first
total prints, with the tail after `10000.` in `RED`. [V9.1c] A second jar, same counter. The
second total prints, `1000000`, in `GREEN`. The two totals sit one above the other. [V9.1d] A
card with three empty boxes: "Count whole cents", "Decimals for percentages", "Check what comes
in".

**On screen**

```python
for _ in range(1_000_000):
    as_float += 0.01           # measure a cent
    as_cents += 1              # count a cent
```

```output
float total  = 10000.000000171856
cents total  = 1000000
```

**QR q09-01** appears at [V9.1c], 8 seconds. Caption: "q09-01 · Counting cents".

> Let's add one cent to a total, a million times. We should get ten thousand dollars.
>
> First, we'll do it the usual way, with floating-point numbers. That's what most programs use for anything with a decimal point, and programmers call them floats. We get ten thousand dollars, and a tiny bit extra. Floats can't store one cent exactly, so every time we add one, it's slightly off.
>
> Now let's do it differently. Instead of adding zero point zero one, we'll add one. It's one cent, stored as a whole number. We do that a million times, and the total is a million cents, exactly.
>
> That's most of what you need to know. There are three habits that keep money exact in nearly any program: count in whole cents, use decimals for percentages, and check what comes in from outside.

### 9.2 Count whole cents · ≈ 0:44

**Visual.** [V9.2a] The first box on the card ticks. A price tag, "$19.99", turns over to show
"1999¢" on the back. [V9.2b] "1000000¢" goes through a box labelled "÷ 100" and comes out as two
whole numbers, "10000" and "00", which join up as "$10,000.00". [V9.2c] A hundred-dollar bill
turns over to show "10000¢", and splits into three stacks of "3333¢" and a single penny.

**On screen**

```python
dollars, cents = divmod(as_cents, 100)
print(f"as money     = ${dollars:,}.{cents:02d}")
```

```output
as money     = $10,000.00
```

> The first habit is to store money as a whole number of cents. So nineteen ninety-nine is just one thousand nine hundred and ninety-nine.
>
> Computers are very good at whole numbers. When you add them or compare them, there's nothing to round, so the answer is simply right.
>
> You only turn it back into dollars when a person needs to read it. And that's easy. You divide by a hundred. The whole part is the dollars, and what's left over is the cents.
>
> It helps when you're splitting a bill, too. A hundred dollars between three people is three thousand three hundred and thirty-three cents each, and one cent left over. You can see that last cent sitting there, so you can decide who gets it, instead of losing it.

### 9.3 Decimals for percentages · ≈ 1:01

**Visual.** [V9.3a] The second box ticks. "$2.50 × 5%" becomes "12.5¢" on a cent ruler, exactly
halfway between 12 and 13. The q09-02 line `0.1250` prints. [V9.3b] Two arrows, "round ties up"
to 13¢ and "round ties to even" to 12¢. [V9.3c] Two lines of code side by side, with the
quotation marks in one of them outlined in `YELLOW`. The one with quotes gives `1.01` in
`GREEN`; the one without gives `1.00` in `RED`.

**On screen**

```python
print("from '1.005'    =", Decimal("1.005").quantize(CENT, rounding=ROUND_HALF_UP))
print("from 1.005      =", Decimal(1.005).quantize(CENT, rounding=ROUND_HALF_UP))
```

```output
2.50 x 0.05     = 0.1250
half up         = 0.13
half even       = 0.12
from '1.005'    = 1.01
from 1.005      = 1.00
```

**QR q09-02** appears at [V9.3c], 8 seconds. Caption: "q09-02 · Decimal, done right".

> Sooner or later, though, you'll need a percentage, like a sales tax. Five percent of two dollars and fifty cents is twelve and a half cents, and that isn't a whole number.
>
> That's what a decimal type is for. It stores the digits just as you'd write them on paper, so you get exactly twelve and a half cents. Then you round it to a whole cent, once, at the end, using a rule you picked. Here, one common rule gives you thirteen cents and another gives you twelve. Your accountant will know which one you need.
>
> There's one thing to watch out for. When you make a decimal, put the number in quotation marks, so it's text. If you leave them off, Python turns it into a float first, and the decimal gets the float's error. We tried it with a dollar and half a cent. With the quotes, it rounded up to a dollar and one cent. Without them, it rounded down to a dollar. <break time="0.4s" /> We lost a cent to a missing pair of quotation marks.

### 9.4 Check what comes in · ≈ 0:55

**Visual.** [V9.4a] The third box ticks. A box labelled "your program", `GREEN` inside, with
doors labelled "web page", "file", "database", "spreadsheet". [V9.4b] Through one door comes a
slip of text: `{"item": "coffee", "price": 4.35}`. The price turns `BLUE` as it crosses, and the
first q09-04 line prints in `RED`. [V9.4c] The same slip comes in again past a guard labelled
"read prices as decimals". It stays `GREEN`, and the second line prints.

**On screen**

```python
as_decimal = json.loads(text, parse_float=Decimal)
```

```output
float price x 100   = 434.99999999999994
Decimal price x 100 = 435.00
```

**QR q09-04** appears at [V9.4b], 8 seconds. Caption: "q09-04 · JSON without floats".

> The third habit is about everybody else. Your program can do all of this right, and then get a float from somewhere else, like a web page, a file, a database or a spreadsheet.
>
> Here's a common example. When programs send each other data, they often use a text format called JSON. This one has a coffee in it, for four thirty-five. When Python reads it, it turns the price into a float, and it doesn't mention it. So when we multiply by a hundred to get cents, we get four hundred and thirty-four point nine nine nine, and so on. If the next step drops everything after the point, we've lost a cent on that coffee.
>
> It takes one setting to fix. You tell Python to read prices as decimals, and you get exactly four hundred and thirty-five.
>
> So whenever money comes into your program, turn it into whole cents or decimals right there, before you do anything else with it.

### 9.5 Recap and challenge · ≈ 0:51

**Visual.** [V9.5a] The card fills the screen, all three boxes ticked in `GREEN`, and holds for
at least 8 seconds:

1. Count whole cents.
2. Use decimals for percentages. Make them from text. Round once.
3. Check what comes in.

[V9.5b] Random amounts fly past, each splitting into parts that snap back together. On the left,
"divide and round", most of them fail to fit and flash `RED`. On the right, "whole cents", every
one fits. The two q09-05 lines print. [V9.5c] QR wall: q09-01 to q09-05 for 10 seconds.
**QR q09-03** is on the wall only. Caption: "q09-03 · A tiny Money type". [V9.5d] Teaser: the first
two ticks on the card flicker and turn into question marks.

**On screen**

```output
float_split  failed 7431 of 10000
allocate     failed 0 of 10000
```

**QR q09-05** appears at [V9.5b], 10 seconds. Caption: "q09-05 · Challenge: test the invariant".

> Those are the three habits. Count whole cents. Use decimals for percentages, and round once. And check what comes in.
>
> Do they make a difference? We took ten thousand random amounts of money, and split each one between anywhere up to twelve people. Then we checked whether the parts still added up to the total. When we used floats, and just divided and rounded, it went wrong seven thousand four hundred and thirty-one times. When we counted in whole cents, and handed out whatever was left over, it went wrong <break time="0.5s" /> zero times.
>
> Scan the code in the corner, and you can run that test yourself. Try breaking the good version on purpose, and see if the test notices. Then write one like it for your own code.
>
> These habits will take care of most problems. But they can go wrong too. Next time, in the last video, we'll see how.

## Fact check before recording

- 9.3: "one common rule gives you thirteen cents and another gives you twelve": half up and half
  even (q09-02's output).
- 9.4: Python's `json.loads` turns JSON numbers with a fraction or exponent into `float`
  unless `parse_float` is given.
- 9.5: 7431 and 0 failures come from q09-05 with `random.Random(2026)`, amounts up to $10,000
  split between 1 and 12 people; confirm the output in Python Online before recording.
