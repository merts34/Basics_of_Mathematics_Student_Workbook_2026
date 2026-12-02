# Exercise 14. A 0/0 Limit with Trigonometry

## 1. Problem Statement

Compute

```math
\lim_{x\to0}\frac{1-\cos x}{x^2}.
```

Justify the result without using l'Hôpital's rule, using a trigonometric identity and the fundamental limit.

**What we are looking for:** the limit, obtained from an identity and $`\lim\frac{\sin u}{u}=1`$.

## 2. Theoretical Background and Concepts

- Substitution gives $`\frac{1-1}{0}=\frac00`$, indeterminate.
- **Half-angle identity:** $`1-\cos x=2\sin^2\frac x2`$.
- **Fundamental limit:** $`\lim_{u\to0}\frac{\sin u}{u}=1`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Apply the identity

```math
\frac{1-\cos x}{x^2}=\frac{2\sin^2\frac x2}{x^2}.
```

<sub>Explanation: the identity replaces 1 − cos x with a square of a sine, which can be compared with the basic limit.</sub>

### Step 2 – Create the fundamental fraction

Write $`x^2=4\left(\frac x2\right)^2`$:

```math
\frac{2\sin^2\frac x2}{4\left(\frac x2\right)^2}=\frac12\left(\frac{\sin\frac x2}{\frac x2}\right)^2.
```

<sub>Explanation: the sine has argument x/2, so I need (x/2)² in the denominator; x² is 4 times (x/2)², which leaves the factor 2/4 = 1/2 in front.</sub>

### Step 3 – Limit

With $`u=\frac x2\to0`$:

```math
\lim_{x\to0}\frac{1-\cos x}{x^2}=\frac12\cdot1^2=\frac12.
```

<sub>Explanation: the fraction in brackets tends to 1, so its square tends to 1, and the answer is one half.</sub>

### Final Answer

```math
\lim_{x\to0}\frac{1-\cos x}{x^2}=\frac12.
```

## 4. Verification and Consistency Checks

| $`x`$ | 0.5 | 0.1 | 0.01 |
|---|---|---|---|
| $`\frac{1-\cos x}{x^2}`$ | 0.48967 | 0.499583 | 0.499996 |

Values approach $`0.5`$. ✔

**Alternative identity check:** multiplying by $`1+\cos x`$ gives $`\frac{\sin^2x}{x^2(1+\cos x)}=\left(\frac{\sin x}{x}\right)^2\frac{1}{1+\cos x}\to1\cdot\frac12`$. ✔
