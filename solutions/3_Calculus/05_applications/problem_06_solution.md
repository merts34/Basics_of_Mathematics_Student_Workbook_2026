# Problem 6. Average Value of a Function

## 1. Problem Statement

Compute the average value of the function

```math
f(x)=x^2
```

on the interval $`[0,3]`$.

Find a point $`c\in[0,3]`$ for which $`f(c)`$ is equal to this average value, and interpret the result geometrically.

**What we are looking for:** the average value, the point $`c`$, and a geometric interpretation.

## 2. Theoretical Background and Concepts

- **Average value:** $`\displaystyle\bar f=\frac{1}{b-a}\int_a^bf(x)\,dx`$.
- **Mean value theorem for integrals:** for continuous $`f`$ there is $`c\in[a,b]`$ with $`f(c)=\bar f`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Integral

```math
\int_0^3x^2\,dx=\left[\frac{x^3}{3}\right]_0^3=9.
```

<sub>Explanation: the area under the parabola from 0 to 3 is 9.</sub>

### Step 2 – Average value

```math
\bar f=\frac{1}{3-0}\cdot9=3.
```

<sub>Explanation: I divide the total area by the length of the interval, 3.</sub>

### Step 3 – The point $`c`$

```math
c^2=3\ \Rightarrow\ c=\sqrt3\approx1.732\in[0,3].
```

(The root $`-\sqrt3`$ is outside the interval.)

<sub>Explanation: I look for the x where the parabola reaches the average height 3.</sub>

### Step 4 – Geometric interpretation

The rectangle with base $`[0,3]`$ and height $`\bar f=3`$ has area $`3\cdot3=9`$ — **the same as the area under the parabola**. The horizontal line $`y=3`$ "levels" the region: the area of the parabola above the line (for $`x>\sqrt3`$) equals the empty space below the line (for $`x<\sqrt3`$). The parabola crosses this level at $`x=\sqrt3`$.

<sub>Explanation: if the region under the curve were melted down into a rectangle of the same base, its height would be 3; the curve reaches that height at x = √3.</sub>

### Final Answer

Average value $`\bar f=3`$; $`f(c)=3`$ for $`c=\sqrt3\approx1.73`$. Geometrically, the rectangle $`3\times3`$ has the same area as the region under $`y=x^2`$ on $`[0,3]`$.

## 4. Verification and Consistency Checks

- $`\bar f`$ lies between $`\min f=0`$ and $`\max f=9`$. ✔
- **Balance check:** $`\int_0^{\sqrt3}(3-x^2)dx=3\sqrt3-\sqrt3=2\sqrt3`$ and $`\int_{\sqrt3}^3(x^2-3)dx=(9-9)-(\sqrt3-3\sqrt3)=2\sqrt3`$ — the parts above and below the line are equal. ✔
