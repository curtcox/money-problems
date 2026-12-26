# Episode 3 · Where it bites

| | |
|---|---|
| Part | The problem |
| Target length | about 4 min (estimate; set final timing from the narration audio) |
| Builds on | Stands alone; episode 1 says why most prices are stored inexactly |
| Ideas | 1. The error is tiny and usually stays tiny. 2. It turns into a wrong answer when a program asks a yes-or-no question. 3. It turns into a whole cent when a program chops instead of rounding. |
| QR codes | q03-01 … q03-03, q03-05 in the video; q03-04 on the QR wall |

## Learning goals

By the end, the viewer can:

- explain how an invisible error can flip a yes-or-no check, like a free-shipping limit;
- explain why turning dollars into cents by chopping loses a cent, and what to do instead.

## Script

### 3.1 Free shipping, almost · ≈ 0:48

**Visual.** [V3.1a] A shopping cart with three price tags, "$16.99", "$18.00", "$15.01", and a
banner: "Free shipping on orders of $50.00 or more". [V3.1b] The tags add up on screen to
"$50.00" in `GREEN`. [V3.1c] Under it, the message types out: `Add $0.00 more for free
shipping.` The `$0.00` pulses `RED`. Hold.

**On screen**

```output
on screen: $50.00
Add $0.00 more for free shipping.
```

> Picture an online store with free shipping on orders of fifty dollars or more. You put three things in your cart. One is sixteen ninety-nine, one is eighteen dollars, and one is fifteen oh one. That's exactly fifty dollars, and that's what it says on the screen. But underneath, it says: add zero dollars and zero cents more for free shipping.
>
> That's what this code really prints. And whoever wrote it did something perfectly normal. They stored the prices as floating-point numbers, or floats, which is how most programming languages store a number with a decimal point.
>
> The trouble is that floats can't hold most prices exactly. Each one is off by a tiny amount. So in this video, we'll look at how tiny that is, and then at two ways it can turn into a mistake that somebody notices.

### 3.2 How small is the error? · ≈ 0:39

**Visual.** [V3.2a] A gold cent drops into a glass jar, then another, faster and faster, while
a counter climbs to 1,000,000. [V3.2b] The console prints the last line of q03-01. The total
enlarges: `10000.00` stays white, and the rest of the digits turn `RED`. [V3.2c] A "round to
the nearest cent" label passes over it, and the red digits vanish.

**On screen**

```python
total = 0.0
for count in range(1, 1_000_001):
    total += 0.01
```

```output
1,000,000 cents  total 10000.000000171856   off by 1.7e-07
```

**QR q03-01** appears at [V3.2b], 8 seconds. Caption: "q03-01 · A cent, a million times".

> Let's put a cent in a jar, and do that a million times, keeping the total in a float. We should end up with exactly ten thousand dollars.
>
> We get ten thousand dollars, plus less than a millionth of a dollar. Every time we added a cent, the total got rounded a little, and those bits of rounding piled up. But even after a million of them, it's far too small to see. If we round to the nearest cent, the answer is right.
>
> So most of the time, the error stays tiny and nobody gets hurt. It only becomes a problem when the program does something where even a tiny error matters.

### 3.3 Yes-or-no questions · ≈ 0:57

**Visual.** [V3.3a] The cart returns, with the q03-02 code beside it. The console prints
`subtotal: 49.99999999999999`. [V3.3b] A number line with a bold line at "50". The total sits
as a `YELLOW` dot a hair to the left of it. Left of the line is labelled "no free shipping",
right of it "free shipping". [V3.3c] The three price tags swap places in the cart; the dot
jumps onto the line and "Free shipping!" lights up `GREEN` (computed in the scene: the order
$16.99, $15.01, $18.00 gives 50.0).

**On screen**

```python
if subtotal >= FREE_SHIPPING_AT:
```

```output
subtotal: 49.99999999999999
```

**QR q03-02** appears at [V3.3a], 8 seconds. Caption: "q03-02 · Free shipping, almost".

> One of those is a yes-or-no question. Is the order at least fifty dollars? Did the customer pay in full? Is this account below zero?
>
> Back to our cart. The total in the program wasn't quite fifty. It was forty-nine point nine nine nine, with a lot more nines after that. When it showed you the total, it rounded it, so you saw fifty dollars. But when it checked for free shipping, it used the number it had stored, and that number is less than fifty. It's only less by a sliver, but the question was yes or no, so the answer is no.
>
> Money is full of limits like that, and people land exactly on them all the time. They add one more thing to get to fifty dollars. They pay exactly what they owe.
>
> And it's a miserable thing to track down, because it comes and goes. Put the same three things in the cart in a different order, and this time you get your free shipping.

### 3.4 Chopping instead of rounding · ≈ 0:54

**Visual.** [V3.4a] A price tag "$0.29" goes into a box labelled "× 100" and comes out as
"28.999999999999996". It goes into a second box labelled "drop everything after the point"
and comes out as "28". A cent rolls away. [V3.4b] The q03-03 line for 0.29 prints, with `28`
in `RED`. [V3.4c] A 100 × 100 grid of tiny cells, one for every amount from $0.00 to $99.99;
573 cells turn `RED` (draw the real pattern from q03-03). The count line prints. [V3.4d] The
`round()` line prints `0`, and every red cell turns `GREEN`.

**On screen**

```output
0.29  * 100 = 28.999999999999996   int: 28
573 of 10,000 amounts lose a cent with int()
0 of 10,000 amounts lose a cent with round()
```

**QR q03-03** appears at [V3.4b], 8 seconds. Caption: "q03-03 · Dollars to cents, the wrong way".

> The other one happens when you turn dollars into cents. Lots of programs do that, and it's a good idea, because a computer can store whole numbers exactly. But look at how it often gets done. You take the price, multiply by a hundred, and drop everything after the decimal point.
>
> Try it with twenty-nine cents. That's stored slightly too low, so when you multiply by a hundred, you get twenty-eight point nine nine nine, and so on. Now drop everything after the point, and you've got twenty-eight. <break time="0.4s" /> We were off by almost nothing, and now we're off by a whole cent.
>
> We checked every amount from zero up to ninety-nine dollars and ninety-nine cents. That's ten thousand amounts, and five hundred and seventy-three of them lose a cent. That's more than one in twenty.
>
> Luckily, this one is easy to fix. Don't chop the end off. Round to the nearest cent, and all ten thousand come out right.

### 3.5 Recap and challenge · ≈ 0:50

**Visual.** [V3.5a] Two lines appear, one at a time, each with its picture from earlier: "Yes-or-no
questions right at the limit" (the cart), "Chopping instead of rounding" (the 29¢ tag).
[V3.5b] The q03-05 code and its output. Nothing in the code is highlighted: finding the lines is
the viewer's job. [V3.5c] QR wall: q03-01 to q03-05 for 10 seconds. **QR q03-04** is on the wall
only. Caption: "q03-04 · Same numbers, different order". [V3.5d] Teaser: a loan statement
reading "Balance: $0.00" with a "PAID IN FULL" stamp stopped in mid-air above it.

**On screen**

```python
subtotal = 0
for price in order["items"]:
    subtotal += price
tax = round(subtotal * order["tax_rate"], 2)
total = subtotal + tax
cents = int(total * 100)
```

```output
charging 3276 cents
balance due!
```

**QR q03-05** appears at [V3.5b], 10 seconds. Caption: "q03-05 · Challenge: find the risky lines".

> So the error in a float is tiny, and it usually stays that way. It causes trouble when a program asks a yes-or-no question right at the limit, or when it chops the end off a number instead of rounding it. If you ever read code that handles money, look for those two first.
>
> Here's one to practise on. Scan the code in the corner, and you'll get a little checkout program. The customer owes thirty-two seventy-seven, and pays thirty-two seventy-seven. The program charges them a cent too little, and then tells them they still owe money. That's both of the mistakes you just saw. See if you can find them. There are three more risky lines in there, if you want to keep going.
>
> Next time, we'll look at what this does to a business, starting with a loan that's been paid off and won't close.

## Fact check before recording

- 3.2: "less than a millionth of a dollar": the final error is 1.7 × 10⁻⁷ dollars (q03-01).
- 3.3: the order $16.99, $15.01, $18.00 adds up to exactly 50.0 with a plain running total;
  four of the six possible orders do.
- 3.3: "people land exactly on them all the time" is an everyday observation, not a statistic.
- 3.4: "more than one in twenty": 573 / 10,000 = 5.73 %. All 573 come out one cent low.
- 3.5: "three more risky lines": the snippet's comment says five in all. The two from the video
  are `int(total * 100)` and `order["paid"] == total`.
