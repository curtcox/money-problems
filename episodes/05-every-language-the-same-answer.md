# Episode 5 · Every language, the same answer

| | |
|---|---|
| Part | The problem |
| Target length | about 4 min (estimate; set final timing from the narration audio) |
| Builds on | Stands alone; episode 1 says why one tenth can't be stored |
| Ideas | 1. Languages agree because the chip does the adding, and the chips follow one standard. 2. What's on the screen can hide the error. 3. There's a decimal kind of number for money, but you have to ask for it. |
| QR codes | q05-01, q05-02, q05-05 in the video; q05-03, q05-04 on the QR wall |

## Learning goals

By the end, the viewer can:

- explain why so many programming languages give the same wrong answer to `0.1 + 0.2`;
- explain why a number can look right on the screen and still be slightly off;
- name the kind of number to use for money instead, and say why it isn't the default.

## Script

### 5.1 Is it just Python? · ≈ 0:43

**Visual.** [V5.1a] The Python line `0.1 + 0.2` and its answer. [V5.1b] A grid of eight small
code panels, one per language, each labelled with the language's name in plain text (no logos):
JavaScript, Java, Go, Rust, Ruby, Swift, SQLite, C. The first seven run, and every
`0.30000000000000004` lights up `RED` at the same moment. The C panel stays dark until 5.3.

**On screen**

```javascript
console.log(0.1 + 0.2);
console.log(0.1 + 0.2 === 0.3);
```

```text
0.30000000000000004
false
```

```java
System.out.println(0.1 + 0.2);
System.out.println(0.1 + 0.2 == 0.3);
```

```text
0.30000000000000004
false
```

```go
a, b := 0.1, 0.2
fmt.Println(a + b)
fmt.Println(a+b == 0.3)
```

```rust
let x: f64 = 0.1 + 0.2;
println!("{}", x);
println!("{}", x == 0.3);
```

```ruby
puts 0.1 + 0.2
puts 0.1 + 0.2 == 0.3
```

```swift
let x = 0.1 + 0.2
print(x)
print(x == 0.3)
```

```text
0.30000000000000004
false
```

(Go, Rust, Ruby and Swift each print the two lines above.)

```sql
SELECT 0.1 + 0.2;
SELECT 0.1 + 0.2 = 0.3;
```

```text
0.30000000000000004
0
```

> If you ask Python to add zero point one and zero point two, it says zero point three, then fifteen zeros, then a four. That's a strange answer, so maybe we should just use a different programming language.
>
> Let's try some. JavaScript gives the same answer. So does Java. So do Go, Rust, Ruby and Swift. Even SQLite, a small database that's built into a lot of phones, gives the same answer, right down to the four on the end.
>
> Those were made by different people, over several decades. It would be odd if they'd all made the same mistake. So let's find out why they agree. Then we'll look at why you don't always see the problem, and what you can use for money instead.

### 5.2 The chip does the adding · ≈ 0:57

**Visual.** [V5.2a] Eight language names in a row. Each passes "0.1 + 0.2" down to one shared
chip, and the same answer comes back up to all of them. [V5.2b] A simple timeline: before 1985,
several plain boxes with differently shaped slots; after 1985, one shape. [V5.2c] The q05-01
console prints the last two rows. They line up one above the other; the matching digits fade
to `GREY` and the final `4` and `3` glow `RED`.

**On screen**

```output
0.1 + 0.2  3fd3333333333334
      0.3  3fd3333333333333
```

**QR q05-01** appears at [V5.2c], 8 seconds. Caption: "q05-01 · Same bits everywhere".

> They agree because the language isn't really doing the adding. It hands the two numbers to the chip inside the computer, and the chip adds them.
>
> There was a time when that didn't guarantee much. Computer makers each had their own way of storing numbers with a decimal point, and the same program could give you different answers on different machines. So in 1985, engineers agreed on a standard, and these days it's built into practically every computer and phone.
>
> Numbers stored that way are called floating-point numbers, or floats. They're made of halves, quarters, eighths and so on, and you can't make exactly one tenth out of those. So the chip stores the closest number it can.
>
> Here's what's really in memory for our sum, and for zero point three. You don't need to be able to read it. Just look at the end. They match until the very last symbol. Everything on our list stores these same two numbers, so they all give you the same answer.

### 5.3 Why it sometimes looks fine · ≈ 0:43

**Visual.** [V5.3a] The C panel lights up and prints `0.300000`, in `GREEN`, with a `YELLOW`
question mark. [V5.3b] Its second line prints, with the `4` in `RED`. [V5.3c] A single dot,
labelled "the stored number", with three signs held up in front of it in turn: "6 decimals",
"15 digits", "17 digits", each showing its q05-02 output. The dot doesn't move. [V5.3d] The
last q05-02 line prints: `False`, in `RED`.

**On screen**

```c
double x = 0.1 + 0.2;
printf("%f\n", x);
printf("%.17g\n", x);
printf("%d\n", x == 0.3);
```

```text
0.300000
0.30000000000000004
0
```

```output
6 decimals    (C printf %f):              0.300000
15 digits     (spreadsheet display):      0.3
17 digits     (C printf %.17g):           0.30000000000000004
is it 0.3?                                False
```

**QR q05-02** appears at [V5.3c], 8 seconds. Caption: "q05-02 · One value, four costumes".

> We left one language out. C is one of the oldest here, and it prints zero point three, followed by zeros. So did C get it right?
>
> No. It has the same number as everyone else. It's just showing you fewer digits. Ask it for seventeen, and there's the four.
>
> Spreadsheets do this too. They usually show you fifteen digits at most, and with fifteen digits, this looks like zero point three. But the number that's stored hasn't changed. However we choose to print it, when we ask Python whether it's equal to zero point three, the answer is still no.
>
> So if you're ever hunting for a missing cent, remember that the screen is only showing you part of the number. Ask for all the digits.

### 5.4 The kind you have to ask for · ≈ 0:52

**Visual.** [V5.4a] A dime slides into a slot marked "decimal" and fits exactly. The q05-05
`Decimal` line prints `0.3 True` in `GREEN`. [V5.4b] A thermometer and a ruler, labelled
"measuring". The reading wobbles in its last digit and nobody minds. [V5.4c] Beside them, a
small stack of dimes, labelled "counting": 1, 2, 3.

**On screen**

```python
print("Decimal:  ", Decimal("0.1") + Decimal("0.2"),
      Decimal("0.1") + Decimal("0.2") == Decimal("0.3"))
```

```output
Decimal:   0.3 True
```

> So what should you use for money? Many languages have another kind of number, usually called a decimal, and for most of the others you can add one. It works in tenths and hundredths, the same way we do on paper, so ten cents is stored as exactly ten cents. Add ten cents and twenty cents, and you get thirty cents. And this time, Python agrees that it's equal.
>
> So why isn't that what you get normally? Because floats were built for science and engineering. If you're measuring the temperature, your thermometer isn't perfect anyway, so nobody cares about an error in the sixteenth digit. What you want is speed, and floats are very fast, because the chip handles them directly.
>
> Money isn't like that. You either have ten cents or you don't. <break time="0.4s" /> So for money, you want the decimal kind, and in most languages you have to ask for it.

### 5.5 Recap and challenge · ≈ 0:44

**Visual.** [V5.5a] Three lines appear, one at a time: "Same chip, same answer", "The screen can
hide it", "For money, ask for decimal". [V5.5b] The q05-05 output, all three lines, with a
`YELLOW` outline around the quotation marks in `Decimal("0.1")`. [V5.5c] QR wall: q05-01 to
q05-05 for 10 seconds. **QR q05-03** and **QR q05-04** are on the wall only. Captions: "q05-03 ·
JavaScript's integer ceiling", "q05-04 · What float really is". [V5.5d] Teaser: a price tag,
"$2.675", with an arrow up to "2.68" and an arrow down to "2.67".

**On screen**

```output
floats:    0.30000000000000004 False
Decimal:   0.3 True
```

**QR q05-05** appears at [V5.5b], 10 seconds. Caption: "q05-05 · Challenge: decimal arithmetic".

> It isn't a Python problem, then. Nearly every language gives you the same answer, because the chip does the adding, and the chips all work the same way. Sometimes the screen hides it. And if you're working with money, there's a decimal kind of number that gets it right.
>
> If you scan the code in the corner, you can add ten cents and twenty cents both ways. Notice that the decimals have quotation marks around the numbers. Take the quotes off, and see what happens. It's an easy mistake to make, and we'll come back to it at the end of the series.
>
> Next time: if something costs two dollars, sixty-seven and a half cents, do you round that up or down? There's more than one right answer.

## Fact check before recording

- 5.1, 5.3: every non-Python sample was run on 12 November 2026 with exactly the
  code shown (complete programs wrap it in `main` etc.), and the outputs are what they
  printed. Toolchains: Node v26.13.1; OpenJDK 27.0.1; Apple clang 21.0.0; Go 1.27.4;
  rustc 1.94.0; Ruby 4.0.9; Apple Swift 6.4.2; SQLite 3.54.0. Re-run if newer versions
  are used for screen recordings.
- 5.1: Go adds the literals `0.1 + 0.2` exactly at compile time and prints 0.3, so the sample has
  to use variables, as shown. Older SQLite versions round the printed result to 0.3.
- 5.1: "built into a lot of phones": SQLite's own site says it ships in every Android and iOS
  device; keep the wording general.
- 5.2: IEEE 754 published 1985; earlier machines (IBM System/360, DEC VAX, Cray) used their own
  formats. "Practically every computer and phone": some microcontrollers have only
  single-precision hardware or none. SQLite is a database engine written in C; its floats are
  the same doubles.
- 5.2, 5.5: "nearly every language": exceptions include COBOL (decimal by default) and Groovy,
  whose decimal literals are `BigDecimal`.
- 5.3: "C is one of the oldest here": C (1972) is the oldest of the languages shown.
- 5.3: spreadsheets "usually show fifteen digits at most": Microsoft documents Excel's 15-digit
  limit; other spreadsheet programs vary. Excel's own `=` comparison treats numbers that agree
  to 15 digits as equal, so the narration makes the comparison in Python; keep it that way.
- 5.4: "many languages have" a decimal type: C# `decimal`, Java and Ruby `BigDecimal`, Python
  `decimal`, SQL `DECIMAL`. "For most of the others you can add one": JavaScript, Go and Rust
  have none built in but have third-party libraries; SQLite's `DECIMAL` columns store floats.
  Don't strengthen it to "all" or "most".
