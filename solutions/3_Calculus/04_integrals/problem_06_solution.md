# Problem 6. When Does a Logarithm Appear from an Integral?

## 1. Problem Statement

Compute

```math
\int\frac{2x}{x^2+5}\,dx.
```

Identify the denominator as a candidate for substitution, compare the numerator with its derivative, and explain the source of the logarithm in the result.

**What we are looking for:** the substitution, the antiderivative, and why a logarithm appears.

## 2. Theoretical Background and Concepts

- $`\int\frac1u\,du=\ln\lvert u\rvert+C`$, because $`(\ln\lvert u\rvert)'=\frac1u`$.
- **Pattern:** $`\displaystyle\int\frac{g'(x)}{g(x)}\,dx=\ln\lvert g(x)\rvert+C`$ ("derivative of the denominator over the denominator").

## 3. Detailed Step-by-Step Solution

### Step 1 – Candidate and comparison

$`u=x^2+5`$ (the denominator), $`u'=2x`$ — **exactly the numerator**.

<sub>Explanation: the derivative of the bottom is 2x, which is precisely the top; that's the "derivative over function" pattern.</sub>

### Step 2 – Substitution

$`du=2x\,dx`$:

```math
\int\frac{2x}{x^2+5}\,dx=\int\frac{du}{u}=\ln\lvert u\rvert+C=\ln(x^2+5)+C.
```

The absolute value can be dropped because $`x^2+5>0`$.

<sub>Explanation: after the substitution only 1/u remains, whose antiderivative is the logarithm; since x² + 5 is always positive, no absolute value is needed.</sub>

### Step 3 – Source of the logarithm

The power rule $`\int u^n\,du=\frac{u^{n+1}}{n+1}`$ fails for $`n=-1`$ (division by zero). The function whose derivative is $`u^{-1}=\frac1u`$ is $`\ln u`$. So whenever substitution reduces an integral to $`\int\frac{du}{u}`$ — i.e. the numerator is the derivative of the denominator — the result is a logarithm of the denominator.

<sub>Explanation: 1/u is the one power that the usual power rule can't handle; its antiderivative is the logarithm, and that's exactly what we get here.</sub>

### Step 4 – Verification

```math
\left(\ln(x^2+5)\right)'=\frac{1}{x^2+5}\cdot2x=\frac{2x}{x^2+5}. \ ✔
```

<sub>Explanation: the chain rule gives back the original fraction.</sub>

### Final Answer

```math
\int\frac{2x}{x^2+5}\,dx=\ln(x^2+5)+C.
```

## 4. Verification and Consistency Checks

- Derivative check in Step 4. ✔
- **Definite integral:** $`\int_0^2\frac{2x}{x^2+5}dx=\ln9-\ln5=\ln1.8\approx0.588`$; midpoint rule with 4 subintervals gives $`\approx0.59`$. ✔
