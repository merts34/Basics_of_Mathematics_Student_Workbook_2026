# Exercise 12. Exponential Function Limit

## 1. Problem Statement

Compute

```math
\lim_{x\to0}(1+3x)^{1/x}.
```

Connect the result with the limit from Exercise 5 and show the appropriate transformation.

**What we are looking for:** the limit, reduced to the classical pattern that defines $`e`$.

## 2. Theoretical Background and Concepts

- From Exercise 5, for real arguments as well:
  $`\displaystyle \lim_{t\to0}(1+t)^{1/t}=e\qquad(\text{equivalently } \lim_{m\to\infty}(1+\tfrac1m)^m=e).`$
- The form here is $`1^\infty`$: the base tends to $`1`$, the exponent to $`\pm\infty`$.
- The power function $`y\mapsto y^3`$ is continuous, so a limit can be moved inside it.

## 3. Detailed Step-by-Step Solution

### Step 1 – Match the pattern

The base contains $`3x`$, so we want the exponent to be $`\frac{1}{3x}`$. Write

```math
(1+3x)^{1/x}=\left[(1+3x)^{\frac{1}{3x}}\right]^{3}.
```

<sub>Explanation: the classical pattern needs the same small quantity in the base and under 1 in the exponent. Since 1/x = 3 · 1/(3x), I put a cube outside to compensate.</sub>

### Step 2 – Substitution $`t=3x`$

As $`x\to0`$, also $`t=3x\to0`$, so

```math
\lim_{x\to0}(1+3x)^{\frac1{3x}}=\lim_{t\to0}(1+t)^{1/t}=e.
```

<sub>Explanation: renaming 3x as t turns the bracket into exactly the classical limit, whose value is e.</sub>

### Step 3 – Final limit

```math
\lim_{x\to0}(1+3x)^{1/x}=\left(\lim_{x\to0}(1+3x)^{\frac1{3x}}\right)^3=e^3\approx20.0855.
```

<sub>Explanation: the inside tends to e, and cubing is continuous, so the result is e³.</sub>

### Step 4 – Connection with Exercise 5

Exercise 5 is the special case "coefficient 1": $`(1+\frac1n)^n\to e`$. In general $`(1+kx)^{1/x}\to e^k`$ — the coefficient $`k`$ inside becomes the exponent of $`e`$. Here $`k=3`$.

<sub>Explanation: this is the same limit as in Exercise 5, just scaled by 3, which shows up as the power 3 on e.</sub>

### Final Answer

```math
\lim_{x\to0}(1+3x)^{1/x}=e^3.
```

## 4. Verification and Consistency Checks

| $`x`$ | 0.1 | 0.01 | 0.001 |
|---|---|---|---|
| $`(1+3x)^{1/x}`$ | 13.786 | 19.219 | 19.996 |

Values approach $`e^3\approx20.086`$. ✔ Logarithm check: $`\frac{\ln(1+3x)}{x}\approx\frac{3x}{x}=3`$, so the limit is $`e^3`$. ✔
