# Problem 9. A Logarithm and the Chain Rule

## 1. Problem Statement

For

```math
f(x)=\ln(x^2+1)
```

compute the derivative. Then determine the sign of $`f'(x)`$ for $`x<0`$, $`x=0`$, and $`x>0`$, and describe qualitatively how the function behaves around zero.

**What we are looking for:** the derivative, its sign analysis, and the behavior of $`f`$ near $`0`$.

## 2. Theoretical Background and Concepts

- $`(\ln u)'=\frac1u`$; with the chain rule: $`\big(\ln h(x)\big)'=\frac{h'(x)}{h(x)}`$.
- $`f'>0`$ on an interval → $`f`$ increasing; $`f'<0`$ → decreasing.
- Domain: $`x^2+1>0`$ for all $`x`$, so $`D_f=\mathbb R`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Derivative

```math
f'(x)=\frac{1}{x^2+1}\cdot2x=\frac{2x}{x^2+1}.
```

<sub>Explanation: the outer function is ln, whose derivative is 1 over the inside; then I multiply by the derivative of the inside, 2x.</sub>

### Step 2 – Sign analysis

The denominator $`x^2+1`$ is always positive, so the sign of $`f'`$ is the sign of $`2x`$:

| $`x`$ | $`x<0`$ | $`x=0`$ | $`x>0`$ |
|---|---|---|---|
| $`f'(x)`$ | negative | $`0`$ | positive |
| $`f`$ | decreasing | horizontal tangent | increasing |

<sub>Explanation: the bottom is always positive, so only the numerator 2x decides the sign.</sub>

### Step 3 – Behavior around zero

$`f`$ decreases until $`x=0`$ and increases afterwards, so $`x=0`$ is a **minimum**, with $`f(0)=\ln1=0`$. Since $`x^2+1\ge1`$, $`f(x)\ge0`$ everywhere: $`(0,0)`$ is the **global minimum**. The graph is symmetric about the $`y`$-axis (even function) and looks like a flat "valley" at the origin.

<sub>Explanation: the function goes down and then up, so it has its lowest point at x = 0, where it equals 0. Since x² + 1 is never less than 1, the log is never negative.</sub>

### Final Answer

```math
f'(x)=\frac{2x}{x^2+1}:\quad f'<0 \text{ for } x<0,\ \ f'(0)=0,\ \ f'>0 \text{ for } x>0.
```

$`f`$ decreases on $`(-\infty,0]`$, increases on $`[0,\infty)`$, with the global minimum $`f(0)=0`$.

## 4. Verification and Consistency Checks

- **Values:** $`f(-1)=f(1)=\ln2\approx0.693>0=f(0)`$. ✔
- **Difference quotient at $`x=1`$:** $`f'(1)=1`$; $`\frac{\ln(2.002001)-\ln2}{0.001}\approx1.0`$. ✔
