# Problem 12. Several Rules at Once

## 1. Problem Statement

For

```math
f(x)=(x^2+1)^3e^x
```

compute the derivative. Before calculating, write down a plan: which rule applies to the whole expression and which rule applies to one of its factors. Finally, organize the result by factoring out common factors.

**What we are looking for:** a plan, the derivative, and a factored final form.

## 2. Theoretical Background and Concepts

- **Product rule** $`(uv)'=u'v+uv'`$ — for the whole expression.
- **Chain rule** $`\big(g(h(x))\big)'=g'(h(x))h'(x)`$ — for the factor $`(x^2+1)^3`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Plan

- The **whole** expression is a **product** $`u\cdot v`$ with $`u=(x^2+1)^3`$ and $`v=e^x`$ → product rule.
- The factor $`u`$ is a **composition** (cube of $`x^2+1`$) → chain rule to find $`u'`$.
- $`v=e^x`$ is its own derivative.

<sub>Explanation: first I decide the structure: the last operation is multiplication, so the product rule comes first; one of the factors is a power of an inner function, so it needs the chain rule.</sub>

### Step 2 – Derivative of $`u`$ (chain rule)

```math
u'=3(x^2+1)^2\cdot2x=6x(x^2+1)^2.
```

<sub>Explanation: the outer cube gives 3(...)², and the inside x² + 1 gives the factor 2x.</sub>

### Step 3 – Product rule

```math
f'(x)=u'v+uv'=6x(x^2+1)^2e^x+(x^2+1)^3e^x.
```

<sub>Explanation: derivative of the first times the second, plus the first times the derivative of the second (eˣ).</sub>

### Step 4 – Factor out common factors

Both terms contain $`(x^2+1)^2e^x`$:

```math
f'(x)=(x^2+1)^2e^x\big[6x+(x^2+1)\big]=(x^2+1)^2e^x\,(x^2+6x+1).
```

<sub>Explanation: I take out the common part (x² + 1)² eˣ; what remains in the bracket is 6x plus (x² + 1).</sub>

### Final Answer

```math
f'(x)=(x^2+1)^2e^x\,(x^2+6x+1).
```

## 4. Verification and Consistency Checks

- **At $`x=0`$:** formula gives $`1\cdot1\cdot1=1`$. Difference quotient: $`\frac{f(0.001)-f(0)}{0.001}=\frac{(1.000001)^3e^{0.001}-1}{0.001}\approx1.0035\approx1`$. ✔
- **Sign information:** $`(x^2+1)^2e^x>0`$, so the sign of $`f'`$ is the sign of $`x^2+6x+1`$, with zeros $`x=-3\pm2\sqrt2`$ — the factored form makes this analysis easy. ✔
