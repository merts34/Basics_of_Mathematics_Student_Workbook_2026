# Problem 6. Product Rule and Trigonometry

## 1. Problem Statement

For

```math
f(x)=x\sin x+\cos x
```

compute the derivative and simplify the result. Then compute $`f'(0)`$ and interpret the direction of the tangent line at that point.

**What we are looking for:** the simplified derivative, its value at $`0`$, and the direction of the tangent.

## 2. Theoretical Background and Concepts

- **Product rule:** $`(uv)'=u'v+uv'`$.
- $`(\sin x)'=\cos x`$, $`(\cos x)'=-\sin x`$.
- $`f'(x_0)=0`$ means a **horizontal** tangent line at $`x_0`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Derivative of $`x\sin x`$ (product rule)

```math
(x\sin x)'=1\cdot\sin x+x\cos x.
```

<sub>Explanation: x and sin x both depend on x, so I use the product rule: derivative of x is 1, derivative of sin x is cos x.</sub>

### Step 2 – Derivative of $`\cos x`$

```math
(\cos x)'=-\sin x.
```

<sub>Explanation: the derivative of cosine is minus sine.</sub>

### Step 3 – Combine and simplify

```math
f'(x)=\sin x+x\cos x-\sin x=x\cos x.
```

<sub>Explanation: the terms sin x and −sin x cancel, leaving a very simple result.</sub>

### Step 4 – Value at $`0`$

```math
f'(0)=0\cdot\cos0=0.
```

<sub>Explanation: substituting x = 0 gives zero because of the factor x.</sub>

### Step 5 – Interpretation

$`f(0)=0+\cos0=1`$, so the point is $`(0,1)`$ and the tangent line there is **horizontal**: $`y=1`$. Moreover, for small $`x\neq0`$, $`\cos x>0`$, so $`f'(x)=x\cos x`$ is negative for $`x<0`$ and positive for $`x>0`$: the function decreases and then increases — $`(0,1)`$ is a **local minimum**.

<sub>Explanation: a zero derivative means the tangent is flat. Just left of 0 the slope is negative and just right it is positive, so the graph has a small valley at (0, 1).</sub>

### Final Answer

```math
f'(x)=x\cos x,\qquad f'(0)=0.
```

At $`(0,1)`$ the tangent line is horizontal ($`y=1`$), and the point is a local minimum.

## 4. Verification and Consistency Checks

- **Difference quotient:** $`\frac{f(0.01)-f(0)}{0.01}=\frac{(0.01\sin0.01+\cos0.01)-1}{0.01}\approx\frac{0.0001+0.99995-1}{0.01}\approx0.005\approx0`$ (and it tends to $`0`$ as $`h\to0`$). ✔
- **Second check point:** $`f'(\pi)=\pi\cos\pi=-\pi`$, negative: the function decreases near $`x=\pi`$. ✔
