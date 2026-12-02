# Problem 4. Substitution as Reversing the Chain Rule

## 1. Problem Statement

Compute

```math
\int 2x(x^2+1)^4\,dx.
```

Before calculating, identify a candidate for the new variable $`u`$ and show that its derivative appears in the integral. Finally, verify the result by differentiation.

**What we are looking for:** the choice of $`u`$, the antiderivative, and a check.

## 2. Theoretical Background and Concepts

- **Substitution:** if the integrand has the form $`g(u(x))\cdot u'(x)`$, then with $`u=u(x)`$, $`du=u'(x)\,dx`$:
  $`\displaystyle\int g(u(x))\,u'(x)\,dx=\int g(u)\,du`$.
- It is the **chain rule read backwards**: $`\big(G(u(x))\big)'=g(u(x))u'(x)`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Choosing $`u`$

Inner function: $`u=x^2+1`$. Its derivative $`u'=2x`$ is **exactly** the other factor in the integral:

```math
du=2x\,dx.
```

<sub>Explanation: the expression inside the 4th power is x² + 1, and its derivative 2x is sitting right next to it; that's the sign that substitution will work.</sub>

### Step 2 – Substitute

```math
\int(x^2+1)^4\cdot2x\,dx=\int u^4\,du=\frac{u^5}{5}+C.
```

<sub>Explanation: replacing x² + 1 by u and 2x dx by du turns the integral into a simple power.</sub>

### Step 3 – Back to $`x`$

```math
\int 2x(x^2+1)^4\,dx=\frac{(x^2+1)^5}{5}+C.
```

<sub>Explanation: I put x² + 1 back in place of u.</sub>

### Step 4 – Verification

```math
\left(\frac{(x^2+1)^5}{5}\right)'=\frac{5(x^2+1)^4\cdot2x}{5}=2x(x^2+1)^4. \ ✔
```

<sub>Explanation: by the chain rule the derivative brings back both the 4th power and the factor 2x, so the result is correct.</sub>

### Final Answer

```math
\int 2x(x^2+1)^4\,dx=\frac{(x^2+1)^5}{5}+C.
```

## 4. Verification and Consistency Checks

- Derivative check in Step 4. ✔
- **Definite integral:** $`\int_0^1 2x(x^2+1)^4dx=\frac{2^5-1}{5}=\frac{31}{5}=6.2`$; with the substitution limits $`u\in[1,2]`$: $`\int_1^2u^4du=\frac{32-1}{5}=6.2`$. ✔
