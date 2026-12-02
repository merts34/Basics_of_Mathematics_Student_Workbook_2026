# Problem 10. Complete Function Analysis

## 1. Problem Statement

Perform a complete analysis of

```math
f(x)=\frac{x}{x^2+1}.
```

Include the domain, symmetry, zeros, limits, monotonicity, extrema, and convexity. Finally, produce a sketch based only on this information.

**What we are looking for:** a full analysis and a sketch.

## 2. Theoretical Background and Concepts

- Odd function: $`f(-x)=-f(x)`$ (graph symmetric about the origin).
- Monotonicity from $`f'`$, convexity from $`f''`$, asymptotes from limits.

## 3. Detailed Step-by-Step Solution

### Step 1 – Domain and symmetry

$`x^2+1>0`$ for all $`x`$ → $`D_f=\mathbb R`$. $`f(-x)=\frac{-x}{x^2+1}=-f(x)`$ → **odd**.

<sub>Explanation: the denominator is never zero, so the function exists everywhere; changing x to −x only flips the sign.</sub>

### Step 2 – Zeros and sign

$`f(x)=0\iff x=0`$. Sign of $`f`$ = sign of $`x`$.

<sub>Explanation: the denominator is positive, so f is positive for positive x and negative for negative x.</sub>

### Step 3 – Limits

```math
\lim_{x\to\pm\infty}\frac{x}{x^2+1}=0\quad\Rightarrow\quad y=0\ \text{horizontal asymptote}.
```

No vertical asymptotes.

<sub>Explanation: the denominator has a higher degree, so the fraction tends to 0 at both ends.</sub>

### Step 4 – Monotonicity and extrema

```math
f'(x)=\frac{(x^2+1)-x\cdot2x}{(x^2+1)^2}=\frac{1-x^2}{(x^2+1)^2}.
```

$`f'>0`$ for $`\lvert x\rvert<1`$, $`f'<0`$ for $`\lvert x\rvert>1`$:

- decreasing on $`(-\infty,-1]`$, increasing on $`[-1,1]`$, decreasing on $`[1,\infty)`$;
- **minimum** $`f(-1)=-\frac12`$, **maximum** $`f(1)=\frac12`$ (both global).

<sub>Explanation: the sign of the derivative is the sign of 1 − x²: positive between −1 and 1, negative outside. So the graph has a valley at −1 and a peak at 1.</sub>

### Step 5 – Convexity

```math
f''(x)=\frac{2x(x^2-3)}{(x^2+1)^3}.
```

| Interval | $`(-\infty,-\sqrt3)`$ | $`(-\sqrt3,0)`$ | $`(0,\sqrt3)`$ | $`(\sqrt3,\infty)`$ |
|---|---|---|---|---|
| $`f''`$ | $`-`$ | $`+`$ | $`-`$ | $`+`$ |
| shape | concave | convex | concave | convex |

Inflection points: $`x=0,\ \pm\sqrt3`$, i.e. $`(0,0)`$ and $`\left(\pm\sqrt3,\pm\frac{\sqrt3}{4}\right)\approx(\pm1.73,\pm0.43)`$.

<sub>Explanation: the sign of the second derivative depends on x and on x² − 3; the curvature changes three times, at 0 and at ±√3.</sub>

### Step 6 – Sketch

```
   y
  1/2 +              .*.  max (1, 1/2)
      |            .'   '.  i (√3, 0.43)
      |          .'        '-.___
 -----+--------o-----------------'''---- x    y = 0 asymptote
 __.--'      .'(0,0) inflection
  i '.     .'
       '.*'  min (-1, -1/2)
```

<sub>Explanation: the graph starts near the x-axis on the left, dips to −½ at x = −1, rises through the origin to ½ at x = 1, and then slowly returns to the x-axis.</sub>

### Final Answer

$`D_f=\mathbb R`$, odd, zero at $`0`$, horizontal asymptote $`y=0`$; decreasing on $`(-\infty,-1]`$ and $`[1,\infty)`$, increasing on $`[-1,1]`$; global minimum $`f(-1)=-\frac12`$, global maximum $`f(1)=\frac12`$; concave on $`(-\infty,-\sqrt3)`$ and $`(0,\sqrt3)`$, convex on $`(-\sqrt3,0)`$ and $`(\sqrt3,\infty)`$; inflection points at $`x=0,\pm\sqrt3`$.

## 4. Verification and Consistency Checks

- **Bound:** $`\frac{x}{x^2+1}\le\frac12\iff x^2-2x+1\ge0\iff(x-1)^2\ge0`$ ✔ — confirms the global maximum $`\frac12`$.
- **Values:** $`f(2)=0.4`$, $`f(\sqrt3)=\frac{\sqrt3}{4}\approx0.433`$, $`f(10)\approx0.099`$ — decreasing to $`0`$ after $`x=1`$. ✔
