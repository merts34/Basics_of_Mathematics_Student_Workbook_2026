# Problem 11. Derivative from the Definition

## 1. Problem Statement

Using only

```math
f'(x)=\lim_{h\to0}\frac{f(x+h)-f(x)}h,
```

find the derivative of $`f(x)=x^2`$. Compare the result with the power rule and indicate where the limit is used in the calculation.

**What we are looking for:** $`(x^2)'`$ derived from the definition, and the exact moment when the limit is taken.

## 2. Theoretical Background and Concepts

- The **difference quotient** $`\frac{f(x+h)-f(x)}{h}`$ is the slope of the **secant** line through $`(x,f(x))`$ and $`(x+h,f(x+h))`$.
- The derivative is the limit of secant slopes as $`h\to0`$ — the slope of the tangent.
- We may cancel $`h`$ because in a limit $`h\neq0`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Difference quotient

```math
\frac{f(x+h)-f(x)}{h}=\frac{(x+h)^2-x^2}{h}.
```

<sub>Explanation: I substitute f(x) = x² into the definition.</sub>

### Step 2 – Expand

```math
(x+h)^2-x^2=x^2+2xh+h^2-x^2=2xh+h^2.
```

<sub>Explanation: the x² terms cancel, so only terms containing h remain.</sub>

### Step 3 – Cancel $`h`$ (allowed since $`h\neq0`$)

```math
\frac{2xh+h^2}{h}=2x+h.
```

<sub>Explanation: every remaining term has a factor h, which I can cancel because in the limit h is never exactly zero.</sub>

### Step 4 – Take the limit (this is where the limit is used)

```math
f'(x)=\lim_{h\to0}(2x+h)=2x.
```

<sub>Explanation: only now do I let h go to 0; the expression 2x + h becomes 2x. Before this step everything was ordinary algebra.</sub>

### Step 5 – Comparison with the power rule

The power rule gives $`(x^2)'=2x^{2-1}=2x`$ — the same result. The definition shows **where** the rule comes from: the term $`2xh`$ in the expansion survives division by $`h`$, while $`h^2`$ becomes $`h`$ and vanishes in the limit. (In general $`(x+h)^n=x^n+nx^{n-1}h+\dots`$ gives $`nx^{n-1}`$ in the same way.)

<sub>Explanation: the power rule is just a shortcut for this computation; the "2x" is the part of the expansion that is proportional to h.</sub>

### Final Answer

```math
(x^2)'=\lim_{h\to0}\frac{(x+h)^2-x^2}{h}=\lim_{h\to0}(2x+h)=2x,
```

in agreement with the power rule. The limit is used only in the last step, after simplifying the quotient.

## 4. Verification and Consistency Checks

- **Numerical secant slopes at $`x=3`$:** $`h=0.1`$: $`6.1`$; $`h=0.01`$: $`6.01`$; $`h=0.001`$: $`6.001`$ — exactly $`2x+h`$, approaching $`6=2\cdot3`$. ✔
- **Negative $`h`$:** $`h=-0.01`$ gives $`5.99`$, approaching from below — both sides agree, so the limit exists. ✔
