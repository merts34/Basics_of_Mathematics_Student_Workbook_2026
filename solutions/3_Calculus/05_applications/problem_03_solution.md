# Problem 3. A Box Made from Cardboard

## 1. Problem Statement

From a $`30\text{ cm}\times40\text{ cm}`$ sheet, squares of side length $`x`$ are cut from the corners and the edges are folded up to form an open box.

Write the volume as a function of $`x`$, determine the physically meaningful domain, and find the value of $`x`$ for which the volume is greatest.

**What we are looking for:** $`V(x)`$, its domain, and the optimal $`x`$ with the maximum volume.

## 2. Theoretical Background and Concepts

- After cutting squares of side $`x`$ and folding, the box has height $`x`$ and base $`(30-2x)\times(40-2x)`$.
- Maximize a differentiable function on an interval: critical points + behavior at the ends.

## 3. Detailed Step-by-Step Solution

### Step 1 – Model

```math
V(x)=x(30-2x)(40-2x)=4x^3-140x^2+1200x.
```

<sub>Explanation: the height is the cut size x, and each base edge loses x on both sides; volume is length times width times height.</sub>

### Step 2 – Domain

$`x>0`$ and $`30-2x>0`$ (the shorter side) → $`x\in(0,15)`$.

<sub>Explanation: the cut must be positive, and two cuts must fit into the 30 cm side, so x is less than 15.</sub>

### Step 3 – Critical points

```math
V'(x)=12x^2-280x+1200=4(3x^2-70x+300)=0,
```

```math
x=\frac{70\pm\sqrt{4900-3600}}{6}=\frac{70\pm10\sqrt{13}}{6}=\frac{35\pm5\sqrt{13}}{3}.
```

$`x_1=\frac{35-5\sqrt{13}}{3}\approx5.657`$ (in the domain), $`x_2\approx17.68`$ (outside).

<sub>Explanation: I solve the quadratic equation V′ = 0; only the smaller root fits into the allowed range 0 to 15.</sub>

### Step 4 – Maximum

$`V(0)=V(15)=0`$ at the ends, $`V>0`$ inside, and only one critical point → it is the **maximum**. (Also $`V''(x)=24x-280`$, $`V''(5.657)\approx-144<0`$.)

```math
V_{\max}=V(5.657)\approx5.657\cdot18.685\cdot28.685\approx3032\ \text{cm}^3.
```

<sub>Explanation: the volume is zero when nothing or too much is cut, and positive in between, so the single critical point must be the top.</sub>

### Final Answer

```math
V(x)=x(30-2x)(40-2x),\quad x\in(0,15),\qquad x_{\text{opt}}=\frac{35-5\sqrt{13}}{3}\approx5.66\text{ cm},\qquad V_{\max}\approx3032\text{ cm}^3.
```

## 4. Verification and Consistency Checks

| $`x`$ | 5 | 5.5 | 5.657 | 6 |
|---|---|---|---|---|
| $`V(x)`$ | 3000 | 3030.5 | 3032.3 | 3024 |

The value at $`5.657`$ is the largest. ✔ Units: cm × cm × cm = cm³. ✔
