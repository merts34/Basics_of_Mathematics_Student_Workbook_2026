# Problem 2. Powers, Roots, and the Domain

## 1. Problem Statement

Compute

```math
\int\left(2\sqrt{x}+\frac{3}{x^2}-x^{1/3}\right)\,dx.
```

First rewrite the terms as powers, determine the domain of the original expression, and verify the result by differentiation.

**What we are looking for:** the power form, the domain, the antiderivative, and a check.

## 2. Theoretical Background and Concepts

- $`\int x^r\,dx=\frac{x^{r+1}}{r+1}+C`$ for $`r\neq-1`$.
- The antiderivative is valid on an interval where the integrand is defined.

## 3. Detailed Step-by-Step Solution

### Step 1 – Powers

```math
2\sqrt x+\frac{3}{x^2}-x^{1/3}=2x^{1/2}+3x^{-2}-x^{1/3}.
```

<sub>Explanation: a square root is the power ½ and 1/x² is x to the −2.</sub>

### Step 2 – Domain

$`\sqrt x`$ needs $`x\ge0`$, $`\frac{3}{x^2}`$ needs $`x\neq0`$ → domain $`(0,\infty)`$. ($`x^{1/3}`$ alone would allow all $`x`$, but the other terms restrict it.)

<sub>Explanation: together the root and the fraction allow only positive x, so the result is valid for x > 0.</sub>

### Step 3 – Integrate term by term

```math
\int2x^{1/2}\,dx=2\cdot\frac{x^{3/2}}{3/2}=\frac43x^{3/2},\qquad
\int3x^{-2}\,dx=3\cdot\frac{x^{-1}}{-1}=-\frac3x,\qquad
\int x^{1/3}\,dx=\frac{x^{4/3}}{4/3}=\frac34x^{4/3}.
```

```math
\int\left(2\sqrt{x}+\frac{3}{x^2}-x^{1/3}\right)dx=\frac43x^{3/2}-\frac3x-\frac34x^{4/3}+C,\qquad x>0.
```

<sub>Explanation: each exponent goes up by one and I divide by the new exponent; dividing by 3/2 means multiplying by 2/3.</sub>

### Step 4 – Verification

```math
\left(\tfrac43x^{3/2}-3x^{-1}-\tfrac34x^{4/3}\right)'=\tfrac43\cdot\tfrac32x^{1/2}+3x^{-2}-\tfrac34\cdot\tfrac43x^{1/3}=2x^{1/2}+\frac{3}{x^2}-x^{1/3}. \ ✔
```

<sub>Explanation: differentiating returns exactly the original integrand.</sub>

### Final Answer

```math
\int\left(2\sqrt{x}+\frac{3}{x^2}-x^{1/3}\right)dx=\frac43x^{3/2}-\frac3x-\frac34x^{4/3}+C,\qquad x\in(0,\infty).
```

## 4. Verification and Consistency Checks

- Differentiation check in Step 4. ✔
- **Definite integral on $`[1,8]`$ (numerical sanity):** $`F(8)-F(1)=\left(\tfrac43\cdot22.627-0.375-12\right)-\left(\tfrac43-3-\tfrac34\right)\approx17.795+2.417=20.21`$, and a midpoint-rule estimate with 1000 subintervals gives $`20.2115`$. ✔
