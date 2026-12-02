# Problem 14. A Piecewise-Defined Function

## 1. Problem Statement

Let

```math
f(x)=\begin{cases}x+1,&-1\le x<1,\\2,&1\le x\le3.\end{cases}
```

Sketch the graph, decide where to split the integral, compute

```math
\int_{-1}^{3}f(x)\,dx
```

and verify the result geometrically.

**What we are looking for:** a sketch, the splitting point, the integral, and a geometric check.

## 2. Theoretical Background and Concepts

- **Additivity:** $`\int_a^cf=\int_a^bf+\int_b^cf`$.
- We split where the formula changes, and integrate each piece with its own formula.

## 3. Detailed Step-by-Step Solution

### Step 1 – Sketch

```
   y
   2 +           *-----------*
     |         / |           |
   1 +       /   |           |
     |     /     |           |
  ---*---+-------+-----+-----+--- x
    -1   0       1     2     3
```

The line $`y=x+1`$ goes from $`(-1,0)`$ to $`(1,2)`$; then the constant $`y=2`$ continues to $`x=3`$. The function is continuous at $`x=1`$ ($`1+1=2`$).

<sub>Explanation: first a rising line from (−1, 0) up to height 2, then a flat line at height 2 until x = 3.</sub>

### Step 2 – Splitting point

Split at $`x=1`$, where the formula changes.

<sub>Explanation: each formula is valid only on its own part, so I integrate the two parts separately.</sub>

### Step 3 – Integrals of the pieces

```math
\int_{-1}^1(x+1)\,dx=\left[\frac{x^2}{2}+x\right]_{-1}^{1}=\left(\tfrac12+1\right)-\left(\tfrac12-1\right)=2,
```

```math
\int_1^32\,dx=2\cdot(3-1)=4.
```

<sub>Explanation: the first piece is a linear function; the second is a constant, whose integral is height times width.</sub>

### Step 4 – Total

```math
\int_{-1}^3f(x)\,dx=2+4=6.
```

<sub>Explanation: by additivity I add the two parts.</sub>

### Step 5 – Geometric verification

- On $`[-1,1]`$: a **triangle** with base $`2`$ and height $`2`$: area $`\frac12\cdot2\cdot2=2`$ ✔.
- On $`[1,3]`$: a **rectangle** $`2\times2`$: area $`4`$ ✔.

Total area $`6`$ (the function is non-negative, so integral = area).

<sub>Explanation: the region is a triangle plus a rectangle, and their areas 2 and 4 add up to the same 6.</sub>

### Final Answer

```math
\int_{-1}^3f(x)\,dx=6,
```

split at $`x=1`$; confirmed by the triangle ($`2`$) + rectangle ($`4`$).

## 4. Verification and Consistency Checks

- Geometric check in Step 5. ✔
- **Bounds:** $`0\le f\le2`$ on an interval of length $`4`$, so $`0\le I\le8`$; $`6`$ is inside. ✔
