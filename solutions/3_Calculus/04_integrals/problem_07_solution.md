# Problem 7. Integration by Parts as Reversing the Product Rule

## 1. Problem Statement

Compute

```math
\int xe^x\,dx.
```

First write the product differentiation rule and, on that basis, explain the meaning of the integration-by-parts formula. Verify the result by differentiation.

**What we are looking for:** the derivation of the formula from the product rule, the antiderivative, and a check.

## 2. Theoretical Background and Concepts

- **Product rule:** $`(uv)'=u'v+uv'`$.
- Integrating both sides: $`uv=\int u'v\,dx+\int uv'\,dx`$, hence
  $`\displaystyle\int uv'\,dx=uv-\int u'v\,dx.`$
- Meaning: if one part of a product is easy to integrate ($`v'`$) and the other becomes simpler after differentiation ($`u`$), we can trade the integral for an easier one.

## 3. Detailed Step-by-Step Solution

### Step 1 – Choice of parts

```math
u=x\ \Rightarrow\ u'=1,\qquad v'=e^x\ \Rightarrow\ v=e^x.
```

<sub>Explanation: differentiating x makes it simply 1, and eˣ is easy to integrate, so this choice simplifies the problem.</sub>

### Step 2 – Apply the formula

```math
\int xe^x\,dx=xe^x-\int1\cdot e^x\,dx=xe^x-e^x+C=e^x(x-1)+C.
```

<sub>Explanation: the formula gives "u times v" minus a new integral, and the new integral is just the integral of eˣ.</sub>

### Step 3 – Verification by differentiation

```math
\left(e^x(x-1)\right)'=e^x(x-1)+e^x\cdot1=xe^x. \ ✔
```

<sub>Explanation: by the product rule the derivative is eˣ(x − 1) + eˣ = x eˣ, which is the integrand.</sub>

### Final Answer

```math
\int xe^x\,dx=e^x(x-1)+C.
```

Integration by parts is the product rule written in integral form: it moves the derivative from one factor to the other.

## 4. Verification and Consistency Checks

- Step 3 confirms the result. ✔
- **Definite integral:** $`\int_0^1xe^xdx=[e^x(x-1)]_0^1=0-(-1)=1`$. Numerically, the midpoint rule with 4 subintervals gives $`\approx0.988`$. ✔
