# Exercise 2. Different Growth Rates

## 1. Problem Statement

Compute

```math
\lim_{n\to\infty}\frac{3n+1}{n^2+4},\qquad \lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}.
```

Compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

**What we are looking for:** two limits and a general rule relating the result to the degrees of the polynomials.

## 2. Theoretical Background and Concepts

- Divide numerator and denominator by the highest power of $`n`$ in the **denominator**.
- If after that the numerator tends to a finite number and the denominator to $`\pm\infty`$ (or vice versa), we get $`0`$ (or $`\pm\infty`$).

## 3. Detailed Step-by-Step Solution

### Step 1 – First limit (degree 1 over degree 2)

Divide by $`n^2`$:

```math
\frac{3n+1}{n^2+4}=\frac{\frac3n+\frac1{n^2}}{1+\frac4{n^2}}\ \longrightarrow\ \frac{0+0}{1+0}=0.
```

<sub>Explanation: the denominator grows like n² but the numerator only like n, so the fraction becomes smaller and smaller.</sub>

### Step 2 – Second limit (degree 3 over degree 2)

Divide by $`n^2`$:

```math
\frac{2n^3-n}{5n^2+1}=\frac{2n-\frac1n}{5+\frac1{n^2}}.
```

The numerator tends to $`+\infty`$ and the denominator to $`5`$, so

```math
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}=+\infty.
```

<sub>Explanation: after dividing, the top still contains 2n, which grows without bound, while the bottom approaches 5. A huge number divided by about 5 is still huge.</sub>

### Step 3 – Comparison and general rule

For $`\dfrac{P(n)}{Q(n)}`$ with leading terms $`a\,n^p`$ and $`b\,n^q`$ ($`a,b\neq0`$):

| Degrees | Limit | Example |
|---|---|---|
| $`p<q`$ | $`0`$ | first limit |
| $`p=q`$ | $`a/b`$ | Exercise 1 |
| $`p>q`$ | $`\pm\infty`$ (sign of $`a/b`$) | second limit |

The fraction behaves like $`\frac{a}{b}\,n^{p-q}`$, so only the **difference of the degrees** and the leading coefficients matter.

<sub>Explanation: whichever polynomial has the higher degree "wins": a bigger bottom sends the fraction to 0, a bigger top sends it to infinity, and equal degrees give the ratio of the leading numbers.</sub>

### Final Answer

```math
\lim_{n\to\infty}\frac{3n+1}{n^2+4}=0,\qquad \lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}=+\infty.
```

General observation: lower degree on top gives $`0`$, equal degrees give the ratio of leading coefficients, higher degree on top gives $`\pm\infty`$.

## 4. Verification and Consistency Checks

- $`n=100`$: $`\frac{301}{10004}\approx0.030`$ (small) and $`\frac{2\,000\,000-100}{50\,001}\approx40.0`$ (large, about $`\frac25n`$). ✔
- $`n=1000`$: first $`\approx0.003`$, second $`\approx400`$ — the first shrinks like $`\frac3n`$, the second grows like $`\frac25n`$, as predicted by $`\frac ab n^{p-q}`$. ✔
