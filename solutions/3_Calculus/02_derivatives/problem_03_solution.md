# Problem 3. The Product Rule — Why Is It Needed?

## 1. Problem Statement

For

```math
f(x)=(x^2+1)e^x
```

compute the derivative. Then compare the correct result with the incorrect idea

```math
f'(x)\stackrel{?}{=}(2x)e^x
```

and explain which term is missing.

**What we are looking for:** the correct derivative and an explanation of the mistake.

## 2. Theoretical Background and Concepts

- **Product rule:** $`(uv)'=u'v+uv'`$.
- Both factors change with $`x`$, so both contributions must be counted.
- $`(e^x)'=e^x`$, $`(x^2+1)'=2x`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Identify the factors

```math
u(x)=x^2+1,\quad u'(x)=2x;\qquad v(x)=e^x,\quad v'(x)=e^x.
```

<sub>Explanation: the function is a product of two parts that both depend on x, so I name them and differentiate each.</sub>

### Step 2 – Product rule

```math
f'(x)=u'v+uv'=2x\,e^x+(x^2+1)e^x=e^x(x^2+2x+1)=e^x(x+1)^2.
```

<sub>Explanation: I add "derivative of the first times the second" and "first times derivative of the second", then factor out eˣ and notice a perfect square.</sub>

### Step 3 – What is wrong with $`(2x)e^x`$

The incorrect formula only differentiates the **first** factor and keeps $`e^x`$ fixed: it contains $`u'v`$ but is missing the term

```math
uv'=(x^2+1)e^x,
```

which describes how the product changes because $`e^x`$ changes. The derivative of a product is **not** the product of derivatives, and it is also not "differentiate one factor only".

Concrete check at $`x=0`$: correct $`f'(0)=e^0(0+1)^2=1`$; wrong formula gives $`2\cdot0\cdot e^0=0`$ — it would claim a horizontal tangent, which is false.

<sub>Explanation: both factors are changing, so the product changes for two reasons. The wrong formula forgot the change coming from eˣ, and at x = 0 it would give slope 0 instead of 1.</sub>

### Final Answer

```math
f'(x)=2xe^x+(x^2+1)e^x=e^x(x+1)^2.
```

The incorrect version misses the term $`(x^2+1)e^x`$ coming from the derivative of the second factor.

## 4. Verification and Consistency Checks

- **Difference quotient at $`x=0`$, $`h=0.001`$:** $`\frac{(1.000001)e^{0.001}-1}{0.001}\approx\frac{1.0010015-1}{0.001}\approx1.0`$, matching $`f'(0)=1`$, not $`0`$. ✔
- **Sign check:** $`e^x(x+1)^2\ge0`$, so $`f`$ never decreases; $`f'(-1)=0`$ (horizontal tangent at $`x=-1`$). ✔
