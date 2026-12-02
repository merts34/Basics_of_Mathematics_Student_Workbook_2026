# Problem 1. Antiderivative and Verification

## 1. Problem Statement

For

```math
f(x)=3x^2-4x+5
```

find one antiderivative $`F(x)`$. Write the entire family of antiderivatives, verify the result by differentiation, and explain the meaning of the constant $`C`$.

**What we are looking for:** one antiderivative, the whole family, a check, and the meaning of $`C`$.

## 2. Theoretical Background and Concepts

- $`F`$ is an **antiderivative** of $`f`$ if $`F'=f`$.
- Power rule for integrals: $`\int x^n\,dx=\frac{x^{n+1}}{n+1}+C`$ ($`n\neq-1`$).
- Two antiderivatives of the same function on an interval differ by a constant.

## 3. Detailed Step-by-Step Solution

### Step 1 – Integrate term by term

```math
\int(3x^2-4x+5)\,dx=3\cdot\frac{x^3}{3}-4\cdot\frac{x^2}{2}+5x+C=x^3-2x^2+5x+C.
```

<sub>Explanation: for each power I raise the exponent by one and divide by the new exponent; the constant 5 becomes 5x.</sub>

### Step 2 – One antiderivative and the family

One antiderivative: $`F(x)=x^3-2x^2+5x`$. The whole family: $`F(x)+C=x^3-2x^2+5x+C`$, $`C\in\mathbb R`$.

<sub>Explanation: choosing C = 0 gives one particular antiderivative; any other constant gives another one.</sub>

### Step 3 – Verification by differentiation

```math
\left(x^3-2x^2+5x+C\right)'=3x^2-4x+5=f(x). \ ✔
```

<sub>Explanation: differentiating gives back the original function, so the antiderivative is correct; the constant disappears.</sub>

### Step 4 – Meaning of $`C`$

The derivative of a constant is $`0`$, so adding any $`C`$ does not change $`F'`$. Geometrically, the graphs of $`F+C`$ are **vertical shifts** of each other — they all have the same slope at every $`x`$. To pick one specific antiderivative we need an extra condition, e.g. a value $`F(0)`$.

<sub>Explanation: the derivative only describes slopes, not height, so the integral can only be found up to a vertical shift; C is that shift.</sub>

### Final Answer

```math
F(x)=x^3-2x^2+5x,\qquad \int f(x)\,dx=x^3-2x^2+5x+C.
```

## 4. Verification and Consistency Checks

- Derivative check done in Step 3. ✔
- **Definite integral check:** $`\int_0^1 f=F(1)-F(0)=1-2+5=4`$; Simpson's estimate $`\frac16(f(0)+4f(\tfrac12)+f(1))=\frac16(5+4\cdot3.75+4)=4`$. ✔
