# Exercise 13. Fundamental Trigonometric Limit

## 1. Problem Statement

Using

```math
\lim_{x\to0}\frac{\sin x}{x}=1,
```

compute

```math
\lim_{x\to0}\frac{\sin5x}{x},\qquad \lim_{x\to0}\frac{\sin2x}{\sin3x}.
```

In each case, show how you reduce the expression to the fundamental limit.

**What we are looking for:** two limits, each reduced to $`\lim\frac{\sin u}{u}=1`$.

## 2. Theoretical Background and Concepts

- If $`u=kx`$ with $`k\neq0`$, then $`u\to0`$ when $`x\to0`$, so $`\lim_{x\to0}\frac{\sin kx}{kx}=1`$.
- Strategy: make the **argument of the sine appear in the denominator**, compensating with a constant factor.

## 3. Detailed Step-by-Step Solution

### Step 1 – First limit: multiply and divide by 5

```math
\frac{\sin5x}{x}=5\cdot\frac{\sin5x}{5x}.
```

<sub>Explanation: the sine contains 5x, so I want 5x below it; multiplying the fraction by 5/5 does that without changing its value.</sub>

### Step 2 – Apply the fundamental limit

With $`u=5x\to0`$:

```math
\lim_{x\to0}\frac{\sin5x}{x}=5\cdot\lim_{u\to0}\frac{\sin u}{u}=5\cdot1=5.
```

<sub>Explanation: the fraction sin(5x)/(5x) is exactly the basic limit in disguise, so it equals 1, and the result is 5.</sub>

### Step 3 – Second limit: build two fundamental fractions

```math
\frac{\sin2x}{\sin3x}=\frac{\dfrac{\sin2x}{2x}\cdot2x}{\dfrac{\sin3x}{3x}\cdot3x}=\frac{\sin2x}{2x}\cdot\frac{3x}{\sin3x}\cdot\frac{2x}{3x}.
```

<sub>Explanation: I write the top as (sin 2x / 2x) times 2x and the bottom as (sin 3x / 3x) times 3x, so that both pieces become the basic limit.</sub>

### Step 4 – Limit

```math
\lim_{x\to0}\frac{\sin2x}{\sin3x}=1\cdot1\cdot\frac23=\frac23.
```

<sub>Explanation: both fractions with sine go to 1 and the x's cancel in 2x/3x, leaving 2/3.</sub>

### Final Answer

```math
\lim_{x\to0}\frac{\sin5x}{x}=5,\qquad \lim_{x\to0}\frac{\sin2x}{\sin3x}=\frac23.
```

In both cases, the constant inside the sine was made to appear in the denominator to obtain $`\frac{\sin u}{u}`$.

## 4. Verification and Consistency Checks

- $`\frac{\sin0.5}{0.1}\approx4.794`$, $`\frac{\sin0.05}{0.01}\approx4.998`$ → $`5`$. ✔
- $`\frac{\sin0.02}{\sin0.03}\approx\frac{0.019999}{0.029996}\approx0.6667`$ → $`\frac23`$. ✔
- **Small-angle intuition:** $`\sin u\approx u`$ for small $`u`$, so $`\frac{\sin5x}{x}\approx\frac{5x}{x}=5`$ and $`\frac{\sin2x}{\sin3x}\approx\frac{2x}{3x}`$. ✔
