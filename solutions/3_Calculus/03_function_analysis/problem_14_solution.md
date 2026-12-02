# Problem 14. Reconstructing Information from the Derivative

## 1. Problem Statement

It is known that

```math
f'(x)=(x-1)(x+2).
```

Determine the monotonicity and the locations of the extrema, and sketch a possible qualitative shape of the function. Then, for

```math
g(x)=\frac{x^3}{3}+\frac{x^2}{2}-2x
```

verify that $`g'(x)=(x-1)(x+2)`$, and compare the specific graph with the earlier qualitative sketch.

**What we are looking for:** monotonicity and extrema from $`f'`$ alone, a qualitative sketch, and a comparison with the concrete function $`g`$.

## 2. Theoretical Background and Concepts

- The sign of $`f'`$ determines where $`f`$ increases or decreases; sign changes give extrema.
- $`f'`$ determines $`f`$ only **up to a constant**: all functions $`f=g+C`$ have the same derivative (vertical shifts).

## 3. Detailed Step-by-Step Solution

### Step 1 – Sign chart of $`f'`$

Zeros: $`x=-2`$ and $`x=1`$. $`f'`$ is an upward parabola, so:

| Interval | $`(-\infty,-2)`$ | $`(-2,1)`$ | $`(1,\infty)`$ |
|---|---|---|---|
| test point | $`-3`$: $`(-4)(-1)=4`$ | $`0`$: $`(-1)(2)=-2`$ | $`2`$: $`(1)(4)=4`$ |
| $`f'`$ | $`+`$ | $`-`$ | $`+`$ |
| $`f`$ | increasing | decreasing | increasing |

<sub>Explanation: I test one point in each interval; the derivative is positive outside the zeros and negative between them.</sub>

### Step 2 – Extrema

- $`x=-2`$: $`+\to-`$ → **local maximum**;
- $`x=1`$: $`-\to+`$ → **local minimum**.

The heights are unknown (only the derivative is given).

<sub>Explanation: the function stops rising at −2 (peak) and stops falling at 1 (valley); without more information I only know where, not how high.</sub>

### Step 3 – Qualitative sketch

```
   f
   |    max
   |   .--.
   |  /    \
   | /      \       /
   |/        \     /
   /          '-.-'
  /|  x=-2     min x=1
```

<sub>Explanation: rise, peak at −2, fall, valley at 1, rise again — the shape of a cubic with positive leading coefficient; it can be shifted up or down.</sub>

### Step 4 – Checking $`g`$

```math
g'(x)=x^2+x-2=(x-1)(x+2). \ ✔
```

<sub>Explanation: differentiating each term gives x² + x − 2, which factors exactly into (x − 1)(x + 2).</sub>

### Step 5 – Concrete values of $`g`$

```math
g(-2)=-\tfrac83+2+4=\tfrac{10}{3}\approx3.33\ (\text{max}),\qquad g(1)=\tfrac13+\tfrac12-2=-\tfrac76\approx-1.17\ (\text{min}).
```

Also $`g(0)=0`$, and $`g\to\pm\infty`$ as $`x\to\pm\infty`$.

<sub>Explanation: now I can compute the actual heights of the peak and the valley for this particular function.</sub>

### Step 6 – Comparison

The graph of $`g`$ has exactly the predicted shape: increasing–decreasing–increasing, max at $`x=-2`$, min at $`x=1`$. The qualitative sketch was correct about **where** and **what kind** of extrema; $`g`$ fixes the **heights**. Any other $`f`$ with the same derivative is $`g+C`$ — the same graph shifted vertically.

<sub>Explanation: the derivative told me the shape; the specific formula adds the exact vertical position.</sub>

### Final Answer

$`f`$ increases on $`(-\infty,-2]`$ and $`[1,\infty)`$, decreases on $`[-2,1]`$; local max at $`x=-2`$, local min at $`x=1`$. $`g'(x)=(x-1)(x+2)`$ ✔, with $`g(-2)=\frac{10}{3}`$ and $`g(1)=-\frac76`$, consistent with the sketch; every such $`f`$ is $`g+C`$.

## 4. Verification and Consistency Checks

- $`g''(x)=2x+1`$: $`g''(-2)=-3<0`$ (max), $`g''(1)=3>0`$ (min). ✔
- $`g(-3)=-9+4.5+6=1.5<\tfrac{10}{3}`$ and $`g(2)=\tfrac83+2-4=\tfrac23>-\tfrac76`$ — consistent with the extrema. ✔
