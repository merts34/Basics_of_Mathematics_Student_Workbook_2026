# Problem 13. A Multi-Layer Composition

## 1. Problem Statement

For

```math
f(x)=e^{\sin(x^2)}
```

compute the derivative. First write the layers

```math
x\longrightarrow x^2\longrightarrow \sin(x^2)\longrightarrow e^{\sin(x^2)}
```

and explain why differentiation moves through them in the reverse order.

**What we are looking for:** the layers, the derivative, and an explanation of the order.

## 2. Theoretical Background and Concepts

- For three layers $`f=g_3\circ g_2\circ g_1`$ the chain rule gives
  $`f'(x)=g_3'\big(g_2(g_1(x))\big)\cdot g_2'\big(g_1(x)\big)\cdot g_1'(x)`$.
- Derivatives used: $`(e^u)'=e^u`$, $`(\sin v)'=\cos v`$, $`(x^2)'=2x`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Layers

| Layer | Function | Derivative |
|---|---|---|
| 1 (innermost) | $`v=x^2`$ | $`2x`$ |
| 2 | $`u=\sin v`$ | $`\cos v`$ |
| 3 (outermost) | $`f=e^u`$ | $`e^u`$ |

<sub>Explanation: to compute f, I first square x, then take the sine, then take e to that power.</sub>

### Step 2 – Differentiate from the outside in

```math
f'(x)=\underbrace{e^{\sin(x^2)}}_{\text{outer}}\cdot\underbrace{\cos(x^2)}_{\text{middle}}\cdot\underbrace{2x}_{\text{inner}}=2x\cos(x^2)\,e^{\sin(x^2)}.
```

<sub>Explanation: I differentiate the outermost layer first, keeping its inside unchanged, then multiply by the derivative of the next layer, and so on down to x² → 2x.</sub>

### Step 3 – Why the reverse order

Evaluating $`f`$ goes **inside → out** ($`x\to x^2\to\sin\to e`$). Differentiating peels the layers **outside → in**: the outermost function "sees" the whole inside as its variable, so we first ask how $`e^u`$ changes with $`u`$, then how $`u=\sin v`$ changes with $`v`$, then how $`v`$ changes with $`x`$. The rates multiply:

```math
\frac{df}{dx}=\frac{df}{du}\cdot\frac{du}{dv}\cdot\frac{dv}{dx}.
```

<sub>Explanation: like unwrapping a gift, I remove the outer layer first. Each layer contributes its own rate of change, and multiplying them gives the total rate.</sub>

### Final Answer

```math
f'(x)=2x\cos(x^2)\,e^{\sin(x^2)}.
```

## 4. Verification and Consistency Checks

- **At $`x=1`$:** $`f'(1)=2\cos1\,e^{\sin1}\approx2\cdot0.5403\cdot2.3198\approx2.507`$. Difference quotient with $`h=0.0001`$ gives $`\approx2.507`$. ✔
- **At $`x=0`$:** $`f'(0)=0`$ (factor $`2x`$); $`f`$ is even, so a zero derivative at $`0`$ is expected. ✔
