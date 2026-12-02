# Problem 12. Symmetry, Sign, and Absolute Value

## 1. Problem Statement

Compare

```math
\int_{-2}^{2}x\,dx\qquad\text{and}\qquad\int_{-2}^{2}\lvert x\rvert\,dx.
```

Before calculating, predict the results from symmetry and a sketch, then carry out the calculation and explain the difference.

**What we are looking for:** predictions from symmetry, exact values, and an explanation of the difference.

## 2. Theoretical Background and Concepts

- If $`f`$ is **odd** ($`f(-x)=-f(x)`$), then $`\int_{-a}^af=0`$.
- If $`f`$ is **even** ($`f(-x)=f(x)`$), then $`\int_{-a}^af=2\int_0^af`$.
- $`x`$ is odd; $`\lvert x\rvert`$ is even and non-negative.

## 3. Detailed Step-by-Step Solution

### Step 1 – Predictions from the sketch

```
     y = x                          y = |x|
         |    /                  \     |     /
         |  /  +2                  \ 2 | 2 /
  -------+-------- x          ------\--+--/------ x
   -2  / |    2                 -2   \ | /   2
     /-2 |                            \|/
```

- $`y=x`$: two triangles of equal size, one **below** the axis ($`[-2,0]`$) and one **above** ($`[0,2]`$); they cancel → prediction $`0`$.
- $`y=\lvert x\rvert`$: two equal triangles, both **above** the axis, each with area $`\frac12\cdot2\cdot2=2`$ → prediction $`4`$.

<sub>Explanation: for y = x the negative triangle on the left cancels the positive one on the right; for |x| both triangles are above the axis and add up.</sub>

### Step 2 – Calculations

```math
\int_{-2}^2x\,dx=\left[\frac{x^2}{2}\right]_{-2}^2=2-2=0.
```

```math
\int_{-2}^2\lvert x\rvert\,dx=\int_{-2}^0(-x)\,dx+\int_0^2x\,dx=\left[-\frac{x^2}{2}\right]_{-2}^0+\left[\frac{x^2}{2}\right]_0^2=2+2=4.
```

<sub>Explanation: for |x| I split the integral at 0, because the formula for |x| changes there (−x on the left, x on the right).</sub>

### Step 3 – Explanation of the difference

The integral of $`x`$ is a **signed** accumulation: the negative contribution on $`[-2,0]`$ exactly cancels the positive one on $`[0,2]`$ (odd function). The absolute value turns the negative part positive, so nothing cancels — the result equals the total geometric area of both triangles.

<sub>Explanation: the absolute value removes the minus sign of the left triangle, so instead of cancelling, the two areas add.</sub>

### Final Answer

```math
\int_{-2}^2x\,dx=0,\qquad \int_{-2}^2\lvert x\rvert\,dx=4.
```

Both results agree with the predictions from symmetry.

## 4. Verification and Consistency Checks

- **Even-function rule:** $`2\int_0^2x\,dx=2\cdot2=4`$. ✔
- **Area formula:** two triangles with base $`2`$ and height $`2`$: $`2\cdot\frac12\cdot2\cdot2=4`$. ✔
