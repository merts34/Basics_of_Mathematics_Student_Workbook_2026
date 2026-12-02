# Exercise 5. The Classical Limit Leading to the Number e

## 1. Problem Statement

Compute

```math
\lim_{n\to\infty}\left(1+\frac1n\right)^n.
```

Calculate several values for increasing $`n`$ and compare the observed behavior with the value of the limit. Explain why a few values do not constitute a proof.

**What we are looking for:** the value of the limit, a table of values, and a discussion of observation vs. proof.

## 2. Theoretical Background and Concepts

- The number $`e\approx2.718281828`$ is **defined** as this limit:
  $`\displaystyle e=\lim_{n\to\infty}\left(1+\frac1n\right)^n.`$
- The limit exists because the sequence $`a_n=\left(1+\frac1n\right)^n`$ is **increasing** and **bounded above** (e.g. by $`3`$), and every monotone bounded sequence converges.
- It is an indeterminate form $`1^\infty`$: the base tends to $`1`$ but the exponent grows, so the answer is not obvious.

## 3. Detailed Step-by-Step Solution

### Step 1 – Value of the limit

```math
\lim_{n\to\infty}\left(1+\frac1n\right)^n=e\approx2.71828.
```

<sub>Explanation: this is the classical limit that defines Euler's number e.</sub>

### Step 2 – Table of values

| $`n`$ | 1 | 2 | 10 | 100 | 1000 | $`10^6`$ |
|---|---|---|---|---|---|---|
| $`a_n`$ | 2 | 2.25 | 2.593742 | 2.704814 | 2.716924 | 2.718280 |

<sub>Explanation: I compute the expression for growing n. The values increase and get closer and closer to 2.71828.</sub>

### Step 3 – Comparing with the limit

The values **increase** and approach $`e`$ from **below**; the distance to $`e`$ shrinks roughly like $`\frac{e}{2n}`$ (for $`n=1000`$: $`e-a_n\approx0.00136\approx\frac{e}{2000}`$). The convergence is slow: $`n=10^6`$ is needed for 5 correct decimals.

<sub>Explanation: the table agrees with e, but slowly; each time n is multiplied by 10, we gain about one more correct digit.</sub>

### Step 4 – Why a few values are not a proof

A table shows only **finitely many** terms, but a limit is a statement about **all** sufficiently large $`n`$. The values could in principle start to move away later, or approach a nearby number such as $`2.7183`$ instead of $`e`$ — a finite list cannot distinguish these. A proof needs an argument valid for every $`n`$, such as monotonicity plus boundedness (via the binomial theorem).

<sub>Explanation: numbers from a calculator only show a trend. Only a general argument that covers every n can prove what the limit is.</sub>

### Final Answer

```math
\lim_{n\to\infty}\left(1+\frac1n\right)^n=e\approx2.71828.
```

The computed values increase towards $`e`$, which agrees with the limit, but they are only evidence, not a proof.

## 4. Verification and Consistency Checks

- **Monotonicity in the table:** $`2<2.25<2.5937<2.7048<2.7169<2.71828`$. ✔
- **Bound:** all values are below $`3`$, consistent with the boundedness used in the existence argument. ✔
- **Logarithm check:** $`n\ln\left(1+\frac1n\right)\approx n\left(\frac1n-\frac{1}{2n^2}\right)=1-\frac{1}{2n}\to1`$, so $`a_n\to e^1`$. ✔
