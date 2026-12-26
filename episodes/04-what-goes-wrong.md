# Episode 4 · What goes wrong

| | |
|---|---|
| Part | The problem |
| Target length | about 4 min (estimate; set final timing from the narration audio) |
| Builds on | Stands alone; episode 3 shows where the errors come from |
| Ideas | 1. A leftover sliver can keep a paid-off loan open. 2. When two systems disagree by a cent, a person has to find out why. 3. Errors that all go the same way add up to real money. |
| QR codes | q04-01, q04-03 … q04-05 in the video; q04-02 on the QR wall |

## Learning goals

By the end, the viewer can:

- explain how a loan can be fully paid and still not have a balance of zero;
- say why a one-cent disagreement between two systems is expensive;
- explain why always chopping moves real money, while rounding to the nearest cent mostly evens out.

## Script

### 4.1 Paid off, or not? · ≈ 1:02

**Visual.** [V4.1a] A loan statement: "Loan amount $1,000.00, no interest", then "11 payments of $83.33"
and "1 payment of $83.37", and "= $1,000.00" in `GREEN`. [V4.1b] The q04-01 console prints the
final balance, `$-0.00`; the minus sign glows `RED`. [V4.1c] A "PAID IN FULL" stamp swings
down and stops in mid-air, held up by a `RED` label: `balance == 0: False`. [V4.1d] A
magnifier over the zero shows a speck of gold. Envelopes pile up beside the statement: "Amount
due: $0.00".

**On screen**

```python
balance = 1000.00
payments = [83.33] * 11 + [83.37]
```

```output
statement says:    $-0.00
balance == 0:      False
```

**QR q04-01** appears at [V4.1b], 8 seconds. Caption: "q04-01 · Paid off, or not?".

> Here's an interest-free loan for a thousand dollars, paid back over a year. There are eleven payments of eighty-three thirty-three, and a last one of eighty-three thirty-seven. Add those up, and it's exactly a thousand dollars. The loan is paid off.
>
> But look at the final balance. It says minus zero dollars and zero cents. And when we ask the program whether the balance is zero, it says no.
>
> That's because the amounts were stored as floating-point numbers, or floats. It's the usual way to store a number with a decimal point, but it can't hold most prices exactly. Each payment was off by a tiny bit, and when they're all done there's a sliver left over. It's far less than a billionth of a cent.
>
> Nobody would miss it. But if the program is waiting for the balance to reach zero, that never happens. So the account stays open, and the customer might keep getting a bill for nothing. Then they call to complain, and somebody has to work out what's going on.
>
> So let's look at what errors like this really cost.

### 4.2 Two lists that don't match · ≈ 1:04

**Visual.** [V4.2a] Two lists side by side, "the shop" and "the bank", with the same payments.
Tick marks run down the pairs as they match. [V4.2b] One row stops: "fee on $0.30". A close-up
of a cent ruler: 5% of 30¢ is 1½¢, exactly halfway. The bank's arrow goes up to 2¢. The shop's
dot sits a hair to the left of halfway, and its arrow goes down to 1¢. [V4.2c] The q04-03
rows print; the `<- break` markers glow `RED`. [V4.2d] A person at a desk opens a folder
labelled "1¢". The clock behind them moves on by an hour.

**On screen**

```output
$0.30: float 0.01  decimal 0.02  <- break
$0.70: float 0.03  decimal 0.04  <- break
$1.00: float 0.05  decimal 0.05
```

**QR q04-03** appears at [V4.2c], 8 seconds. Caption: "q04-03 · Two systems, one cent apart".

> Money usually gets written down in more than one place. If you pay by card, the shop has a record of it, and so does the bank. So every day, somebody compares the two lists to make sure they match.
>
> Now say there's a five percent fee on a thirty cent payment. That's one and a half cents, and you can't charge half a cent, so it has to be rounded. The bank's program stores the number exactly, sees that it's halfway, and rounds up to two cents. The shop's program uses floats. The number it gets is a hair under one and a half, so it rounds down, to one cent.
>
> Each program works fine by itself. But now the lists don't match, and a computer can't tell you which one is right. So a person has to look up both records and figure out what happened. That could easily take an hour, over one cent.
>
> We did pick these prices because they show the problem, so it won't happen on every payment. But a business can have thousands of payments a day, and it only takes a few.

### 4.3 When it always goes the same way · ≈ 0:55

**Visual.** [V4.3a] A cent ruler. Amounts land on it and move to the nearest cent, some left,
some right, in equal numbers. [V4.3b] The rule changes to "chop": every arrow now points left.
[V4.3c] 100,000 tiny account icons. First pass, "round to the nearest cent": a meter wobbles
and stops at "off by 46¢" in `GREY`. [V4.3d] Second pass, "chop": the meter climbs steadily
and stops at "$500.48" in `RED`. Hold in silence for a second.

**On screen**

```output
after truncating:  67950.88  short by 500.48
after rounding:    68451.82  off by -0.46
```

**QR q04-04** appears at [V4.3d], 8 seconds. Caption: "q04-04 · Truncation's one-way street".

> So far, the errors have gone both ways. Some amounts end up a little high, some a little low, and over thousands of payments they mostly even out. It gets worse when they all go the same way.
>
> The usual cause is chopping. Instead of rounding to the nearest cent, the program drops whatever comes after it. Four point nine cents becomes four.
>
> Here's one day of interest on a hundred thousand made-up savings accounts. First, we round every one to the nearest cent, and add them up. The total is off by forty-six cents, across all hundred thousand accounts.
>
> Now we do it again, but we chop. <break time="0.4s" /> This time it's short by five hundred dollars. And that's one day. No customer lost more than a cent, so none of them would notice. But every one of those cents stayed with the bank.
>
> There weren't even any floats in that example. The numbers were exact, right up until we chopped them.

### 4.4 The stock index that sank · ≈ 0:42

**Visual.** [V4.4a] A line chart starting in January 1982 at 1000. It slides steadily down,
month after month, to "≈ 525". [V4.4b] Inset: one update. The new value has six decimal places;
the last three are sliced off and fall into a `RED` bin. Counter: "thousands of times a day".
[V4.4c] A `GREEN` arrow jumps from the end of the line up to "≈ 1,099". Caption: "chopping, not
floating point".

> Something like that really happened, to a stock exchange. In 1982, the exchange in Vancouver started a new index, which is one number that tells you how the whole market is doing. It started at one thousand.
>
> The computer updated that number thousands of times a day. And each time, it kept three decimal places and chopped off the rest. So each update lost less than a thousandth of a point.
>
> After about two years, the index had dropped to around five hundred and twenty-five. The market hadn't dropped like that at all. When they worked it out again properly, the real number was nearly eleven hundred. <break time="0.5s" /> More than half of it had been chopped away, less than a thousandth at a time.

### 4.5 Recap and challenge · ≈ 0:44

**Visual.** [V4.5a] Two meters side by side. "Errors both ways" wobbles around zero. "Errors one
way" climbs steadily off the top of the frame. [V4.5b] The q04-05 output: three totals, with
the digits that differ in `RED`. [V4.5c] QR wall: q04-01 to q04-05 for 10 seconds. **QR q04-02**
is on the wall only. Caption: "q04-02 · The loop that skips zero". [V4.5d] Teaser: `0.1 + 0.2`
appears in three different fonts and colour schemes, each followed by the same
`0.30000000000000004`.

**On screen**

```output
in time order:   263006.59000000014
largest first:   263006.59
smallest first:  263006.58999999985
```

**QR q04-05** appears at [V4.5b], 10 seconds. Caption: "q04-05 · Challenge: reconcile these".

> A tiny error can keep a loan open, or cost somebody an afternoon looking for a cent. But the one to really watch for is the error that always goes the same way. Errors that go both ways mostly even out. Errors that go one way keep adding up.
>
> If you'd like to try something, scan the code in the corner. It has three reports in it. They add up the same thousand payments, just in a different order, and they get three slightly different totals. See if you can make them agree. Here's a hint: store each amount as a whole number of cents.
>
> All of our examples so far have been in Python. So maybe this is just a Python problem? Next time, we'll ask some other languages.

## Fact check before recording

- 4.1: "far less than a billionth of a cent": the leftover is 1.28 × 10⁻¹³ dollars, about
  1.3 × 10⁻¹¹ cents (q04-01's output). "The customer might keep getting a bill" is a
  possibility, not a claim about a named lender.
- 4.2: 0.30 × 0.05 in floats is just below 0.015: confirm with `Decimal(0.30 * 0.05)`. "Could
  easily take an hour" is an illustration.
- 4.3: 500.48 and 0.46 are q04-04's output (5 % a year, balances up to $10,000).
- 4.4 Vancouver Stock Exchange index: launched January 1982 at 1000.000; recalculated
  about 3,000 times a day and truncated to three decimals; about 524.811 by November
  1983; recalculation gave about 1098.892. Check against the commonly cited Wall Street
  Journal (8 November 1983) and Toronto Star reports, or McCullough and Vinod (1999).
  Some sources give "about 520 after 22 months".
- 4.5: since Python 3.12, `sum()` of floats uses compensated summation and gives the same total
  for all three orders; the snippet uses a plain loop for that reason.
