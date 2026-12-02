# Problem 12. A Function with an Absolute Value

## 1. Problem Statement

Analyze

```math
f(x)=\lvert x^2-4\rvert.
```

First sketch $`x^2-4`$, then explain the effect of the absolute value. Indicate the points where the derivative does not exist and justify the reason geometrically.

**What we are looking for:** the shape of $`f`$, its monotonicity and extrema, and the points of non-differentiability.

## 2. Theoretical Background and Concepts

- $`\lvert g(x)\rvert`$ keeps the parts of the graph of $`g`$ above the $`x`$-axis and **reflects** the parts below it upward.
- At a point where the graph has a **corner** (different left and right slopes), the derivative does not exist.

## 3. Detailed Step-by-Step Solution

### Step 1 – The parabola $`g(x)=x^2-4`$

Vertex $`(0,-4)`$, zeros $`x=\pm2`$; $`g<0`$ on $`(-2,2)`$, $`g\ge0`$ outside.

<sub>Explanation: it's the standard parabola moved down by 4; it is below the axis between −2 and 2.</sub>

### Step 2 – Effect of the absolute value

```math
f(x)=\begin{cases}x^2-4,&\lvert x\rvert\ge2,\\ 4-x^2,&\lvert x\rvert<2.\end{cases}
```

The negative part between $`-2`$ and $`2`$ is flipped upward: the vertex $`(0,-4)`$ becomes a peak $`(0,4)`$.

```
        y
     4  +       .-*-.        (0,4) local max
        |     .'  |  '.
   \    |   .'    |    '.    /
    \   | .'      |      '. /
  ---*--+'--------+--------'*--- x
    -2  corners at x = ±2   2
```

<sub>Explanation: the absolute value turns the "valley" below the axis into a "hill" above it; the outer parts stay unchanged.</sub>

### Step 3 – Derivative and monotonicity

```math
f'(x)=\begin{cases}2x,&\lvert x\rvert>2,\\ -2x,&\lvert x\rvert<2.\end{cases}
```

- decreasing on $`(-\infty,-2]`$, increasing on $`[-2,0]`$, decreasing on $`[0,2]`$, increasing on $`[2,\infty)`$;
- local (and global) **minima** $`f(\pm2)=0`$; **local maximum** $`f(0)=4`$ (not global: $`f\to\infty`$).

<sub>Explanation: on each piece I differentiate the formula that applies there; the signs give the up-and-down pattern.</sub>

### Step 4 – Where $`f'`$ does not exist

At $`x=2`$: left-hand derivative $`-2\cdot2=-4`$ (formula $`-2x`$), right-hand derivative $`2\cdot2=4`$ (formula $`2x`$) — different. At $`x=-2`$: left-hand derivative $`2\cdot(-2)=-4`$ (formula $`2x`$), right-hand derivative $`-2\cdot(-2)=4`$ (formula $`-2x`$) — also different.

**Geometric reason:** the parabola crosses the axis at $`\pm2`$ with nonzero slope; reflecting the part below the axis turns a smooth crossing into a **sharp corner (V-shape)**, where no single tangent line exists. At $`x=0`$ the derivative exists ($`f'(0)=0`$), because the vertex was smooth and stays smooth after reflection.

<sub>Explanation: at ±2 the graph comes down with slope −4 and leaves with slope +4, so it has a sharp bend. A sharp bend has no tangent, so the derivative doesn't exist there.</sub>

### Final Answer

$`f(x)=\lvert x^2-4\rvert`$ has global minima $`0`$ at $`x=\pm2`$ and a local maximum $`4`$ at $`x=0`$; it decreases on $`(-\infty,-2]`$ and $`[0,2]`$ and increases on $`[-2,0]`$ and $`[2,\infty)`$. The derivative does not exist at $`x=\pm2`$ (corners: at both points the left-hand derivative is $`-4`$ and the right-hand derivative is $`4`$).

## 4. Verification and Consistency Checks

- **Numerically at $`x=2`$:** $`\frac{f(2.001)-f(2)}{0.001}\approx4.001`$, $`\frac{f(1.999)-f(2)}{-0.001}\approx-3.999`$ — different one-sided slopes. ✔
- **Values:** $`f(1)=3`$, $`f(3)=5`$, $`f(0)=4`$ — consistent with the description. ✔
