# Problem 14. Continuity and Differentiability of a Piecewise Function

## 1. Problem Statement

Investigate the behavior at $`x=0`$ of

```math
f(x)=\begin{cases}x^2,&x\ge0,\\ax,&x<0.\end{cases}
```

For which values of $`a`$ is the function continuous? For which values do the one-sided derivatives exist and agree? For which value of $`a`$ is the function differentiable? Explain why continuity alone is not sufficient.

**What we are looking for:** the values of $`a`$ for continuity and for differentiability at $`0`$, and the reason continuity is not enough.

## 2. Theoretical Background and Concepts

- **Continuity at 0:** $`\lim_{x\to0^-}f=\lim_{x\to0^+}f=f(0)`$.
- **One-sided derivatives:**
  $`f'_-(0)=\lim_{h\to0^-}\frac{f(h)-f(0)}{h}`$, $`f'_+(0)=\lim_{h\to0^+}\frac{f(h)-f(0)}{h}`$.
  $`f`$ is differentiable at $`0`$ iff both exist and are equal.
- Differentiable ⟹ continuous, but **not conversely**.

## 3. Detailed Step-by-Step Solution

### Step 1 – Continuity

$`f(0)=0^2=0`$; right limit $`\lim_{x\to0^+}x^2=0`$; left limit $`\lim_{x\to0^-}ax=0`$.

All three are $`0`$ **for every $`a`$** → $`f`$ is continuous at $`0`$ for all $`a\in\mathbb R`$.

<sub>Explanation: both pieces pass through the origin no matter what a is, so the graph never has a gap at 0.</sub>

### Step 2 – Right-hand derivative

```math
f'_+(0)=\lim_{h\to0^+}\frac{h^2-0}{h}=\lim_{h\to0^+}h=0.
```

<sub>Explanation: on the right the function is x², whose slope at 0 is 0.</sub>

### Step 3 – Left-hand derivative

```math
f'_-(0)=\lim_{h\to0^-}\frac{ah-0}{h}=a.
```

<sub>Explanation: on the left the function is the line ax, whose slope is a.</sub>

### Step 4 – Differentiability

Both one-sided derivatives exist for every $`a`$; they agree iff

```math
a=0.
```

So $`f`$ is differentiable at $`0`$ **only for $`a=0`$** (then $`f'(0)=0`$).

<sub>Explanation: the slopes from the left (a) and from the right (0) must match; that only happens when a = 0.</sub>

### Step 5 – Why continuity is not enough

Continuity only requires that the pieces **meet** at the same point. Differentiability also requires that they meet **with the same slope** (no corner). For $`a\neq0`$, e.g. $`a=1`$, the graph is the line $`y=x`$ on the left and the parabola $`y=x^2`$ on the right: they join at the origin (continuous), but with slopes $`1`$ and $`0`$ — a **corner**, where no single tangent line exists.

<sub>Explanation: the pieces touch at the origin for any a, but unless they arrive with the same steepness the graph has a sharp bend, and a bend has no tangent.</sub>

### Final Answer

| Property at $`x=0`$ | Values of $`a`$ |
|---|---|
| continuous | all $`a\in\mathbb R`$ |
| one-sided derivatives exist | all $`a`$ ($`f'_-(0)=a`$, $`f'_+(0)=0`$) |
| one-sided derivatives agree / differentiable | only $`a=0`$ |

## 4. Verification and Consistency Checks

- **$`a=0`$:** $`f(x)=0`$ for $`x<0`$ and $`x^2`$ for $`x\ge0`$; both sides have slope $`0`$ at the origin — smooth junction. ✔
- **$`a=1`$, numerically:** $`\frac{f(-0.01)-f(0)}{-0.01}=1`$ and $`\frac{f(0.01)-f(0)}{0.01}=0.01`$ — clearly different, corner confirmed. ✔
