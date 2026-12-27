# A limit that needs ln and L'Hôpital's Rule

**Problem:** find

```math
\rule[-1.4em]{0pt}{3.6em} \lim_{x \to \infty} \left(1+\frac{4}{x}\right)^{2x}
```

**Plan:** the power is in the way, so use ln to bring it down. Find the limit of that, then undo the ln at the end.

## Step 1: See why it's hard

As x gets huge, the inside gets close to 1 and the power gets huge. A base near 1 pulls the answer toward 1, but a huge power pushes it up. We can't tell who wins just by looking.

---

## Step 2: Name it y and take ln of both sides

```math
\rule[-1.4em]{0pt}{3.6em} y \enspace=\enspace \left(1+\frac{4}{x}\right)^{2x}
```

```math
\rule[-1.4em]{0pt}{3.6em} \ln y \enspace=\enspace \ln\left[\left(1+\frac{4}{x}\right)^{2x}\right]
```

**Why ln?** It lets a power come down to the front:

```math
\rule[-1.4em]{0pt}{3.6em} \ln y \enspace=\enspace 2x \enspace\times\enspace \ln\left(1+\frac{4}{x}\right)
```

---

## Step 3: Turn the multiplication into a fraction

Now the first piece goes to infinity and the second goes to ln(1), which is 0. L'Hôpital's Rule only works on fractions, so we need to make one.

Multiplying by x is the same as dividing by its reciprocal:

```math
\rule[-1.4em]{0pt}{3.6em} \ln y \enspace=\enspace \frac{\;2 \enspace\times\enspace \ln\left(1+\dfrac{4}{x}\right)\;}{\;\dfrac{1}{x}\;}
```

The top and the bottom both go to 0 now, so L'Hôpital's Rule is allowed. We differentiate the top and the bottom **separately**.

---

## Step 4: Differentiate the top

Name the pieces:

```math
\rule[-1.4em]{0pt}{3.6em} \text{outside} \enspace=\enspace 2 \enspace\times\enspace \ln\left(\;\;\right)
```

```math
\rule[-1.4em]{0pt}{3.6em} \text{inside} \enspace=\enspace 1+\frac{4}{x}
```

The derivative of ln is 1 over whatever is inside, so the outside gives:

```math
\rule[-1.4em]{0pt}{3.6em} \frac{2}{\;1+\dfrac{4}{x}\;}
```

For the inside, write it as a power first, then bring the power down:

```math
\rule[-1.4em]{0pt}{3.6em} 1+4x^{-1} \enspace\longrightarrow\enspace -4x^{-2} \enspace=\enspace \frac{-4}{x^{2}}
```

Multiply the two results:

```math
\rule[-1.4em]{0pt}{3.6em} \text{top}' \enspace=\enspace \frac{2}{\;1+\dfrac{4}{x}\;} \enspace\times\enspace \frac{-4}{x^{2}}
```

---

## Step 5: Differentiate the bottom

```math
\rule[-1.4em]{0pt}{3.6em} x^{-1} \enspace\longrightarrow\enspace -x^{-2} \enspace=\enspace \frac{-1}{x^{2}}
```

---

## Step 6: Put the new top over the new bottom

```math
\rule[-1.4em]{0pt}{3.6em} \frac{\;\dfrac{2}{\;1+\dfrac{4}{x}\;} \enspace\times\enspace \dfrac{-4}{x^{2}}\;}{\;\dfrac{-1}{x^{2}}\;}
```

The reciprocal of the bottom fraction is:

```math
\rule[-1.4em]{0pt}{3.6em} \frac{-1}{x^{2}} \enspace\longrightarrow\enspace \frac{x^{2}}{-1}
```

The top stays the same. Multiply it by that reciprocal:

```math
\rule[-1.4em]{0pt}{3.6em} =\enspace \frac{2}{\;1+\dfrac{4}{x}\;} \enspace\times\enspace \frac{-4}{x^{2}} \enspace\times\enspace \frac{x^{2}}{-1}
```

Cancel:

<p align="center"><img src="cancel-x-squared.png" alt="The same expression with both x squared terms crossed out" width="520"></p>

Negative 4 divided by negative 1 is positive 4:

```math
\rule[-1.4em]{0pt}{3.6em} =\enspace \frac{2}{\;1+\dfrac{4}{x}\;} \enspace\times\enspace 4
```

```math
\rule[-1.4em]{0pt}{3.6em} =\enspace \frac{8}{\;1+\dfrac{4}{x}\;}
```

---

## Step 7: Let x go to infinity

The small fraction on the bottom goes to 0:

```math
\rule[-1.4em]{0pt}{3.6em} \frac{8}{\;1+0\;} \enspace=\enspace 8
```

---

## Step 8: Undo the ln

That 8 is where **ln y** goes, not where y goes. To undo ln, make it a power of e:

```math
\rule[-1.4em]{0pt}{3.6em} \ln y \enspace\to\enspace 8
```

```math
\rule[-1.4em]{0pt}{3.6em} y \enspace\to\enspace e^{8}
```

---

## Answer

```math
\rule[-1.4em]{0pt}{3.6em} \lim_{x \to \infty} \left(1+\frac{4}{x}\right)^{2x} \enspace=\enspace e^{8}
```

---

## Check it with a picture

![The function climbing toward e to the 8](limit-graph.png)

The blue curve is the function and the dashed line is the answer, about 2,981. The curve keeps getting closer to the line as x grows.

| x | height of the function |
|---|---|
| 10 | 836.7 |
| 100 | 2,550.7 |
| 1,000 | 2,933.8 |
| 100,000 | 2,980.5 |

Does Step 3 make sense, where the multiplication becomes a fraction? That's the easiest place to get lost.
