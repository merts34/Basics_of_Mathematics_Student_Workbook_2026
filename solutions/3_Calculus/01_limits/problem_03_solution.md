# Exercise 3. A Square Root and Removing an Indeterminate Form

## 1. Problem Statement

Compute

```math
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right).
```

Use the conjugate expression and explain why this transformation removes the difficulty.

**What we are looking for:** the limit, computed with the conjugate, and an explanation of why it works.

## 2. Theoretical Background and Concepts

- Both $`\sqrt{n^2+5n}`$ and $`n`$ tend to $`\infty`$, so we have the **indeterminate form** $`\infty-\infty`$: the result depends on how fast each term grows.
- **Conjugate:** $`(\sqrt A-B)(\sqrt A+B)=A-B^2`$ (difference of squares). Multiplying and dividing by $`\sqrt A+B`$ removes the root from the difference.

## 3. Detailed Step-by-Step Solution

### Step 1 – Multiply by the conjugate

```math
\sqrt{n^2+5n}-n=\frac{\left(\sqrt{n^2+5n}-n\right)\left(\sqrt{n^2+5n}+n\right)}{\sqrt{n^2+5n}+n}=\frac{(n^2+5n)-n^2}{\sqrt{n^2+5n}+n}=\frac{5n}{\sqrt{n^2+5n}+n}.
```

<sub>Explanation: I multiply the top and bottom by the same expression with a plus sign. The difference of squares cancels the n², leaving only 5n on top.</sub>

### Step 2 – Divide by $`n`$

For $`n>0`$, $`\sqrt{n^2+5n}=n\sqrt{1+\frac5n}`$, so

```math
\frac{5n}{n\sqrt{1+\frac5n}+n}=\frac{5}{\sqrt{1+\frac5n}+1}.
```

<sub>Explanation: I take n out of the square root (as n²) and cancel n from the top and bottom.</sub>

### Step 3 – Limit

```math
\lim_{n\to\infty}\frac{5}{\sqrt{1+\frac5n}+1}=\frac{5}{\sqrt{1}+1}=\frac52.
```

<sub>Explanation: 5/n goes to 0, so the square root tends to 1 and the denominator to 2.</sub>

### Step 4 – Why the conjugate helps

In the original form we subtract two huge, almost equal numbers; their difference cannot be read off directly ($`\infty-\infty`$). After multiplying by the conjugate, the subtraction becomes $`(n^2+5n)-n^2=5n`$, which is exact, and the expression turns into a quotient of the form $`\frac{\infty}{\infty}`$ that we can handle with dominant terms (as in Exercise 1).

<sub>Explanation: the conjugate turns an impossible "huge minus huge" into a fraction where the leading terms can be compared, which is a familiar situation.</sub>

### Final Answer

```math
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right)=\frac52.
```

## 4. Verification and Consistency Checks

- $`n=100`$: $`\sqrt{10500}-100\approx102.4695-100=2.4695`$; $`n=10\,000`$: $`\approx2.4997`$. Values approach $`2.5`$. ✔
- Approximation check: $`\sqrt{n^2+5n}=n\sqrt{1+\frac5n}\approx n\left(1+\frac{5}{2n}\right)=n+\frac52`$, giving the same limit. ✔
