# Exercise 8. A Square Root in a Function Limit

## 1. Problem Statement

Compute

```math
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}
```

by rationalizing the numerator. Compare the idea with Exercise 3 involving a sequence.

**What we are looking for:** the limit, computed with the conjugate, and a comparison with Exercise 3.

## 2. Theoretical Background and Concepts

- Substitution $`x=4`$ gives $`\frac{0}{0}`$ — indeterminate.
- **Rationalizing:** multiply by the conjugate $`\sqrt x+2`$; then $`(\sqrt x-2)(\sqrt x+2)=x-4`$ (difference of squares), which cancels with the denominator.

## 3. Detailed Step-by-Step Solution

### Step 1 – Multiply by the conjugate

```math
\frac{\sqrt{x}-2}{x-4}\cdot\frac{\sqrt{x}+2}{\sqrt{x}+2}=\frac{x-4}{(x-4)(\sqrt{x}+2)}.
```

<sub>Explanation: multiplying the top and bottom by √x + 2 turns the top into x − 4, using the difference of squares.</sub>

### Step 2 – Cancel for $`x\neq4`$

```math
\frac{x-4}{(x-4)(\sqrt{x}+2)}=\frac{1}{\sqrt{x}+2}.
```

<sub>Explanation: near 4 but not equal to 4, x − 4 is nonzero, so it cancels.</sub>

### Step 3 – Limit

```math
\lim_{x\to4}\frac{1}{\sqrt{x}+2}=\frac{1}{2+2}=\frac14.
```

<sub>Explanation: now I can substitute x = 4 because the denominator is 4, not 0.</sub>

### Step 4 – Comparison with Exercise 3

In both exercises the difficulty comes from a **difference involving a square root**, and the conjugate turns it into a difference of squares, which removes the root:

- Exercise 3 (sequence, $`n\to\infty`$): form $`\infty-\infty`$, conjugate gives $`\frac{5n}{\sqrt{n^2+5n}+n}`$;
- Exercise 8 (function, $`x\to4`$): form $`\frac00`$, conjugate makes the factor $`x-4`$ appear and cancel.

The **same algebraic tool** works for both kinds of limits; only the type of indeterminate form is different.

<sub>Explanation: the trick is identical in both exercises: multiply by the conjugate to get rid of the square root. It works whether we go to infinity or to a point.</sub>

### Final Answer

```math
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}=\frac14.
```

## 4. Verification and Consistency Checks

| $`x`$ | 3.9 | 3.99 | 3.999 | 4.001 | 4.01 | 4.1 |
|---|---|---|---|---|---|---|
| value | 0.251582 | 0.250156 | 0.250016 | 0.249984 | 0.249844 | 0.248457 |

Values from both sides approach $`0.25`$. ✔ Also, this limit equals the derivative of $`\sqrt x`$ at $`4`$: $`\frac{1}{2\sqrt4}=\frac14`$. ✔
