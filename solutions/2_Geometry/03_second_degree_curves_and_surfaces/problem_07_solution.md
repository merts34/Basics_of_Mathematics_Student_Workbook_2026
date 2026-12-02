# Exercise 7. Classifying a Second-Degree Equation

## 1. Problem Statement

Determine the type of object described by:

1. $`4x^2+9y^2=36`$,
2. $`x^2-y^2=1`$,
3. $`x^2-4y=0`$,
4. $`x^2+y^2+1=0`$.

In the last case, explain why there are no real points.

**What we are looking for:** the type of each curve, with a short justification, and the explanation for case 4.

## 2. Theoretical Background and Concepts

Quick classification (no $`xy`$ term, centered):

- both squares, **same signs**, positive constant on the other side → ellipse (circle if equal coefficients);
- both squares, **opposite signs** → hyperbola;
- **one** square, the other variable linear → parabola;
- both squares positive but the equation demands a negative sum → **no real points** (empty set).

## 3. Detailed Step-by-Step Solution

### Case 1 – $`4x^2+9y^2=36`$

Divide by 36: $`\dfrac{x^2}{9}+\dfrac{y^2}{4}=1`$. **Ellipse** with center $`(0,0)`$, semiaxes $`a=3`$ (along $`x`$), $`b=2`$ (along $`y`$).

<sub>Explanation: dividing by 36 gives the canonical ellipse form; both squares are added with different denominators.</sub>

### Case 2 – $`x^2-y^2=1`$

Already canonical with $`a=b=1`$. **Hyperbola** (rectangular, since $`a=b`$) with vertices $`(\pm1,0)`$ and asymptotes $`y=\pm x`$.

<sub>Explanation: the two squares have opposite signs, so it's a hyperbola; equal coefficients make its asymptotes perpendicular.</sub>

### Case 3 – $`x^2-4y=0`$

$`y=\dfrac{x^2}{4}`$. **Parabola** with vertex $`(0,0)`$, axis of symmetry the $`y`$-axis, opening **upward**; in the form $`x^2=4cy`$, $`c=1`$, focus $`(0,1)`$.

<sub>Explanation: only x is squared and y is linear, so it's a parabola; y equals a non-negative number, so it opens upward.</sub>

### Case 4 – $`x^2+y^2+1=0`$

$`x^2+y^2=-1`$. **No real points** (empty set).

Why: for real numbers $`x^2\ge0`$ and $`y^2\ge0`$, so $`x^2+y^2\ge0>-1`$. Equivalently, $`x^2+y^2+1\ge1>0`$ for every real $`(x,y)`$, so the left side is **never** zero. (Formally it is a "circle with radius² $`=-1`$", called an imaginary circle.)

<sub>Explanation: squares of real numbers are never negative, so x² + y² + 1 is always at least 1 and can never be 0. No point of the plane satisfies the equation.</sub>

### Final Answer

1. Ellipse $`\frac{x^2}{9}+\frac{y^2}{4}=1`$.
2. Hyperbola with asymptotes $`y=\pm x`$.
3. Parabola $`y=\frac{x^2}{4}`$, opening upward.
4. Empty set — no real points, because $`x^2+y^2+1\ge1`$.

## 4. Verification and Consistency Checks

- **1:** $`(3,0)`$: $`36+0=36`$ ✔, $`(0,2)`$: $`0+36=36`$ ✔.
- **2:** $`(1,0)`$: $`1-0=1`$ ✔.
- **3:** $`(2,1)`$: $`4-4=0`$ ✔.
- **4:** the minimum of $`x^2+y^2+1`$ is $`1`$ (at $`(0,0)`$), never $`0`$ ✔.
