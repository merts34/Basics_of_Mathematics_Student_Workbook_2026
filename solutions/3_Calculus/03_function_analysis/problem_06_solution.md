# Problem 6. A Logarithmic Function

## 1. Problem Statement

Analyze the domain, zero, and monotonicity of

```math
f(x)=\ln x-x+1.
```

Explain why the analysis must begin with the domain.

**What we are looking for:** domain, zero, monotonicity, and the role of the domain.

## 2. Theoretical Background and Concepts

- $`\ln x`$ is defined only for $`x>0`$; $`(\ln x)'=\frac1x`$.
- Monotonicity from the sign of $`f'`$ on intervals of the domain.

## 3. Detailed Step-by-Step Solution

### Step 1 – Domain (first!)

$`D_f=(0,\infty)`$.

Why first: every later step (sign of $`f'`$, test points, limits) only makes sense where $`f`$ exists. For instance, $`f'(x)=\frac1x-1`$ is also defined for negative $`x`$ and is negative there — but this says **nothing** about $`f`$, which does not exist for $`x\le0`$. Without the domain we could draw a nonexistent left part of the graph.

<sub>Explanation: the logarithm only exists for positive x, so I first fix where the function lives; otherwise the formulas could suggest behavior on a part of the line where there is no function at all.</sub>

### Step 2 – Derivative and monotonicity

```math
f'(x)=\frac1x-1=\frac{1-x}{x}.
```

On $`(0,\infty)`$ the denominator is positive:

- $`0<x<1`$: $`f'>0`$ → increasing on $`(0,1]`$;
- $`x>1`$: $`f'<0`$ → decreasing on $`[1,\infty)`$.

<sub>Explanation: for positive x the sign of the derivative is the sign of 1 − x: positive before 1, negative after 1.</sub>

### Step 3 – Maximum and zero

Global maximum at $`x=1`$: $`f(1)=\ln1-1+1=0`$.

Since the maximum value is $`0`$, we have $`f(x)\le0`$ everywhere, with equality only at $`x=1`$. So the **only zero is $`x=1`$**, and it touches the axis there.

<sub>Explanation: the highest point of the graph is exactly on the x-axis, so the graph touches the axis once and stays below it everywhere else.</sub>

### Step 4 – Behavior at the ends

$`\lim_{x\to0^+}(\ln x-x+1)=-\infty`$ (vertical asymptote $`x=0`$); $`\lim_{x\to\infty}(\ln x-x+1)=-\infty`$ (the linear term dominates the logarithm).

<sub>Explanation: near 0 the logarithm dives to minus infinity; far to the right, −x grows faster than ln x, so the function also goes to minus infinity.</sub>

### Final Answer

$`D_f=(0,\infty)`$; $`f`$ increases on $`(0,1]`$ and decreases on $`[1,\infty)`$; global maximum $`f(1)=0`$, which is also the only zero. The analysis starts with the domain because the logarithm exists only for $`x>0`$.

## 4. Verification and Consistency Checks

- $`f(e)=1-e+1\approx-0.718<0`$, $`f(\tfrac12)=-\ln2+\tfrac12\approx-0.193<0`$. ✔
- This shows the well-known inequality $`\ln x\le x-1`$ for $`x>0`$ (the tangent line at $`x=1`$ lies above the logarithm). ✔
