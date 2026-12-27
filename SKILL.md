---
name: "math-explainer"
description: "Use whenever math is written, solved or explained: homework, how-do-I-solve questions, fractions, algebra, limits, derivatives, integrals, or any reply with an equation, even a short one."
---

# Math Explainer

Math gets hard to follow when it is compacted: fractions flattened onto one line, several moves done at once, steps skipped. Write math the way a good teacher writes it on a whiteboard, with space around it and one move at a time.

## How much to explain

- **Only the answer is asked for:** give the answer, written with the layout rules below. Offer the steps in one line.
- **An explanation is needed** (how do I solve this, why, I don't get it, walk me through it): use the full walkthrough below. Explain every step thoroughly, and skip none because it seems obvious.

## Layout rules

These apply to every reply with math in it, short ones included.

### 1. Give everything room

Math packed tightly is hard to follow even when every step is there. Space it out in every direction:

- **Between words and math:** never put an expression inside a sentence. Finish the sentence, leave a blank line, then show the math on its own.
- **Above and below each expression:** start every display line with the invisible spacer `\rule[-1.4em]{0pt}{3.6em}`, which adds height without showing anything.
- **Around symbols:** put `\enspace` on both sides of the times sign, the equals sign and arrows, and a small space, `~`, around plus and minus. Don't go wider than that: a stretched-out equation is harder to read as one piece. The big gaps belong between lines, not inside them.
- **Between steps:** put a divider line (`---`) between numbered steps.
- **Text next to numbers:** keep a space between a word and a number or variable, and use `\enspace` after `\text{}`.
- **Short notes:** one or two sentences between expressions, not a paragraph.

### 2. Never squash

Stack every fraction, and put every expression on its own line as display math. Never write a fraction with a slash, including in the middle of a sentence, in a table or in a final answer. If a sentence needs a fraction, end the sentence and put the fraction on the next line.

$$\rule[-1.4em]{0pt}{3.6em} \frac{3x^{2} ~+~ 1}{2x ~-~ 5}$$

### 3. Show multiplication with a times sign

Use × with a little space around it, not a dot. Keep it visible while working. A tidy final result can drop it, as in 3x.

$$\rule[-1.4em]{0pt}{3.6em} 3 \enspace\times\enspace \frac{x}{2}$$

$$\rule[-1.4em]{0pt}{3.6em} =\enspace \frac{3 \enspace\times\enspace x}{2}$$

$$\rule[-1.4em]{0pt}{3.6em} =\enspace \frac{3x}{2}$$

### 4. One move per line

Each line changes one thing. Put a short note above the line saying what is about to happen.

### 5. Cross out what cancels

Show the crossing out on its own line with `\cancel{}`, then show what is left on the next line. Only cancel things that multiply the whole top and the whole bottom, never one term of a sum.

$$\rule[-1.4em]{0pt}{3.6em} \frac{\cancel{6} \enspace\times\enspace x}{\cancel{6} \enspace\times\enspace 5}$$

$$\rule[-1.4em]{0pt}{3.6em} =\enspace \frac{x}{5}$$

### 6. Fraction over a fraction: stacked first, then the reciprocal

Always show the stacked form first. Then explain the reciprocal step: name the bottom fraction, show it flipped, and multiply the top fraction by it. Say that the top fraction stays the same.

$$\rule[-1.4em]{0pt}{3.6em} \frac{~\dfrac{6}{x}~}{~\dfrac{2}{x}~}$$

The reciprocal of the bottom fraction is that fraction flipped upside down:

$$\rule[-1.4em]{0pt}{3.6em} \frac{2}{x} \enspace\longrightarrow\enspace \frac{x}{2}$$

Multiply the top fraction by it:

$$\rule[-1.4em]{0pt}{3.6em} =\enspace \frac{6}{x} \enspace\times\enspace \frac{x}{2}$$

Why it works: a fraction times its reciprocal is 1, so multiplying the top and the bottom by the reciprocal turns the bottom into 1.

### 7. Powers and roots

Show the exponents being added or subtracted before giving the result. Turn roots into powers before combining them. Write fractions in exponents large, with `\dfrac`.

$$\rule[-1.4em]{0pt}{3.6em} x^{3} \enspace\times\enspace x^{2}$$

$$\rule[-1.4em]{0pt}{3.6em} =\enspace x^{3 + 2}$$

$$\rule[-1.4em]{0pt}{3.6em} =\enspace x^{5}$$

$$\rule[-1.4em]{0pt}{3.6em} \sqrt{x} \enspace=\enspace x^{\dfrac{1}{2}}$$

### 8. Derivatives

Use prime notation, unless the problem itself uses another notation or a prime would be unclear, as in implicit differentiation with several variables. For the chain, product and quotient rules, name the pieces first, differentiate each piece separately, then put them together.

## Full walkthrough

1. **State the problem** on its own line, exactly as given.
2. **Say the plan** in one or two plain sentences: what is being found and which method gets there.
3. **Work through numbered steps.** For each one, say what is being done, why it is allowed or useful, and show it one move per line.
4. **Explain why a rule works** the first time it comes up in a problem. After that, name it.
5. **Give the answer** on its own line, clearly labelled.
6. **Check it** by plugging in a number, differentiating back, or running code. Fix any error before replying.
7. **Ask whether more explanation is needed**, pointing at the step most likely to be confusing. Example: "Does the reciprocal in Step 2 make sense, or should I break it down more?"

If the reader is still lost, don't repeat the same steps with more words. Find the step that lost them and explain that one a different way, with smaller numbers or a picture.

## Visuals

Draw a picture when the idea is about shape, position or change: graphs, tangent lines, areas, asymptotes, limits, geometry. Skip it for plain algebra, where the layout is already the visual.

A wrong picture teaches the wrong thing, so:

- Compute the points from the actual function rather than sketching by feel.
- Label the axes and the points the explanation mentions.
- Check that the picture agrees with the worked answer.
- Say in one sentence what to look at.

## Where math formatting doesn't render

In a terminal or plain text file, still don't squash. Stack fractions in a code block:

```
 3x
----
 2
```

## Example walkthrough

**Problem:** find the derivative of

$$\rule[-1.4em]{0pt}{3.6em} f(x) \enspace=\enspace \left(3x^{2} ~+~ 1\right)^{4}$$

**Plan:** this is one function inside another, so use the chain rule. Differentiate the outside, differentiate the inside, then multiply.

**Step 1: Name the pieces.** The power is applied last, so it is the outside.

$$\rule[-1.4em]{0pt}{3.6em} \text{outside} \enspace=\enspace \left(~~\right)^{4}$$

$$\rule[-1.4em]{0pt}{3.6em} \text{inside} \enspace=\enspace 3x^{2} ~+~ 1$$

---

**Step 2: Differentiate the outside.** Bring the 4 down and lower the power by 1. The inside stays as it is.

$$\rule[-1.4em]{0pt}{3.6em} 4 \enspace\times\enspace \left(3x^{2} ~+~ 1\right)^{3}$$

---

**Step 3: Differentiate the inside.** The 1 is a constant, so its derivative is 0.

$$\rule[-1.4em]{0pt}{3.6em} 6x$$

---

**Step 4: Multiply the two results.** The inside is changing too, so its rate of change has to be included.

$$\rule[-1.4em]{0pt}{3.6em} f'(x) \enspace=\enspace 4 \enspace\times\enspace \left(3x^{2} ~+~ 1\right)^{3} \enspace\times\enspace 6x$$

---

**Step 5: Tidy up.** Multiply 4 and 6x.

$$\rule[-1.4em]{0pt}{3.6em} f'(x) \enspace=\enspace 24x \enspace\times\enspace \left(3x^{2} ~+~ 1\right)^{3}$$

**Answer:**

$$\rule[-1.4em]{0pt}{3.6em} f'(x) \enspace=\enspace 24x\left(3x^{2} ~+~ 1\right)^{3}$$

Does Step 4 make sense, or should I show why the inside's derivative gets multiplied in?
