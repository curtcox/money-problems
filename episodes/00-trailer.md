# Episode 0 · Trailer: Ten cents that don't exist

| | |
|---|---|
| Track | – |
| Target length | about 1.5 min |
| Builds on | Nothing |
| QR codes | q00-01 |

## Script

### 0.1 Two surprises · ≈ 0:47

**Visual.** [V0.1a] Black canvas. A gold "10¢" coin and a gold "20¢" coin slide together.
A console panel prints the first line of q00-01, `0.30000000000000004`. The trailing `4`
pulses `RED`. [V0.1b] Hard cut: a price tag reading "$1.15" slides into a box labelled
"× 100, keep the whole part"; out comes "114¢". A single penny rolls off the right edge of
the frame. [V0.1c] The console prints the second line. Hold, with nothing else moving, while
the QR code is up.

**On screen**

```output
0.10 + 0.20         = 0.30000000000000004
int(1.15 * 100)     = 114
```

**QR q00-01** appears at [V0.1c], 8 seconds. Caption: "q00-01 · Four surprises".

> Say you ask a computer to add ten cents and twenty cents. You'd expect thirty cents. In Python, a very popular programming language, you get zero point three, then fifteen zeros, and then a four.
>
> Okay, that's a tiny error. So try another one. Take a price of one dollar and fifteen cents, and turn it into cents by multiplying by a hundred and keeping the whole part. Lots of real programs do exactly that. You should get a hundred and fifteen. You get a hundred and fourteen. <break time="0.5s" /> A whole cent is gone.
>
> The computer isn't broken. This is how computers normally store numbers with a decimal point, and most prices don't quite fit. You can try it yourself. Scan the square code in the corner with your phone, and the program opens in your browser.

### 0.2 The series · ≈ 0:42

**Visual.** [V0.2a] The title "Money Problems" writes itself, with the subtitle "why
floating point can't count your cents". [V0.2b] Four of the series' visuals, one at a time,
each on screen long enough to read: a shopping cart whose total says "$50.00" next to "Add
$0.00 more for free shipping"; a loan statement with a "PAID IN FULL" stamp stopped in
mid-air; a penny sliced into slivers dropping into a jar; a checklist with three boxes
ticking themselves. [V0.2c] End card: "Episode 1 · The dime that doesn't exist".

> This series is about why that happens, and what to do about it. We'll start with why a computer can't store ten cents. Then we'll see how an error that small turns into real trouble, like a store that won't give you free shipping, or a loan that's paid off but won't close. We'll even check the math behind the scheme in the movie Office Space.
>
> And then we'll fix it. There are a few simple habits that keep money exact, and we'll look at where those can trip you up too.
>
> The videos are short, and you don't need to know any of this already. The first one starts with a simple question. <break time="0.5s" /> Why can't a computer store a dime?

## Fact check before recording

- 0.1: "Lots of real programs do exactly that" (multiply by 100 and truncate) is a general
  observation; keep it unquantified. `Math.trunc(1.15 * 100)` is also 114 in JavaScript
  (checked with Node).
