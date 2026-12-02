# Exercise 4. Powers and Oscillation

## 1. Problem Statement

Analyze

```math
\left(\frac23\right)^n,\qquad \left(\frac32\right)^n,\qquad (-1)^n,\qquad \frac{(-1)^n}{n}.
```

For each sequence, describe the type of behavior and justify your answer.

**What we are looking for:** for each sequence: convergent (to what), divergent to infinity, or divergent by oscillation — with justification.

## 2. Theoretical Background and Concepts

- **Geometric sequence** $`q^n`$:
  - $`\lvert q\rvert<1`$: $`q^n\to0`$;
  - $`q>1`$: $`q^n\to+\infty`$;
  - $`q=-1`$: values $`-1,1,-1,1,\dots`$, no limit.
- **Squeeze theorem:** if $`a_n\le b_n\le c_n`$ and $`a_n,c_n\to L`$, then $`b_n\to L`$.

## 3. Detailed Step-by-Step Solution

### Sequence 1 – $`\left(\frac23\right)^n`$

Since $`0<\frac23<1`$, each term is $`\frac23`$ of the previous one: $`\frac23,\frac49,\frac8{27},\dots`$ — decreasing and positive. **Converges to $`0`$.**

<sub>Explanation: multiplying again and again by a number smaller than 1 makes the terms shrink toward zero.</sub>

### Sequence 2 – $`\left(\frac32\right)^n`$

Since $`\frac32>1`$, the terms grow: $`1.5,\ 2.25,\ 3.375,\dots`$ By Bernoulli's inequality $`\left(1+\frac12\right)^n\ge1+\frac n2\to\infty`$. **Diverges to $`+\infty`$.**

<sub>Explanation: multiplying repeatedly by 1.5 makes the terms grow without bound; Bernoulli's inequality gives a lower bound that already goes to infinity.</sub>

### Sequence 3 – $`(-1)^n`$

Terms: $`-1,\ 1,\ -1,\ 1,\dots`$ The even terms equal $`1`$ and the odd terms equal $`-1`$. Two subsequences with different limits mean that the sequence **has no limit — it diverges by oscillation** (although it is bounded).

<sub>Explanation: the sequence keeps jumping between −1 and 1 and never settles near one number, so it has no limit.</sub>

### Sequence 4 – $`\frac{(-1)^n}{n}`$

Terms: $`-1,\ \frac12,\ -\frac13,\ \frac14,\dots`$ — the sign oscillates, but

```math
-\frac1n\le\frac{(-1)^n}{n}\le\frac1n,\qquad \pm\frac1n\to0.
```

By the squeeze theorem the sequence **converges to $`0`$**.

<sub>Explanation: the sign still switches, but the size of the terms shrinks to zero, so they get squeezed toward 0. Oscillation alone does not prevent convergence.</sub>

### Final Answer

| Sequence | Behavior |
|---|---|
| $`(2/3)^n`$ | converges to $`0`$ (monotone decreasing) |
| $`(3/2)^n`$ | diverges to $`+\infty`$ |
| $`(-1)^n`$ | diverges, oscillates between $`-1`$ and $`1`$ |
| $`(-1)^n/n`$ | converges to $`0`$ (oscillating, squeezed) |

## 4. Verification and Consistency Checks

- $`(2/3)^{10}\approx0.0173`$, $`(3/2)^{10}\approx57.7`$ — consistent with $`0`$ and $`\infty`$. ✔
- $`(-1)^{100}/100=0.01`$, $`(-1)^{101}/101\approx-0.0099`$ — close to $`0`$ on both sides. ✔
- Comparing sequences 3 and 4: both oscillate, but only the amplitude decides convergence. ✔
