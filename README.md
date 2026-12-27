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
\frac{\;\dfrac{6}{x}\;}{\;\dfrac{2}{x}\;}
```

Flip the bottom fraction (its reciprocal) and multiply:

```math
=\; \frac{6}{x} \;\times\; \frac{x}{2}
```

Multiply across:

```math
=\; \frac{6 \;\times\; x}{x \;\times\; 2}
```

Cancel the x:

<p align="center"><img src="examples/cancel-x.png" alt="6 times x over x times 2, with both x crossed out" width="260"></p>

```math
=\; \frac{6}{2}
```

```math
=\; 3
```

## The rules

1. **Never squash.** Every fraction is stacked and every expression gets its own line.
2. **Use ×** for multiplication, with space around it.
3. **One move per line,** with a short note saying what is about to happen.
4. **Cross out what cancels,** then show what is left.
5. **Fraction over a fraction:** show it stacked first, then explain the reciprocal.
6. **Powers and roots:** show the exponents being added or subtracted, and turn roots into powers.
7. **Derivatives:** use prime notation, and name the pieces before differentiating.

When a problem needs a proper explanation, Claude also states a plan, explains why each step works, draws an accurate graph if it helps, checks the answer, and asks if you want more detail.

## Worked example

[A limit that needs ln and L'Hôpital's Rule](examples/limit-with-ln.md), solved using these rules.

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
