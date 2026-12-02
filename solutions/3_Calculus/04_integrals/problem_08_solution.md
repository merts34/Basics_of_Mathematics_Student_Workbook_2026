# Problem 8. Choosing the Factors in Integration by Parts

## 1. Problem Statement

Compute

```math
\int x\cos x\,dx.
```

Before calculating, justify why it is convenient to differentiate $`x`$ and integrate $`\cos x`$, rather than the other way around.

**What we are looking for:** a justified choice of factors and the antiderivative.

## 2. Theoretical Background and Concepts

- $`\displaystyle\int uv'\,dx=uv-\int u'v\,dx`$.
- A good choice makes $`\int u'v\,dx`$ **simpler** than the original integral.

## 3. Detailed Step-by-Step Solution

### Step 1 – Comparing the two choices

**Choice A (good):** $`u=x`$, $`v'=\cos x`$ → $`u'=1`$, $`v=\sin x`$. New integral: $`\int\sin x\,dx`$ — elementary.

**Choice B (bad):** $`u=\cos x`$, $`v'=x`$ → $`u'=-\sin x`$, $`v=\frac{x^2}{2}`$. New integral: $`\int-\frac{x^2}{2}\sin x\,dx`$ — the power of $`x`$ **increased**, harder than before.

Differentiating $`x`$ removes it (becomes $`1`$), while integrating $`\cos x`$ does not make it more complicated (it stays a trigonometric function). That is why choice A is convenient.

<sub>Explanation: I want the polynomial part to disappear. Differentiating x turns it into 1; integrating x would turn it into x²/2 and make things worse.</sub>

### Step 2 – Calculation with choice A

```math
\int x\cos x\,dx=x\sin x-\int\sin x\,dx=x\sin x+\cos x+C.
```

<sub>Explanation: u times v is x sin x; the remaining integral of sin x is −cos x, and subtracting it gives + cos x.</sub>

### Step 3 – Verification

```math
\left(x\sin x+\cos x\right)'=\sin x+x\cos x-\sin x=x\cos x. \ ✔
```

<sub>Explanation: differentiating gives back x cos x; the two sin x terms cancel.</sub>

### Final Answer

```math
\int x\cos x\,dx=x\sin x+\cos x+C.
```

(Interesting link: this is exactly the function from Problem 6 of the derivatives set, whose derivative was $`x\cos x`$.)

## 4. Verification and Consistency Checks

- Step 3 confirms the result. ✔
- **Definite integral:** $`\int_0^{\pi/2}x\cos x\,dx=\left(\tfrac\pi2\cdot1+0\right)-(0+1)=\tfrac\pi2-1\approx0.571`$; midpoint rule with 4 subintervals gives $`\approx0.587`$. ✔
