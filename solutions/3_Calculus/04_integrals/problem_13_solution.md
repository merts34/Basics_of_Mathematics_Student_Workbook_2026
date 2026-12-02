# Problem 13. An Integral Depending on the Upper Limit

## 1. Problem Statement

Let

```math
F(x)=\int_0^x(t^2+1)\,dt.
```

Determine $`F(x)`$, compute $`F'(x)`$, and compare the result with the integrand. Explain in your own words why the height of the function describes the local rate of increase of the accumulated area.

**What we are looking for:** an explicit formula for $`F`$, its derivative, a comparison, and an explanation.

## 2. Theoretical Background and Concepts

- **Fundamental theorem of calculus (part 1):** if $`f`$ is continuous, then $`F(x)=\int_a^xf(t)\,dt`$ is differentiable and $`F'(x)=f(x)`$.
- $`t`$ is the integration variable; $`x`$ is the upper limit.

## 3. Detailed Step-by-Step Solution

### Step 1 – Compute $`F(x)`$

```math
F(x)=\left[\frac{t^3}{3}+t\right]_0^x=\frac{x^3}{3}+x.
```

<sub>Explanation: I integrate in t and then substitute the limits x and 0.</sub>

### Step 2 – Derivative

```math
F'(x)=x^2+1.
```

<sub>Explanation: differentiating the formula from Step 1 with the power rule.</sub>

### Step 3 – Comparison

$`F'(x)=x^2+1`$ is **exactly the integrand** evaluated at the upper limit $`t=x`$. This illustrates the fundamental theorem: differentiation undoes accumulation.

<sub>Explanation: the derivative of the accumulated area function is the original function itself.</sub>

### Step 4 – Why the height is the rate of growth

$`F(x)`$ is the area under $`y=t^2+1`$ from $`0`$ to $`x`$. If we move the upper limit a little, from $`x`$ to $`x+h`$, the area grows by a **thin strip** of width $`h`$ and height about $`f(x)`$:

```math
F(x+h)-F(x)\approx f(x)\cdot h\quad\Longrightarrow\quad\frac{F(x+h)-F(x)}{h}\approx f(x)\xrightarrow[h\to0]{}f(x).
```

So where the graph is high, the area accumulates quickly; where it is low, slowly. The height of the graph is the "speed" at which area is added.

<sub>Explanation: pushing the right edge a tiny bit adds a thin strip whose area is height times width; dividing by the width leaves the height, which is therefore the rate at which the area grows.</sub>

### Final Answer

```math
F(x)=\frac{x^3}{3}+x,\qquad F'(x)=x^2+1,
```

which equals the integrand at $`t=x`$.

## 4. Verification and Consistency Checks

- $`F(0)=0`$ (no area over an empty interval). ✔
- **Strip check at $`x=1`$, $`h=0.01`$:** $`F(1.01)-F(1)=\frac{1.030301-1}{3}+0.01\approx0.020100`$, and $`f(1)\cdot h=2\cdot0.01=0.02`$. ✔
