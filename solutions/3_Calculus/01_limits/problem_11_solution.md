# Exercise 11. An n-th Root

## 1. Problem Statement

Compute

```math
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}.
```

Explain which term dominates and why the transformation looks different from the case of a quotient of polynomials.

**What we are looking for:** the limit, the dominant term, and a comparison with the polynomial technique.

## 2. Theoretical Background and Concepts

- Among exponentials $`a^n`$ with $`a>0`$, the one with the **largest base** dominates: $`\left(\frac25\right)^n\to0`$.
- Useful facts: $`\sqrt[n]{c}\to1`$ for every constant $`c>0`$, and the squeeze theorem.

## 3. Detailed Step-by-Step Solution

### Step 1 – Factor out the dominant term

```math
5^n+2^n=5^n\left(1+\left(\tfrac25\right)^n\right).
```

<sub>Explanation: 5ⁿ grows much faster than 2ⁿ, so I take it out as a common factor; what remains in the bracket is 1 plus a tiny number.</sub>

### Step 2 – Take the $`n`$-th root

```math
\sqrt[n]{5^n+2^n}=5\cdot\sqrt[n]{1+\left(\tfrac25\right)^n}.
```

<sub>Explanation: the n-th root of 5ⁿ is exactly 5; only the root of the bracket is left.</sub>

### Step 3 – Squeeze the remaining root

Since $`0<\left(\frac25\right)^n\le1`$:

```math
1\le\sqrt[n]{1+\left(\tfrac25\right)^n}\le\sqrt[n]{2}\ \longrightarrow\ 1.
```

So the root tends to $`1`$, and the whole expression tends to $`5\cdot1=5`$.

<sub>Explanation: the bracket is between 1 and 2, and the n-th root of any number between 1 and 2 gets closer and closer to 1. So the result is 5.</sub>

### Step 4 – Why it differs from polynomial quotients

For polynomials we **divide** by the highest power of $`n`$ and the result is a ratio of leading coefficients. Here there is no quotient but an **$`n`$-th root of a sum of exponentials**. We **factor out** the dominant exponential $`5^n`$, and the root then "undoes" the power: $`\sqrt[n]{5^n}=5`$. The smaller term $`2^n`$ changes the sum only by a factor between $`1`$ and $`2`$, and the $`n`$-th root of such a bounded factor tends to $`1`$ — so the smaller base has **no influence** on the limit.

<sub>Explanation: with polynomials we compare powers of n; here we compare bases of exponentials. The biggest base wins, and the n-th root reduces everything to that base.</sub>

### Final Answer

```math
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}=5.
```

The term $`5^n`$ dominates; the limit equals the largest base.

## 4. Verification and Consistency Checks

- $`n=10`$: $`\sqrt[10]{9\,765\,625+1024}\approx5.00005`$; $`n=1`$: $`7`$; $`n=2`$: $`\sqrt{29}\approx5.385`$ — decreasing towards $`5`$. ✔
- **Bounds:** $`5=\sqrt[n]{5^n}\le\sqrt[n]{5^n+2^n}\le\sqrt[n]{2\cdot5^n}=5\sqrt[n]2`$, which also squeezes the limit to $`5`$. ✔
