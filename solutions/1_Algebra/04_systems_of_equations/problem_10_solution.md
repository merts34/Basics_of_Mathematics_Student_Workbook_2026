# Exercise 10. A Polynomial Through Three Points

## 1. Problem Statement

Find a polynomial $`p(x)=ax^2+bx+c`$ whose graph passes through $`(0,1)`$, $`(1,3)`$, and $`(2,9)`$. Reduce the problem to a system of equations and check the result by substituting all three points.

**What we are looking for:** the coefficients $`a,b,c`$, obtained from a linear system, and a check at all three points.

## 2. Theoretical Background and Concepts

- The graph passes through a point $`(x_0,y_0)`$ exactly when $`p(x_0)=y_0`$.
- Substituting a fixed number $`x_0`$ gives an equation that is **linear in the unknown coefficients** $`a,b,c`$:
  $`\displaystyle a\,x_0^2+b\,x_0+c=y_0.`$
- Three points give three linear equations for three unknowns, which we solve by elimination.

## 3. Detailed Step-by-Step Solution

### Step 1 – Building the system

- Point $`(0,1)`$: $`a\cdot0+b\cdot0+c=1\ \Rightarrow\ c=1`$.
- Point $`(1,3)`$: $`a\cdot1+b\cdot1+c=3\ \Rightarrow\ a+b+c=3`$.
- Point $`(2,9)`$: $`a\cdot4+b\cdot2+c=9\ \Rightarrow\ 4a+2b+c=9`$.

```math
\begin{cases}c=1\\a+b+c=3\\4a+2b+c=9\end{cases}\qquad\Longleftrightarrow\qquad
\left[\begin{array}{ccc|c}0&0&1&1\\1&1&1&3\\4&2&1&9\end{array}\right]\ (\text{unknowns } a,b,c).
```

<sub>Explanation: for each point I put its x-value into the polynomial and set the result equal to its y-value. The unknowns are now a, b, c, and every equation is linear in them.</sub>

### Step 2 – Using $`c=1`$

Substituting $`c=1`$ into the other two equations:

```math
a+b=2,\qquad 4a+2b=8.
```

<sub>Explanation: the first point already tells me c directly, so I put c = 1 into the other two equations and get a smaller 2 by 2 system.</sub>

### Step 3 – Elimination: second equation minus $`2\times`$ first

```math
(4a+2b)-2(a+b)=8-2\cdot2\ \Rightarrow\ 2a=4\ \Rightarrow\ a=2.
```

Then $`b=2-a=0`$.

<sub>Explanation: subtracting twice the first equation removes b and gives a = 2; then a + b = 2 gives b = 0.</sub>

### Final Answer

```math
a=2,\quad b=0,\quad c=1,\qquad p(x)=2x^2+1.
```

## 4. Verification and Consistency Checks

Substituting all three points:

| Point | $`p(x)=2x^2+1`$ | Expected | |
|---|---|---|---|
| $`x=0`$ | $`2\cdot0+1=1`$ | $`1`$ | ✔ |
| $`x=1`$ | $`2\cdot1+1=3`$ | $`3`$ | ✔ |
| $`x=2`$ | $`2\cdot4+1=9`$ | $`9`$ | ✔ |

**Uniqueness:** the coefficient matrix $`\begin{pmatrix}0&0&1\\1&1&1\\4&2&1\end{pmatrix}`$ has determinant $`0-0+1\cdot(2-4)=-2\neq0`$, so this parabola is the **only** polynomial of degree at most 2 through these three points. ✔
