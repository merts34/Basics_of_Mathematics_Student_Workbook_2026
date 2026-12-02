# Problem 7. A Trigonometric Composition

## 1. Problem Statement

For

```math
f(x)=\sin(x^2+1)
```

compute the derivative. Explicitly identify the outer function, the inner function, and the derivative of the inner function. Finally, determine the sign of $`f'(0)`$.

**What we are looking for:** the layers, the derivative, and the sign of $`f'(0)`$.

## 2. Theoretical Background and Concepts

- **Chain rule:** $`\big(g(h(x))\big)'=g'(h(x))\,h'(x)`$.
- $`(\sin u)'=\cos u`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Layers

| Role | Function | Derivative |
|---|---|---|
| outer | $`g(u)=\sin u`$ | $`g'(u)=\cos u`$ |
| inner | $`h(x)=x^2+1`$ | $`h'(x)=2x`$ |

<sub>Explanation: first I compute x² + 1 (inner), then take its sine (outer).</sub>

### Step 2 – Chain rule

```math
f'(x)=\cos(x^2+1)\cdot2x=2x\cos(x^2+1).
```

<sub>Explanation: the derivative of the outer sine is cosine of the same inside, multiplied by the derivative of the inside, 2x.</sub>

### Step 3 – Sign of $`f'(0)`$

```math
f'(0)=2\cdot0\cdot\cos(1)=0.
```

The value is **zero** — neither positive nor negative. The tangent at $`(0,\sin1)`$ is horizontal. (This comes from the factor $`h'(0)=0`$: the inner function $`x^2+1`$ has a minimum at $`0`$ and momentarily does not change.)

<sub>Explanation: because of the factor 2x, the derivative is exactly zero at x = 0; the inside x² + 1 is flat there, so the whole function is momentarily flat too.</sub>

### Final Answer

Outer $`\sin u`$, inner $`x^2+1`$, inner derivative $`2x`$:

```math
f'(x)=2x\cos(x^2+1),\qquad f'(0)=0.
```

## 4. Verification and Consistency Checks

- **Symmetry:** $`f(-x)=f(x)`$ (even function), so its derivative must be odd and vanish at $`0`$; indeed $`2x\cos(x^2+1)`$ is odd. ✔
- **Nearby sign:** $`\cos(1)\approx0.54>0`$, so $`f'(x)<0`$ just left of $`0`$ and $`>0`$ just right: a local minimum at $`x=0`$, value $`\sin1\approx0.841`$. ✔
