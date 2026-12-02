# Problem 2. A Parabola from the Perspective of the Derivative

## 1. Problem Statement

For $`f(x)=x^2-4x+1`$, find the minimum using the derivative. Compare the result with the vertex form and explain why both approaches lead to the same point.

**What we are looking for:** the minimum by calculus, the vertex form, and the reason they agree.

## 2. Theoretical Background and Concepts

- At an interior extremum of a differentiable function, $`f'(x)=0`$.
- **Vertex form:** $`a(x-p)^2+q`$; for $`a>0`$ the minimum is $`q`$ at $`x=p`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Derivative method

```math
f'(x)=2x-4=0\ \Longleftrightarrow\ x=2.
```

$`f'<0`$ for $`x<2`$ and $`f'>0`$ for $`x>2`$ → minimum at $`x=2`$:

```math
f(2)=4-8+1=-3.
```

<sub>Explanation: the slope is zero at x = 2; to the left the graph goes down, to the right it goes up, so this is the lowest point.</sub>

### Step 2 – Vertex form

```math
x^2-4x+1=(x-2)^2-4+1=(x-2)^2-3.
```

Vertex $`(2,-3)`$; since $`(x-2)^2\ge0`$, the minimum is $`-3`$ at $`x=2`$.

<sub>Explanation: completing the square shows the function is a square (never negative) minus 3, so the smallest value −3 is reached when the square is zero, at x = 2.</sub>

### Step 3 – Why the approaches agree

At the vertex, the parabola is momentarily flat: the tangent is horizontal, i.e. $`f'=0`$. Algebraically, from the vertex form $`f'(x)=2(x-2)`$, which vanishes exactly at $`x=p=2`$. Both methods detect the unique point where the graph turns from decreasing to increasing.

<sub>Explanation: the bottom of a parabola is exactly where the tangent line is flat, which is what the derivative condition finds.</sub>

### Final Answer

Minimum $`f(2)=-3`$; the vertex form $`(x-2)^2-3`$ gives the same point $`(2,-3)`$.

## 4. Verification and Consistency Checks

- $`f(1)=f(3)=-2>-3`$ (symmetric points around $`x=2`$). ✔
- $`f''(x)=2>0`$: convex, so the critical point is a minimum. ✔
