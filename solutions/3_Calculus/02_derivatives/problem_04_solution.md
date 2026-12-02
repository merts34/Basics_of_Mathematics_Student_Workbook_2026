# Problem 4. A Quotient and Domain Control

## 1. Problem Statement

For

```math
f(x)=\frac{x^2+1}{x-1}
```

determine the domain, compute the derivative, simplify the result, and explain why the restriction $`x\neq1`$ remains important.

**What we are looking for:** the domain, the simplified derivative, and the role of $`x\neq1`$.

## 2. Theoretical Background and Concepts

- **Quotient rule:** $`\left(\dfrac uv\right)'=\dfrac{u'v-uv'}{v^2}`$, valid where $`v\neq0`$.
- A derivative can exist only at points where the function itself is defined.

## 3. Detailed Step-by-Step Solution

### Step 1 – Domain

$`x-1\neq0\Rightarrow D_f=\mathbb R\setminus\{1\}`$.

<sub>Explanation: the denominator cannot be zero, so x = 1 is excluded.</sub>

### Step 2 – Quotient rule

$`u=x^2+1`$, $`u'=2x`$; $`v=x-1`$, $`v'=1`$:

```math
f'(x)=\frac{2x(x-1)-(x^2+1)\cdot1}{(x-1)^2}.
```

<sub>Explanation: derivative of the top times the bottom, minus the top times derivative of the bottom, all over the bottom squared.</sub>

### Step 3 – Simplify

```math
f'(x)=\frac{2x^2-2x-x^2-1}{(x-1)^2}=\frac{x^2-2x-1}{(x-1)^2},\qquad x\neq1.
```

<sub>Explanation: I expand 2x(x − 1) and subtract x² + 1; the denominator stays as a square.</sub>

### Step 4 – Why $`x\neq1`$ still matters

- At $`x=1`$ the function is not defined, so there is no point on the graph and no tangent — the derivative cannot exist there.
- The simplified formula still has $`(x-1)^2`$ in the denominator; at $`x=1`$ it would mean division by zero.
- Geometrically, $`x=1`$ is a **vertical asymptote**: $`f(x)\to\pm\infty`$ there, so the domain splits into two separate intervals $`(-\infty,1)`$ and $`(1,\infty)`$, and any analysis (monotonicity etc.) must be done separately on each.

<sub>Explanation: simplifying the formula does not remove the forbidden point. At x = 1 the graph breaks into two pieces, so neither the function nor its derivative exists there.</sub>

### Final Answer

```math
D_f=\mathbb R\setminus\{1\},\qquad f'(x)=\frac{x^2-2x-1}{(x-1)^2}\quad(x\neq1).
```

## 4. Verification and Consistency Checks

- **Alternative form:** $`f(x)=x+1+\frac{2}{x-1}`$ (polynomial division), so $`f'(x)=1-\frac{2}{(x-1)^2}=\frac{(x-1)^2-2}{(x-1)^2}=\frac{x^2-2x-1}{(x-1)^2}`$. ✔
- **Value at $`x=2`$:** $`f'(2)=\frac{4-4-1}{1}=-1`$; difference quotient $`\frac{f(2.001)-f(2)}{0.001}=\frac{4.999002-5}{0.001}\approx-0.998`$. ✔
