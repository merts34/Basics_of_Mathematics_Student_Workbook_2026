# Problem 11. Choose the Method First

## 1. Problem Statement

For each integral, first write which method you choose and how you recognize it, and then compute:

1. $`\int\sin(3x)\,dx`$,
2. $`\int x\ln x\,dx`$,
3. $`\int\frac{x}{\sqrt{x^2+1}}\,dx`$.

**What we are looking for:** for each integral: the chosen method with justification, and the result.

## 2. Theoretical Background and Concepts

- **Substitution** — the integrand contains an inner function together with (a multiple of) its derivative.
- **Integration by parts** $`\int uv'=uv-\int u'v`$ — a product of two different types of functions, where differentiating one factor simplifies it.

## 3. Detailed Step-by-Step Solution

### Integral 1 – $`\int\sin(3x)\,dx`$

**Method:** simple (linear) substitution $`u=3x`$, $`du=3\,dx`$. Recognition: a basic function ($`\sin`$) of a linear inner function.

```math
\int\sin(3x)\,dx=\frac13\int\sin u\,du=-\frac13\cos u+C=-\frac13\cos(3x)+C.
```

Check: $`\left(-\frac13\cos3x\right)'=-\frac13\cdot(-\sin3x)\cdot3=\sin3x`$ ✔.

<sub>Explanation: the inside 3x changes three times faster than x, so the antiderivative needs the factor 1/3 to compensate.</sub>

### Integral 2 – $`\int x\ln x\,dx`$ ($`x>0`$)

**Method:** integration by parts. Recognition: product of a polynomial and a logarithm; $`\ln x`$ becomes simpler after differentiation ($`\frac1x`$), while $`x`$ is easy to integrate. Choose $`u=\ln x`$, $`v'=x`$ → $`u'=\frac1x`$, $`v=\frac{x^2}{2}`$.

```math
\int x\ln x\,dx=\frac{x^2}{2}\ln x-\int\frac{x^2}{2}\cdot\frac1x\,dx=\frac{x^2}{2}\ln x-\frac{x^2}{4}+C.
```

Check: $`\left(\frac{x^2}{2}\ln x-\frac{x^2}{4}\right)'=x\ln x+\frac x2-\frac x2=x\ln x`$ ✔.

<sub>Explanation: here I differentiate the logarithm (it turns into 1/x and disappears against x²) and integrate x; choosing the other way round would require integrating ln x, which is harder.</sub>

### Integral 3 – $`\int\frac{x}{\sqrt{x^2+1}}\,dx`$

**Method:** substitution $`u=x^2+1`$, $`du=2x\,dx`$. Recognition: inner function $`x^2+1`$ under the root, and its derivative (up to the factor 2) in the numerator.

```math
\int\frac{x}{\sqrt{x^2+1}}\,dx=\frac12\int u^{-1/2}\,du=\frac12\cdot2u^{1/2}+C=\sqrt{x^2+1}+C.
```

Check: $`\left(\sqrt{x^2+1}\right)'=\frac{2x}{2\sqrt{x^2+1}}=\frac{x}{\sqrt{x^2+1}}`$ ✔.

<sub>Explanation: the numerator x is half of the derivative of x² + 1, so after substitution I get ½ times u to the −½, whose antiderivative is √u.</sub>

### Final Answer

| Integral | Method | Result |
|---|---|---|
| $`\int\sin3x\,dx`$ | substitution $`u=3x`$ | $`-\frac13\cos3x+C`$ |
| $`\int x\ln x\,dx`$ | by parts, $`u=\ln x`$ | $`\frac{x^2}{2}\ln x-\frac{x^2}{4}+C`$ |
| $`\int\frac{x}{\sqrt{x^2+1}}dx`$ | substitution $`u=x^2+1`$ | $`\sqrt{x^2+1}+C`$ |

## 4. Verification and Consistency Checks

- All three results were verified by differentiation above. ✔
- **Definite check for 2:** $`\int_1^ex\ln x\,dx=\left(\frac{e^2}{2}-\frac{e^2}{4}\right)-\left(0-\frac14\right)=\frac{e^2+1}{4}\approx2.097`$; midpoint rule with 4 subintervals gives $`\approx2.09`$. ✔
