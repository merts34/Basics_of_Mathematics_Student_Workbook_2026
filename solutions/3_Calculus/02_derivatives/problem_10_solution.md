# Problem 10. The Tangent Line as an Application of the Derivative

## 1. Problem Statement

For

```math
f(x)=x^2-3x+1
```

find the equation of the tangent line at the point with $`x=2`$. Give the point of tangency, the value $`f'(2)`$, the equation of the line, and verify that the point lies on the obtained tangent line.

**What we are looking for:** the point of tangency, the slope $`f'(2)`$, the tangent line, and a check.

## 2. Theoretical Background and Concepts

The tangent line at $`x_0`$ passes through $`(x_0,f(x_0))`$ and has slope $`f'(x_0)`$:

```math
y=f(x_0)+f'(x_0)(x-x_0).
```

## 3. Detailed Step-by-Step Solution

### Step 1 – Point of tangency

```math
f(2)=4-6+1=-1\quad\Longrightarrow\quad P=(2,-1).
```

<sub>Explanation: the tangent touches the graph at x = 2, so I compute the height of the graph there.</sub>

### Step 2 – Slope

```math
f'(x)=2x-3,\qquad f'(2)=1.
```

<sub>Explanation: the derivative gives the slope of the tangent; at x = 2 it equals 1.</sub>

### Step 3 – Equation of the tangent line

```math
y=-1+1\cdot(x-2)\quad\Longrightarrow\quad y=x-3.
```

<sub>Explanation: point-slope form: start at height −1 and rise 1 for each unit to the right of x = 2.</sub>

### Step 4 – Checking the point

For $`x=2`$: $`y=2-3=-1`$ ✔ — the point $`(2,-1)`$ lies on the tangent line.

<sub>Explanation: substituting x = 2 into the line gives −1, the same as the function value.</sub>

### Final Answer

Point of tangency $`(2,-1)`$, $`f'(2)=1`$, tangent line $`y=x-3`$.

## 4. Verification and Consistency Checks

- **Touching, not crossing:** $`f(x)-(x-3)=x^2-4x+4=(x-2)^2\ge0`$, with equality only at $`x=2`$. So the line meets the parabola only at $`P`$ (double root) and the parabola lies above it — exactly the behavior of a tangent. ✔
- **Slope check:** $`\frac{f(2.01)-f(2)}{0.01}=\frac{-0.9899+1}{0.01}=1.01\approx1`$. ✔
