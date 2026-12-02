# Problem 15. Recovering a Function from Its Derivative and a Condition

## 1. Problem Statement

The function $`F`$ satisfies

```math
F'(x)=2xe^{x^2}\qquad\text{and}\qquad F(0)=3.
```

1. Recognize the method needed to find the function $`F`$.
2. Determine the entire family of functions with the given derivative.
3. Use the condition $`F(0)=3`$ to determine the correct constant.
4. Verify the final result by differentiation and substitution of $`x=0`$.

**What we are looking for:** the method, the general antiderivative, the particular solution, and checks.

## 2. Theoretical Background and Concepts

- $`F`$ is an antiderivative of $`2xe^{x^2}`$: $`F(x)=\int2xe^{x^2}dx`$.
- The family of antiderivatives contains a constant $`C`$; an **initial condition** fixes it.

## 3. Detailed Step-by-Step Solution

### Step 1 – Method

**Substitution** $`u=x^2`$: the integrand contains $`e^{x^2}`$ (inner function $`x^2`$) multiplied by $`2x`$, which is exactly $`u'`$ (as in Problems 4 and 5).

<sub>Explanation: I see e to the x² and next to it 2x, the derivative of x², which is the typical substitution pattern.</sub>

### Step 2 – Family of antiderivatives

$`du=2x\,dx`$:

```math
\int2xe^{x^2}\,dx=\int e^u\,du=e^u+C=e^{x^2}+C.
```

All functions with the given derivative: $`F(x)=e^{x^2}+C`$, $`C\in\mathbb R`$.

<sub>Explanation: after substitution the integral is just e to the u; then I put x² back.</sub>

### Step 3 – Using $`F(0)=3`$

```math
F(0)=e^0+C=1+C=3\quad\Longrightarrow\quad C=2.
```

```math
F(x)=e^{x^2}+2.
```

<sub>Explanation: the condition says that at x = 0 the function equals 3; since e⁰ = 1, the constant must be 2.</sub>

### Step 4 – Verification

- Derivative: $`\left(e^{x^2}+2\right)'=e^{x^2}\cdot2x=2xe^{x^2}`$ ✔.
- Condition: $`F(0)=e^0+2=3`$ ✔.

<sub>Explanation: both requirements are satisfied: the derivative is right and the value at 0 is 3.</sub>

### Final Answer

Method: substitution $`u=x^2`$. Family: $`F(x)=e^{x^2}+C`$. With $`F(0)=3`$:

```math
F(x)=e^{x^2}+2.
```

## 4. Verification and Consistency Checks

- Checks in Step 4. ✔
- **Uniqueness:** two functions with the same derivative on $`\mathbb R`$ differ by a constant; the condition $`F(0)=3`$ fixes that constant, so this $`F`$ is the only solution. ✔
- **Connection with Problem 5:** $`\int xe^{x^2}dx=\frac12e^{x^2}+C`$; doubling the integrand doubles the antiderivative. ✔
