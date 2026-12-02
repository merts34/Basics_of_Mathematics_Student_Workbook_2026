# Problem 10. Definite Integral and Checking the Result

## 1. Problem Statement

Before carrying out the exact calculation, estimate the possible range of values of the integral

```math
\int_0^2(x^2+1)\,dx,
```

using

```math
1\le x^2+1\le5
```

on $`[0,2]`$. Only then compute the integral exactly, compare the result with the earlier estimate, and explain what type of computational error such a check can detect.

**What we are looking for:** bounds for the integral, its exact value, and the purpose of the check.

## 2. Theoretical Background and Concepts

- **Comparison property:** if $`m\le f(x)\le M`$ on $`[a,b]`$, then
  $`\displaystyle m(b-a)\le\int_a^bf(x)\,dx\le M(b-a).`$
- Geometrically: the area under the graph lies between the areas of two rectangles.

## 3. Detailed Step-by-Step Solution

### Step 1 – Estimate

On $`[0,2]`$: $`x^2+1`$ is smallest at $`x=0`$ (value $`1`$) and largest at $`x=2`$ (value $`5`$). Interval length $`2`$:

```math
1\cdot2\le\int_0^2(x^2+1)\,dx\le5\cdot2\quad\Longrightarrow\quad 2\le I\le10.
```

<sub>Explanation: the area under the curve is more than a rectangle of height 1 and less than a rectangle of height 5, both with width 2.</sub>

### Step 2 – Exact value

```math
\int_0^2(x^2+1)\,dx=\left[\frac{x^3}{3}+x\right]_0^2=\frac83+2=\frac{14}{3}\approx4.67.
```

<sub>Explanation: the antiderivative is x³/3 + x; at 2 it equals 8/3 + 2, and at 0 it is 0.</sub>

### Step 3 – Comparison

$`2\le4.67\le10`$ ✔ — the exact result lies in the predicted range. It is closer to the lower bound because the function is small on most of the interval and grows only near $`x=2`$.

<sub>Explanation: the exact answer falls inside the estimated range, so it is plausible.</sub>

### Step 4 – What errors the check can detect

The estimate catches **gross errors** that push the result outside $`[2,10]`$, for example:

- reversed limits or a sign error: $`-\frac{14}{3}<0`$ — impossible for a positive integrand;
- multiplying instead of dividing in the power rule, e.g. antiderivative $`3x^3+x`$: $`24+2=26>10`$.

It **cannot** detect errors that keep the result inside the range, e.g. forgetting the term $`+x`$ gives $`\frac83\approx2.67`$, which still lies in $`[2,10]`$. So it is a **plausibility** check, not a proof of correctness.

<sub>Explanation: a value outside 2 to 10 would immediately reveal a mistake like a wrong sign or a badly applied rule. But an error that still gives a number in the range would not be noticed, so it is only a rough check.</sub>

### Final Answer

Estimate $`2\le\int_0^2(x^2+1)\,dx\le10`$; exact value $`\frac{14}{3}\approx4.67`$, which lies in the range. Such bounds detect gross errors (sign, order of limits, large slips), but not small ones.

## 4. Verification and Consistency Checks

- **Midpoint rule** with 4 subintervals: $`0.5\cdot(1.0625+1.5625+2.5625+4.0625)=4.625\approx4.67`$. ✔
- **Trapezoid** with 2 subintervals: $`1\cdot\left(\tfrac{1}{2}+2+\tfrac52\right)=5`$ — slightly above (convex function), consistent. ✔
