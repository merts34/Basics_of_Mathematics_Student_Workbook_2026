# Problem 11. A Parameter and the Number of Extrema

## 1. Problem Statement

For

```math
f_a(x)=x^3-3ax
```

depending on $`a`$, determine the number of critical points and their character. Separate the parameter cases and justify why the structure of the graph changes.

**What we are looking for:** the number and type of critical points for each value of $`a`$, and the explanation of the change in shape.

## 2. Theoretical Background and Concepts

- Critical points: solutions of $`f_a'(x)=0`$.
- Character from the sign change of $`f_a'`$ (first-derivative test).
- A quadratic equation $`x^2=a`$ has 2, 1 or 0 real solutions depending on the sign of $`a`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Derivative

```math
f_a'(x)=3x^2-3a=3(x^2-a).
```

<sub>Explanation: the derivative is a parabola shifted down by 3a; its zeros depend on the sign of a.</sub>

### Step 2 – Case $`a>0`$: two critical points

$`x^2=a\Rightarrow x=\pm\sqrt a`$. Sign of $`f_a'`$: $`+`$ for $`x<-\sqrt a`$, $`-`$ between, $`+`$ for $`x>\sqrt a`$.

- $`x=-\sqrt a`$: **local maximum**, $`f_a(-\sqrt a)=-a\sqrt a+3a\sqrt a=2a^{3/2}`$;
- $`x=\sqrt a`$: **local minimum**, $`f_a(\sqrt a)=-2a^{3/2}`$.

<sub>Explanation: for positive a the derivative has two zeros; the graph goes up, down, up, so there is a peak and a valley.</sub>

### Step 3 – Case $`a=0`$: one critical point, no extremum

$`f_0(x)=x^3`$, $`f_0'(x)=3x^2\ge0`$, zero only at $`x=0`$. The sign does **not** change ($`+`$ on both sides), so $`x=0`$ is **not an extremum** — it is a horizontal inflection point. $`f_0`$ is increasing on $`\mathbb R`$.

<sub>Explanation: the derivative touches zero at 0 but stays non-negative, so the graph only flattens for a moment and keeps rising.</sub>

### Step 4 – Case $`a<0`$: no critical points

$`x^2=a<0`$ has no real solutions; $`f_a'(x)=3(x^2+\lvert a\rvert)>0`$ for all $`x`$. $`f_a`$ is **strictly increasing**, with no extrema.

<sub>Explanation: for negative a the derivative is always positive, so the graph rises everywhere without any turning point.</sub>

### Step 5 – Why the structure changes

The term $`-3ax`$ adds a straight line to $`x^3`$. For $`a>0`$ this line has negative slope $`-3a`$, strong enough near $`0`$ to beat the flat part of $`x^3`$ (whose slope $`3x^2`$ is small near $`0`$) — the graph gets a "hump" and a "dip". As $`a\downarrow0`$ the hump and dip merge ($`\pm\sqrt a\to0`$), and for $`a\le0`$ the added line only makes the graph steeper, so no turning points remain. The critical value $`a=0`$ separates the two shapes.

<sub>Explanation: for positive a the downward-sloping line creates a local wave in the middle; as a shrinks to 0 the wave flattens out and disappears, and for negative a the curve just rises.</sub>

### Final Answer

| Parameter | Critical points | Character |
|---|---|---|
| $`a>0`$ | $`x=\pm\sqrt a`$ | max at $`-\sqrt a`$ (value $`2a^{3/2}`$), min at $`\sqrt a`$ (value $`-2a^{3/2}`$) |
| $`a=0`$ | $`x=0`$ | no extremum (horizontal inflection) |
| $`a<0`$ | none | strictly increasing |

## 4. Verification and Consistency Checks

- **$`a=1`$:** $`f_1=x^3-3x`$, max $`f(-1)=2`$, min $`f(1)=-2`$ — matches $`\pm2a^{3/2}`$ (and Problem 15). ✔
- **$`a=-1`$:** $`f'=3x^2+3>0`$ — no extrema. ✔
- **Second derivative:** $`f_a''(\pm\sqrt a)=\pm6\sqrt a`$, negative at $`-\sqrt a`$ (max), positive at $`\sqrt a`$ (min). ✔
