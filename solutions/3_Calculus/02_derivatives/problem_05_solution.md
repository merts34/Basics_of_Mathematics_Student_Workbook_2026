# Problem 5. The Chain Rule as Working Through Layers

## 1. Problem Statement

For

```math
f(x)=(3x^2-2x+1)^5
```

identify the inner and outer functions, compute their derivatives, and combine the result according to the chain rule. Explain the origin of the additional factor.

**What we are looking for:** the decomposition into inner/outer functions, the derivative, and the meaning of the extra factor.

## 2. Theoretical Background and Concepts

- **Chain rule:** if $`f(x)=g(h(x))`$, then $`f'(x)=g'(h(x))\cdot h'(x)`$.
- The outer function is the "last operation" performed; the inner function is what is plugged into it.

## 3. Detailed Step-by-Step Solution

### Step 1 – Layers

```math
\text{inner: } h(x)=3x^2-2x+1,\qquad \text{outer: } g(u)=u^5.
```

<sub>Explanation: to compute f, I first compute the polynomial (inner) and then raise it to the fifth power (outer).</sub>

### Step 2 – Derivatives of the layers

```math
g'(u)=5u^4,\qquad h'(x)=6x-2.
```

<sub>Explanation: each layer is differentiated separately with the power rule.</sub>

### Step 3 – Combine

```math
f'(x)=g'(h(x))\cdot h'(x)=5(3x^2-2x+1)^4\,(6x-2)=10(3x-1)(3x^2-2x+1)^4.
```

<sub>Explanation: I differentiate the outer power while keeping the inside unchanged, then multiply by the derivative of the inside.</sub>

### Step 4 – Origin of the extra factor $`(6x-2)`$

The outer derivative $`5u^4`$ tells how fast $`u^5`$ changes **per unit change of $`u`$**. But $`u`$ itself changes with $`x`$ at the rate $`h'(x)=6x-2`$. Rates multiply: (change of $`f`$ per unit of $`u`$) × (change of $`u`$ per unit of $`x`$). Writing just $`5(3x^2-2x+1)^4`$ would treat the inside as if it changed like $`x`$ itself, which is false.

<sub>Explanation: the outer layer reacts to changes of the inside, and the inside reacts to changes of x. To get the total rate, I multiply the two rates; that is where (6x − 2) comes from.</sub>

### Final Answer

```math
f'(x)=5(3x^2-2x+1)^4(6x-2)=10(3x-1)(3x^2-2x+1)^4.
```

## 4. Verification and Consistency Checks

- **At $`x=0`$:** $`f'(0)=5\cdot1^4\cdot(-2)=-10`$. Difference quotient: $`f(0.001)=(0.998003)^5\approx0.990055`$, so $`\frac{0.990055-1}{0.001}\approx-9.95\approx-10`$. ✔
- **Zero of the derivative:** $`f'(x)=0`$ at $`x=\frac13`$, which is exactly where the inner parabola has its minimum ($`h'(\frac13)=0`$); the inner function is always positive, so $`(\dots)^4>0`$. ✔
