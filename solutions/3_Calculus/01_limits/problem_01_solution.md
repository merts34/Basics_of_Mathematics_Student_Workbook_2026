# Exercise 1. Dominant Terms in a Sequence

## 1. Problem Statement

Compute

```math
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}.
```

Explain why the highest-degree terms determine the result.

**What we are looking for:** the limit of the sequence and an explanation of the role of the leading terms.

## 2. Theoretical Background and Concepts

- For large $`n`$, a polynomial behaves like its **highest-degree (dominant) term**: the other terms become negligible in comparison.
- Technique: divide the numerator and the denominator by the highest power of $`n`$ appearing in the denominator (here $`n^2`$). Then use $`\lim_{n\to\infty}\frac{1}{n^k}=0`$ for $`k>0`$ and the limit laws for sums and quotients.

## 3. Detailed Step-by-Step Solution

### Step 1 – Dividing by $`n^2`$

```math
\frac{4n^2-3n+1}{2n^2+5n-7}=\frac{4-\frac3n+\frac1{n^2}}{2+\frac5n-\frac7{n^2}}.
```

<sub>Explanation: dividing the top and the bottom by the same number n² does not change the fraction, but it turns every term except the leading ones into something that goes to zero.</sub>

### Step 2 – Limits of the small terms

```math
\frac3n\to0,\qquad \frac1{n^2}\to0,\qquad \frac5n\to0,\qquad \frac7{n^2}\to0\qquad(n\to\infty).
```

<sub>Explanation: a fixed number divided by a growing power of n becomes as small as we like.</sub>

### Step 3 – The limit

```math
\lim_{n\to\infty}\frac{4-\frac3n+\frac1{n^2}}{2+\frac5n-\frac7{n^2}}=\frac{4-0+0}{2+0-0}=\frac42=2.
```

<sub>Explanation: the numerator tends to 4 and the denominator to 2 (which is not zero), so the quotient tends to 4/2 = 2.</sub>

### Step 4 – Why the leading terms decide

For large $`n`$, the term $`4n^2`$ is much larger than $`-3n+1`$, and $`2n^2`$ is much larger than $`5n-7`$. For example, for $`n=1000`$: $`4n^2=4\,000\,000`$ while $`3n=3000`$ — less than $`0.1\%`$ of it. So the fraction is approximately $`\frac{4n^2}{2n^2}=2`$, and the relative error goes to zero as $`n`$ grows. Only the ratio of the leading coefficients survives.

<sub>Explanation: when n is huge, the n² terms are so much bigger than the others that the lower terms hardly matter; the fraction behaves like 4n² over 2n², which is 2.</sub>

### Final Answer

```math
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}=2.
```

The limit is the ratio of the leading coefficients $`4/2`$, because for large $`n`$ the lower-degree terms are negligible compared with $`n^2`$.

## 4. Verification and Consistency Checks

Values of the sequence:

| $`n`$ | 10 | 100 | 1000 | $`10^6`$ |
|---|---|---|---|---|
| $`a_n`$ | 1.5267 | 1.9373 | 1.9935 | 1.999994 |

The terms approach $`2`$, consistent with the result (this supports, but does not prove, the limit; the proof is Steps 1–3).
