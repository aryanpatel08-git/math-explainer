# The area between two curves

**Problem:** find the area between these two curves.

```math
\rule[-1.4em]{0pt}{3.6em} y \enspace=\enspace x^{2} ~-~ 1
```

```math
\rule[-1.4em]{0pt}{3.6em} y \enspace=\enspace 2x^{2} ~-~ 2
```

**Plan:** find where the curves meet, see which one is on top, then integrate top minus bottom.

<p align="center"><img src="area-between-curves.png" alt="Two parabolas meeting at x = -1 and x = 1, with the area between them shaded purple" width="520"></p>

The purple shaded area on the graph is what we're trying to calculate.

- **Blue curve:** the top edge of the purple area.
- **Orange curve:** the bottom edge.
- **Black dots:** where the two curves meet, so that's where the area starts and stops.

---

## Step 1: Find where they meet

Set them equal.

```math
\rule[-1.4em]{0pt}{3.6em} x^{2} ~-~ 1 \enspace=\enspace 2x^{2} ~-~ 2
```

Subtract x² from both sides.

```math
\rule[-1.4em]{0pt}{3.6em} -1 \enspace=\enspace x^{2} ~-~ 2
```

Add 2 to both sides.

```math
\rule[-1.4em]{0pt}{3.6em} 1 \enspace=\enspace x^{2}
```

Take the square root. There are two answers, one negative and one positive.

```math
\rule[-1.4em]{0pt}{3.6em} x \enspace=\enspace -1 \enspace\text{ and }\enspace x \enspace=\enspace 1
```

---

## Step 2: Find which curve is on top

Test any x between those two. Zero is easiest.

```math
\rule[-1.4em]{0pt}{3.6em} \text{blue curve:}\enspace 0^{2} ~-~ 1 \enspace=\enspace -1
```

```math
\rule[-1.4em]{0pt}{3.6em} \text{orange curve:}\enspace 2 \enspace\times\enspace 0^{2} ~-~ 2 \enspace=\enspace -2
```

The blue curve is higher, so it's the top.

---

## Step 3: Set up top minus bottom

Brackets go around the bottom curve, because the minus applies to all of it.

```math
\rule[-1.8em]{0pt}{4.4em} \int_{-1}^{1} \left[\left(x^{2} ~-~ 1\right) ~-~ \left(2x^{2} ~-~ 2\right)\right] ~dx
```

Remove the brackets. Both signs in the second one flip.

```math
\rule[-1.8em]{0pt}{4.4em} =\enspace \int_{-1}^{1} \left[x^{2} ~-~ 1 ~-~ 2x^{2} ~+~ 2\right] ~dx
```

Combine like terms.

```math
\rule[-1.8em]{0pt}{4.4em} =\enspace \int_{-1}^{1} \left[1 ~-~ x^{2}\right] ~dx
```

---

## Step 4: Integrate

Add 1 to each power, then divide by the new power.

```math
\rule[-1.8em]{0pt}{4.4em} =\enspace \left[x ~-~ \frac{x^{3}}{3}\right]_{-1}^{1}
```

---

## Step 5: Plug in the top number, 1

```math
\rule[-1.4em]{0pt}{3.6em} 1 ~-~ \frac{1}{3}
```

Write the 1 as thirds.

```math
\rule[-1.4em]{0pt}{3.6em} =\enspace \frac{3}{3} ~-~ \frac{1}{3}
```

```math
\rule[-1.4em]{0pt}{3.6em} =\enspace \frac{2}{3}
```

---

## Step 6: Plug in the bottom number, −1

```math
\rule[-1.4em]{0pt}{3.6em} \left(-1\right) ~-~ \frac{\left(-1\right)^{3}}{3}
```

Cubing a negative keeps it negative.

```math
\rule[-1.4em]{0pt}{3.6em} =\enspace -1 ~-~ \frac{-1}{3}
```

Subtracting a negative is adding. Write the 1 as thirds too.

```math
\rule[-1.4em]{0pt}{3.6em} =\enspace -\frac{3}{3} ~+~ \frac{1}{3}
```

```math
\rule[-1.4em]{0pt}{3.6em} =\enspace -\frac{2}{3}
```

---

## Step 7: Subtract the second result from the first

```math
\rule[-1.4em]{0pt}{3.6em} \frac{2}{3} ~-~ \left(-\frac{2}{3}\right)
```

Subtracting a negative is adding.

```math
\rule[-1.4em]{0pt}{3.6em} =\enspace \frac{2}{3} ~+~ \frac{2}{3}
```

---

## Answer

```math
\rule[-1.4em]{0pt}{3.6em} \text{Area} \enspace=\enspace \frac{4}{3}
```

Does Step 3 make sense, where the signs flip? That's the easiest place to make a mistake.
