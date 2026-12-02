# Problem 5. The Same Substitution in a Different Context

## 1. Problem Statement

Compute

```math
\int xe^{x^2}\,dx.
```

First compare the structure with Problem 4 and explain what is common despite the different appearance of the function.

**What we are looking for:** the structural similarity with Problem 4 and the antiderivative.

## 2. Theoretical Background and Concepts

- Substitution works whenever the integrand is (function of $`u`$) × (derivative of $`u`$), possibly up to a **constant factor**.
- $`\int e^u\,du=e^u+C`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Comparison with Problem 4

| | Problem 4 | Problem 5 |
|---|---|---|
| inner function $`u`$ | $`x^2+1`$ | $`x^2`$ |
| outer function | $`u^4`$ | $`e^u`$ |
| factor present | $`2x=u'`$ | $`x=\tfrac12u'`$ |

The **common structure**: an inner function of $`x^2`$ type, and next to it (a multiple of) its derivative $`2x`$. The type of the outer function (power or exponential) does not matter.

<sub>Explanation: both integrals have the same skeleton: something applied to x², multiplied by x. That x is, up to the factor 2, the derivative of x², which is what substitution needs.</sub>

### Step 2 – Substitution

$`u=x^2`$, $`du=2x\,dx`$, so $`x\,dx=\frac12du`$:

```math
\int xe^{x^2}\,dx=\int e^u\cdot\tfrac12\,du=\tfrac12e^u+C=\tfrac12e^{x^2}+C.
```

<sub>Explanation: the integral has x dx instead of 2x dx, so I compensate with the factor ½.</sub>

### Step 3 – Verification

```math
\left(\tfrac12e^{x^2}\right)'=\tfrac12e^{x^2}\cdot2x=xe^{x^2}. \ ✔
```

<sub>Explanation: the chain rule produces 2x, which cancels the ½.</sub>

### Final Answer

```math
\int xe^{x^2}\,dx=\frac12e^{x^2}+C.
```

The method is recognized by the structure "function of $`x^2`$ times $`x`$", exactly as in Problem 4.

## 4. Verification and Consistency Checks

- Derivative check in Step 3. ✔
- **Definite integral:** $`\int_0^1xe^{x^2}dx=\tfrac12(e-1)\approx0.859`$; midpoint rule with 4 intervals gives $`\approx0.84`$ (slightly low because the integrand is convex). ✔
