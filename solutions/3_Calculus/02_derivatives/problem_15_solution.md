# Problem 15. The Difference Quotient as a Check of the Derivative

## 1. Problem Statement

Choose one function from the problem set and a point $`x_0`$ at which the derivative exists. Compute $`f'(x_0)`$ exactly, and then calculate

```math
\frac{f(x_0+h)-f(x_0)}h
```

for $`h=1`$, $`0.1`$, and $`0.01`$. Compare the values with $`f'(x_0)`$ and explain why the difference quotient approaching a single number is consistent with the definition of the derivative, while a few computations do not replace a limit argument.

**What we are looking for:** an exact derivative value, three difference quotients, a comparison, and a discussion of observation vs. proof.

## 2. Theoretical Background and Concepts

- Definition: $`f'(x_0)=\lim_{h\to0}\frac{f(x_0+h)-f(x_0)}{h}`$.
- The difference quotient is the slope of a **secant**; as $`h\to0`$, secants approach the **tangent**.

**Chosen function** (Problem 10): $`f(x)=x^2-3x+1`$, point $`x_0=2`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Exact derivative

```math
f'(x)=2x-3,\qquad f'(2)=1.
```

<sub>Explanation: with the power rule the slope of the tangent at x = 2 is exactly 1.</sub>

### Step 2 – General difference quotient

$`f(2)=-1`$ and $`f(2+h)=(2+h)^2-3(2+h)+1=-1+h+h^2`$, so

```math
\frac{f(2+h)-f(2)}{h}=\frac{h+h^2}{h}=1+h.
```

<sub>Explanation: expanding shows that the secant slope is exactly 1 + h; this formula will give all the requested values at once.</sub>

### Step 3 – Values

| $`h`$ | $`1`$ | $`0.1`$ | $`0.01`$ |
|---|---|---|---|
| $`\frac{f(2+h)-f(2)}{h}`$ | $`2`$ | $`1.1`$ | $`1.01`$ |
| error vs. $`f'(2)=1`$ | $`1`$ | $`0.1`$ | $`0.01`$ |

(Directly: $`f(3)=1`$, so $`\frac{1-(-1)}{1}=2`$; $`f(2.1)=-0.89`$, so $`\frac{-0.89+1}{0.1}=1.1`$; $`f(2.01)=-0.9899`$, so $`\frac{0.0101}{0.01}=1.01`$.)

<sub>Explanation: the secant slopes are 2, 1.1 and 1.01; each time h becomes ten times smaller, the error also becomes ten times smaller.</sub>

### Step 4 – Comparison and interpretation

The quotients approach $`1=f'(2)`$, with error exactly $`h`$. This is consistent with the definition: the derivative **is** the number the secant slopes approach.

But three values are not a proof: the definition is about **all** $`h`$ close to $`0`$ (infinitely many, positive and negative). Finitely many numbers cannot rule out that the quotients do something else for even smaller $`h`$, and rounding errors may hide differences. Here the proof is the algebraic identity $`\frac{f(2+h)-f(2)}{h}=1+h`$, which holds for **every** $`h\neq0`$ and clearly tends to $`1`$.

<sub>Explanation: the numbers support the answer, but only the general formula 1 + h, valid for every h, actually proves that the limit is 1.</sub>

### Final Answer

For $`f(x)=x^2-3x+1`$ and $`x_0=2`$: $`f'(2)=1`$; difference quotients $`2,\ 1.1,\ 1.01`$ for $`h=1,\ 0.1,\ 0.01`$. They approach $`1`$, which agrees with the derivative, but only the limit argument ($`1+h\to1`$) proves it.

## 4. Verification and Consistency Checks

- **Negative $`h`$:** $`h=-0.01`$ gives $`1-0.01=0.99`$ — approaching $`1`$ from below; both sides agree. ✔
- **Geometric check:** the secant through $`(2,-1)`$ and $`(3,1)`$ has slope $`2`$, steeper than the tangent $`y=x-3`$ (slope 1), as expected for a convex parabola. ✔
