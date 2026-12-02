# Exercise 7. Limit at a Point and Canceling a Factor

## 1. Problem Statement

Compute

```math
\lim_{x\to3}\frac{x^2-4x+3}{x-3}.
```

Explain why the value of the function at $`x=3`$ is not needed to compute the limit.

**What we are looking for:** the limit and an explanation of why $`f(3)`$ plays no role.

## 2. Theoretical Background and Concepts

- $`\lim_{x\to a}f(x)`$ describes the values of $`f`$ for $`x`$ **close to but different from** $`a`$. The function does not even need to be defined at $`a`$.
- Direct substitution gives $`\frac00`$ (indeterminate). If the numerator and denominator share a factor $`(x-a)`$, we can cancel it for $`x\neq a`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Substitution test

$`x=3`$: numerator $`9-12+3=0`$, denominator $`0`$ → indeterminate form $`\frac00`$.

<sub>Explanation: plugging in 3 gives 0 over 0, which says nothing yet; it signals a common factor.</sub>

### Step 2 – Factoring

```math
x^2-4x+3=(x-1)(x-3).
```

<sub>Explanation: the numbers 1 and 3 multiply to 3 and add to 4, so the quadratic factors like this. The factor (x − 3) appears because 3 is a root.</sub>

### Step 3 – Canceling for $`x\neq3`$

```math
\frac{(x-1)(x-3)}{x-3}=x-1\qquad\text{for } x\neq3.
```

<sub>Explanation: for x different from 3, x − 3 is not zero, so I am allowed to cancel it.</sub>

### Step 4 – Limit

```math
\lim_{x\to3}\frac{x^2-4x+3}{x-3}=\lim_{x\to3}(x-1)=2.
```

<sub>Explanation: near 3 the function is exactly x − 1, which tends to 2.</sub>

### Step 5 – Why $`f(3)`$ is not needed

The original function is **not defined** at $`x=3`$ (division by zero), yet the limit exists. The limit uses only values with $`x\neq3`$, and for those the function equals $`x-1`$. Its graph is the line $`y=x-1`$ with a **hole** at $`(3,2)`$. Even if someone defined $`f(3)=100`$, the limit would still be $`2`$.

<sub>Explanation: a limit asks what the function approaches, not what it equals at the point. Here the graph is a straight line with one missing point, and the line heads to height 2.</sub>

### Final Answer

```math
\lim_{x\to3}\frac{x^2-4x+3}{x-3}=2.
```

The value at $`x=3`$ is irrelevant (it does not even exist); only values near $`3`$ matter.

## 4. Verification and Consistency Checks

- $`x=2.99`$: $`\frac{8.9401-11.96+3}{-0.01}=\frac{-0.0199}{-0.01}=1.99`$; $`x=3.01`$: $`\frac{0.0201}{0.01}=2.01`$. Both sides approach $`2`$. ✔
- **Expansion:** $`(x-1)(x-3)=x^2-4x+3`$. ✔
