# math-explainer

A Claude skill that makes Claude write and explain math the way you would on a whiteboard: spaced out, one move at a time, with every step explained.

I made it because Claude's math was often too compacted to follow, especially fractions and multiplication.

## Before and after

**Before:** everything squashed onto one line.

```
6/x ÷ 2/x = 6x/2x = 3
```

**After:** stacked, one move per line.

```math
\rule[-1.4em]{0pt}{3.6em} \frac{\;\dfrac{6}{x}\;}{\;\dfrac{2}{x}\;}
```

Flip the bottom fraction (its reciprocal) and multiply:

```math
\rule[-1.4em]{0pt}{3.6em} =\enspace \frac{6}{x} \enspace\times\enspace \frac{x}{2}
```

Multiply across:

```math
\rule[-1.4em]{0pt}{3.6em} =\enspace \frac{6 \enspace\times\enspace x}{x \enspace\times\enspace 2}
```

Cancel the x:

<p align="center"><img src="examples/cancel-x.png" alt="6 times x over x times 2, with both x crossed out" width="260"></p>

```math
\rule[-1.4em]{0pt}{3.6em} =\enspace \frac{6}{2}
```

```math
\rule[-1.4em]{0pt}{3.6em} =\enspace 3
```

## The rules

1. **Give everything room.** Clear space between words and math, around every symbol, and between steps.
2. **Never squash.** Every fraction is stacked and every expression gets its own line.
3. **Use ×** for multiplication, with space around it.
4. **One move per line,** with a short note saying what is about to happen.
5. **Cross out what cancels,** then show what is left.
6. **Fraction over a fraction:** show it stacked first, then explain the reciprocal.
7. **Powers and roots:** show the exponents being added or subtracted, and turn roots into powers.
8. **Derivatives:** use prime notation, and name the pieces before differentiating.
9. **Integrals:** simplify first, then plug in the top and bottom numbers as separate steps.
10. **Minus signs:** put brackets around what is being subtracted, and say which signs flip.
11. **Graphs:** plus-shaped axes with evenly spaced numbers, purple shading, nothing overlapping, no extra labels, and a short note on what the colours mean.

When a problem needs a proper explanation, Claude also states a plan, explains why each step works, draws an accurate graph if it helps, checks the answer, and asks if you want more detail.

## Worked examples

- [A limit that needs ln and L'Hôpital's Rule](examples/limit-with-ln.md)
- [The area between two curves](examples/area-between-curves.md)

<p align="center"><img src="examples/area-between-curves.png" alt="Two parabolas on plus-shaped axes with the area between them shaded purple" width="420"></p>

## Install

**Claude Code**

```bash
git clone https://github.com/aryanpatel08-git/math-explainer.git ~/.claude/skills/math-explainer
```

**Claude app:** put `SKILL.md` in a folder named `math-explainer`, zip the folder, and upload it where you manage your skills.

Then ask a math question as usual.

## Files

- `SKILL.md`: the skill itself
- `examples/`: problems solved with the skill
