# Problem 1. Derivative of a Polynomial and the Slope of a Tangent Line

## 1. Problem Statement

For

```math
f(x)=3x^5-2x^3+7x-4
```

find $`f'(x)`$. Then compute $`f'(0)`$ and $`f'(1)`$, determine the signs of the obtained values, and explain what they say about the slope of the tangent line to the graph at these two points.

**What we are looking for:** the derivative, two of its values, their signs, and the geometric meaning.

## 2. Theoretical Background and Concepts

- **Power rule:** $`(x^n)'=nx^{n-1}`$; constants have derivative $`0`$.
- **Linearity:** $`(af+bg)'=af'+bg'`$ — we differentiate term by term.
- $`f'(x_0)`$ is the **slope of the tangent line** at $`(x_0,f(x_0))`$: positive → the graph rises, negative → it falls, larger value → steeper.

## 3. Detailed Step-by-Step Solution

### Step 1 – Differentiate term by term

```math
f'(x)=3\cdot5x^4-2\cdot3x^2+7\cdot1-0=15x^4-6x^2+7.
```

<sub>Explanation: for each power I bring the exponent down as a factor and lower the exponent by one; the constant −4 disappears.</sub>

### Step 2 – Values at $`0`$ and $`1`$

```math
f'(0)=0-0+7=7,\qquad f'(1)=15-6+7=16.
```

<sub>Explanation: I substitute x = 0 and x = 1 into the derivative formula.</sub>

### Step 3 – Signs and meaning

- $`f'(0)=7>0`$: at $`x=0`$ the tangent line rises with slope $`7`$ (up 7 units for 1 unit to the right).
- $`f'(1)=16>0`$: at $`x=1`$ the tangent also rises, and more steeply (slope $`16`$).

So near both points the function is **increasing**, and it is increasing faster at $`x=1`$.

<sub>Explanation: a positive derivative means the graph goes up when moving right; the bigger number at x = 1 means the graph is steeper there.</sub>

### Final Answer

```math
f'(x)=15x^4-6x^2+7,\qquad f'(0)=7>0,\qquad f'(1)=16>0.
```

Both tangent lines have positive slope; the one at $`x=1`$ is steeper.

## 4. Verification and Consistency Checks

- **Difference quotient at $`x=1`$, $`h=0.001`$:** $`f(1)=3-2+7-4=4`$, $`f(1.001)\approx4.016024`$, so $`\frac{f(1.001)-f(1)}{0.001}\approx16.0`$. ✔
- **Global sign (extra):** with $`u=x^2`$, $`15u^2-6u+7`$ has discriminant $`36-420<0`$, so $`f'(x)>0`$ for all $`x`$ — the function is increasing everywhere, consistent with both positive values. ✔
