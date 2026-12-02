# Problem 4. A Function with Two Vertical Asymptotes

## 1. Problem Statement

Analyze

```math
f(x)=\frac1{x^2-1}.
```

Determine the domain, asymptotes, sign, and monotonicity on the intervals of the domain. Explain why each interval must be analyzed separately.

**What we are looking for:** domain, asymptotes, sign, monotonicity, and the reason for a separate analysis on each interval.

## 2. Theoretical Background and Concepts

- Vertical asymptotes at zeros of the denominator; horizontal asymptote from limits at $`\pm\infty`$.
- Monotonicity from the sign of $`f'`$ — valid only on intervals contained in the domain.

## 3. Detailed Step-by-Step Solution

### Step 1 – Domain

$`x^2-1\neq0\Rightarrow D_f=(-\infty,-1)\cup(-1,1)\cup(1,\infty)`$.

<sub>Explanation: the denominator vanishes at x = −1 and x = 1, which splits the line into three intervals.</sub>

### Step 2 – Asymptotes

- **Vertical $`x=-1`$:** $`\lim_{x\to-1^-}f=+\infty`$ (denominator $`\to0^+`$), $`\lim_{x\to-1^+}f=-\infty`$.
- **Vertical $`x=1`$:** $`\lim_{x\to1^-}f=-\infty`$, $`\lim_{x\to1^+}f=+\infty`$.
- **Horizontal $`y=0`$:** $`\lim_{x\to\pm\infty}\frac{1}{x^2-1}=0`$.

<sub>Explanation: near ±1 the denominator is tiny, so the function is huge; its sign depends on the side. Far away the denominator is huge, so the function goes to 0.</sub>

### Step 3 – Sign

| Interval | $`(-\infty,-1)`$ | $`(-1,1)`$ | $`(1,\infty)`$ |
|---|---|---|---|
| $`x^2-1`$ | $`+`$ | $`-`$ | $`+`$ |
| $`f`$ | $`+`$ | $`-`$ | $`+`$ |

<sub>Explanation: x² − 1 is positive outside [−1, 1] and negative inside, and f has the same sign.</sub>

### Step 4 – Monotonicity

```math
f'(x)=-\frac{2x}{(x^2-1)^2}.
```

The denominator is positive, so the sign of $`f'`$ is the sign of $`-2x`$:

| Interval | $`(-\infty,-1)`$ | $`(-1,0)`$ | $`(0,1)`$ | $`(1,\infty)`$ |
|---|---|---|---|---|
| $`f'`$ | $`+`$ | $`+`$ | $`-`$ | $`-`$ |
| $`f`$ | increasing | increasing | decreasing | decreasing |

Local maximum at $`x=0`$: $`f(0)=-1`$.

<sub>Explanation: the derivative is positive for negative x and negative for positive x; in the middle interval this gives a peak at x = 0 with value −1.</sub>

### Step 5 – Why separately on each interval

Monotonicity is defined on an interval of the domain. The asymptotes **break** the graph: for example $`f'>0`$ on both $`(-\infty,-1)`$ and $`(-1,0)`$, but $`f`$ is **not** increasing on their union: $`f(-2)=\frac13>f(-\frac12)=-\frac43`$. Across an asymptote the function jumps (from $`+\infty`$ to $`-\infty`$), so conclusions cannot be carried over from one interval to another.

<sub>Explanation: the graph consists of three separate pieces. Saying "increasing" across a break would be wrong, because the function jumps from very large to very negative values there.</sub>

### Final Answer

- $`D_f=\mathbb R\setminus\{-1,1\}`$; vertical asymptotes $`x=\pm1`$, horizontal asymptote $`y=0`$.
- $`f>0`$ for $`\lvert x\rvert>1`$, $`f<0`$ for $`\lvert x\rvert<1`$.
- Increasing on $`(-\infty,-1)`$ and $`(-1,0]`$; decreasing on $`[0,1)`$ and $`(1,\infty)`$; local maximum $`f(0)=-1`$.

## 4. Verification and Consistency Checks

- **Symmetry:** $`f(-x)=f(x)`$ (even), so the behavior on the right mirrors the left, matching the table. ✔
- **Values:** $`f(\pm\tfrac12)=-\tfrac43<-1=f(0)`$ — consistent with a maximum at $`0`$ within $`(-1,1)`$. ✔
