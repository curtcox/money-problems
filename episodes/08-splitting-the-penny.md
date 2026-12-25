# Episode 8 · Splitting the penny

| | |
|---|---|
| Part | Living with it |
| Target length | about 4 min (estimate; set final timing from the narration audio) |
| Builds on | Stands alone |
| Ideas | 1. The parts have to add up to the whole. 2. Round everyone down, then hand out the leftover cents. 3. Who gets the extra cent is a choice, and it can have odd results. |
| QR codes | q08-01 … q08-03, q08-05 in the video; q08-04 on the QR wall |

## Learning goals

By the end, the viewer can:

- explain why rounding each share separately can lose or invent a cent;
- split any amount so that the parts always add up to the whole;
- explain why somebody has to decide who gets the extra cent.

## Script

### 8.1 One cent left over · ≈ 0:40

**Visual.** [V8.1a] A gold "$100.00" bill above three plain circles labelled "A", "B" and "C".
[V8.1b] The bill splits into three stacks labelled "$33.33" that slide to the circles. [V8.1c]
The stacks add back up: "$99.99", in `RED`. A gold penny is left where the bill was, spinning
slowly. [V8.1d] The last q08-01 line prints.

**On screen**

```output
each pays      = 33.33
three shares   = 99.99
missing        = 0.01
in cents: 3333 each, and 1 cent left over
```

**QR q08-01** appears at [V8.1d], 8 seconds. Caption: "q08-01 · A hundred dollars, three ways".

> Three friends are splitting a hundred dollars. That's thirty-three dollars and thirty-three cents each. Now add those back up. <break time="0.5s" /> Ninety-nine ninety-nine. There's a cent missing.
>
> A hundred dollars is ten thousand cents, and you can't divide ten thousand by three. Everybody gets three thousand three hundred and thirty-three, and there's one cent left over.
>
> Between friends, who cares? But in software for a shop or a bank, the parts have to add up to the whole, every single time. Otherwise the books don't balance, and somebody has to go looking for that cent.
>
> So let's look at a way to split money that never loses one. And then we'll look at something strange that it does.

### 8.2 Hand out the leftovers · ≈ 0:50

**Visual.** [V8.2a] Three bars, one per person, each filled almost to the top: 3333 whole cents in
`GOLD`, and a thin `YELLOW` sliver, "⅓ of a cent". [V8.2b] Step 1, "round everyone down": the
slivers come off, and join up into one whole penny in the middle. [V8.2c] Step 2, "hand out the
leftovers": the penny drops onto the first bar. [V8.2d] The q08-02 line prints; `sum $100.00`
glows `GREEN`.

**On screen**

```output
$100.00 [1, 1, 1] -> ['$33.34', '$33.33', '$33.33'] sum $100.00
```

**QR q08-02** appears at [V8.2d], 8 seconds. Caption: "q08-02 · Largest remainder".

> The mistake is to round each person's share on its own. Each one gets rounded without knowing about the others, so there's no reason why they should add up.
>
> Here's what to do instead. First, round everybody down to a whole cent. That way, you can't have handed out too much. There may be a few cents left over.
>
> Then hand those out, one cent at a time, starting with whoever lost the most when you rounded down.
>
> With our three friends, everybody lost a third of a cent, so it's a tie, and our code gives the extra cent to the first person. That's thirty-three thirty-four, thirty-three thirty-three, and thirty-three thirty-three. And that makes a hundred dollars.
>
> It always will, because the only cents you're handing out are the ones that were left over. If you want to look it up, it's called the largest remainder method.

### 8.3 The coupon · ≈ 0:58

**Visual.** [V8.3a] A receipt: "Book $19.99", "Mug $5.00", "Lamp $12.50", and a gold coupon,
"−$5.00". [V8.3b] The coupon splits into three tags, "2.67", "0.67" and "1.67". They add up to
"5.01", in `RED`. [V8.3c] The tags are rounded down and the leftovers handed out: "2.66",
"0.67", "1.67". The sum turns `GREEN`: "5.00". [V8.3d] The mug lifts off the receipt with a tag
"refund $4.33".

**On screen**

```output
rounded each line: [2.67, 0.67, 1.67] sum 5.01
largest remainder: [266, 67, 167] sum 500
```

**QR q08-03** appears at [V8.3b], 8 seconds. Caption: "q08-03 · Spreading a discount".

> This comes up in places that don't look like splitting at all. Say you buy a book, a mug and a lamp, and you've got a coupon for five dollars off. The shop needs to know how much of the discount goes with each thing, because you might bring one of them back.
>
> The obvious way is to split up the five dollars by price, and round each part. That gives you two sixty-seven for the book, sixty-seven cents for the mug, and one sixty-seven for the lamp. Add those up, and it's five dollars and one cent. This time we've given away a cent too many.
>
> So we do it the other way. Round everything down, and hand out what's left. The book gets two sixty-six, the other two stay the same, and it's exactly five dollars.
>
> And if you return the mug, the shop knows what you actually paid for it. The mug was five dollars. Take off its sixty-seven cents of the discount, and your refund is four thirty-three.

### 8.4 More money, smaller share · ≈ 1:21

**Visual.** [V8.4a] Three circles, "A", "B" and "C", with labels "1 share", "3 shares", "3 shares".
[V8.4b] Three pennies in a pot: one goes to each. The q08-05 line for 3¢ prints. [V8.4c] Back to
the pot, with one more penny dropped in. Two go to B and two go to C. A's place stays empty and
flashes `RED`. Hold in silence for a second. The 4¢ line prints. [V8.4d] Each person's exact
share as a bar with the sliver that rounding takes off: with 3¢, A's sliver is the biggest; with
4¢, B's and C's are bigger. [V8.4e] A plain outline of Alabama with "299 seats in the House: 8"
and "300 seats: 7".

**On screen**

```output
3¢ -> [1, 1, 1]
4¢ -> [0, 2, 2]  <- someone got less from a bigger pot
```

**QR q08-05** appears at [V8.4c], 8 seconds. Caption: "q08-05 · Challenge: the Alabama paradox".

> Now for the strange part. Three people are splitting a very small pot of money, and it isn't an even split. The second and third people each get three times as much as the first.
>
> With three cents in the pot, everybody ends up with one cent. Now put one more cent in, so there are four. The first person gets <break time="0.6s" /> nothing. There's more money to share, and their share went down.
>
> Here's how it happens. With three cents, the first person's fair share is less than half a cent, so it gets rounded down to nothing. The other two get one cent each. That leaves one cent over, and it goes to the first person, because they lost the most. With four cents, the other two should be getting nearly two cents each, and they've been rounded down to one. Now they've lost the most, so both of the leftover cents go to them.
>
> This has come up with something bigger than pennies. After the census of 1880, the United States was using a method like this to share out seats in Congress. Somebody working on the numbers noticed that if the House got one more seat, Alabama would lose one. It's been called the Alabama paradox ever since.
>
> The method is still a good one. But it's a reminder that who gets the extra cent is a choice. So make it on purpose, and write it down.

### 8.5 Recap and challenge · ≈ 0:28

**Visual.** [V8.5a] The three bars from 8.2 replay the two steps, with their labels: "1. Round
everyone down", "2. Hand out the leftovers". Under them: "The parts add up to the whole."
[V8.5b] The q08-05 output returns, with `[1, 3, 3]` from the code outlined in `YELLOW`. [V8.5c]
QR wall: q08-01 to q08-05 for 10 seconds. **QR q08-04** is on the wall only. Caption: "q08-04 ·
Twelve payments". [V8.5d] Teaser: a card with three empty boxes; the first ticks itself.

**On screen**

```python
WEIGHTS = [1, 3, 3]
```

> When you split money, the parts have to add up to the whole. Round everybody down, then hand out the leftover cents one at a time. And decide ahead of time who's first in line.
>
> Scan the code in the corner if you'd like to play with that strange case, where a bigger pot gives somebody less. Change the shares, and see if you can find another one.
>
> Next time, we'll put it all together, with three habits that keep money exact.

## Fact check before recording

- 8.4: the largest remainder method was used for the US House in the later 1800s (as the Vinton
  method; Alexander Hamilton had proposed it earlier).
- 8.4: the Alabama paradox: after the 1880 census, the Census Office's chief clerk (C. W.
  Seaton) computed apportionments for House sizes from 275 to 350 and found that Alabama
  would get 8 seats with 299 and 7 with 300. Check the US Census Bureau's apportionment
  history pages.
- 8.4: exact shares: 3¢ gives 3/7, 9/7, 9/7 (A loses the most, 3/7);
  4¢ gives 4/7, 12/7, 12/7 (B and C lose 5/7 each, A 4/7). 12/7 is 1.71, "nearly two cents".
- 8.3: the refund follows the stored line discount; actual refund policies vary by business.
