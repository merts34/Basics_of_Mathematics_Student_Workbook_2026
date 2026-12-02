# Exercise 6. From a Sequence to a Function — Limit at Infinity

## 1. Problem Statement

Compute

```math
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}.
```

Compare the method with Exercise 1. Explain what changes when moving from $`n`$ to a real variable $`x`$, and what stays the same.

**What we are looking for:** the limit and a comparison of sequence and function limits at infinity.

## 2. Theoretical Background and Concepts

- $`\lim_{x\to\infty}f(x)=L`$ means: $`f(x)`$ gets arbitrarily close to $`L`$ for **all real** $`x`$ large enough (not only for integers).
- The same algebraic tools work: divide by the highest power of $`x`$ in the denominator and use $`\frac{1}{x^k}\to0`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Dividing by $`x^2`$

```math
\frac{3x^2-x+1}{5x^2+4x-2}=\frac{3-\frac1x+\frac1{x^2}}{5+\frac4x-\frac2{x^2}}\qquad(x\neq0).
```

<sub>Explanation: exactly as with sequences, I divide everything by the highest power, x², so that the lower terms become fractions that vanish.</sub>

### Step 2 – Limit

```math
\lim_{x\to\infty}\frac{3-\frac1x+\frac1{x^2}}{5+\frac4x-\frac2{x^2}}=\frac{3-0+0}{5+0-0}=\frac35.
```

<sub>Explanation: the small fractions go to zero, leaving the ratio of the leading coefficients, 3/5.</sub>

### Step 3 – Comparison with Exercise 1

**Same:** the idea of dominant terms, the division by the highest power, the limit laws, and the result "ratio of leading coefficients" for equal degrees.

**Different:**
- $`x`$ runs through **all real numbers**, not just integers, so the statement is stronger: the function must approach $`\frac35`$ along every way of going to infinity, not only at $`x=1,2,3,\dots`$;
- for functions we must watch the **domain**: the denominator $`5x^2+4x-2`$ vanishes at two real points, but both are near $`0`$, so for large $`x`$ the expression is defined;
- we can also ask about $`x\to-\infty`$ (here the limit is also $`\frac35`$), which has no analogue for sequences.

<sub>Explanation: the calculation is the same as for sequences, but now x can be any large real number, so the result says more. We also have to make sure the function is defined for large x.</sub>

### Final Answer

```math
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}=\frac35.
```

The method is the same as in Exercise 1; the difference is that the variable is real (and the domain must be checked).

## 4. Verification and Consistency Checks

- $`x=100`$: $`\frac{29901}{50398}\approx0.5933`$; $`x=1000`$: $`\approx0.5992`$ — approaching $`0.6`$. ✔
- **Sequence link:** restricting to $`x=n`$ gives a sequence with the same limit $`\frac35`$, as it must. ✔
