# Exercise 9. Ellipsoid and Its Cross-Sections

## 1. Problem Statement

Consider

```math
\frac{x^2}{9}+\frac{y^2}{4}+\frac{z^2}{16}=1.
```

Give the semiaxis lengths, describe the cross-section $`z=0`$, and explain how the cross-sections $`z=c`$ change for $`|c|<4`$.

**What we are looking for:** the three semiaxes, the shape of the horizontal cross-sections, and how they change with height.

## 2. Theoretical Background and Concepts

- Ellipsoid $`\dfrac{x^2}{a^2}+\dfrac{y^2}{b^2}+\dfrac{z^2}{c^2}=1`$: center $`(0,0,0)`$, semiaxes $`a,b,c`$ along the coordinate axes.
- A **cross-section** with the plane $`z=c_0`$ is obtained by substituting $`z=c_0`$; we get a curve in the $`xy`$-plane.

## 3. Detailed Step-by-Step Solution

### Step 1 – Semiaxes

```math
a=3\ (x),\qquad b=2\ (y),\qquad c=4\ (z).
```

The ellipsoid reaches $`(\pm3,0,0)`$, $`(0,\pm2,0)`$, $`(0,0,\pm4)`$ — it is tallest along the $`z`$-axis.

<sub>Explanation: the square roots of the denominators tell how far the surface extends along each axis.</sub>

### Step 2 – Cross-section $`z=0`$

```math
\frac{x^2}{9}+\frac{y^2}{4}=1:
```

an **ellipse** in the plane $`z=0`$ with semiaxes $`3`$ (along $`x`$) and $`2`$ (along $`y`$) — the "equator" and the largest horizontal cross-section.

<sub>Explanation: putting z = 0 removes the last term and leaves the equation of an ellipse with semiaxes 3 and 2.</sub>

### Step 3 – Cross-sections $`z=c`$ with $`|c|<4`$

```math
\frac{x^2}{9}+\frac{y^2}{4}=1-\frac{c^2}{16}=:k,\qquad 0<k\le1.
```

Dividing by $`k`$:

```math
\frac{x^2}{9k}+\frac{y^2}{4k}=1,
```

an **ellipse** with semiaxes

```math
3\sqrt{1-\tfrac{c^2}{16}}\quad\text{and}\quad 2\sqrt{1-\tfrac{c^2}{16}}.
```

- All these ellipses have the **same shape** (ratio of semiaxes $`3:2`$), only scaled by the factor $`\sqrt{1-c^2/16}`$.
- The factor equals $`1`$ at $`c=0`$ and **decreases** as $`|c|`$ grows, so the ellipses shrink as we move up or down.
- As $`|c|\to4`$ the factor tends to $`0`$; at $`c=\pm4`$ the cross-section is a single point $`(0,0,\pm4)`$; for $`|c|>4`$ there is no cross-section.

<sub>Explanation: at height c the right side becomes smaller than 1, so I get a smaller copy of the equator ellipse. The higher or lower I go, the smaller it gets, until it shrinks to a point at the top and bottom.</sub>

### Final Answer

Semiaxes $`3,2,4`$ (along $`x,y,z`$). The section $`z=0`$ is the ellipse $`\frac{x^2}{9}+\frac{y^2}{4}=1`$. For $`|c|<4`$, the section $`z=c`$ is a similar ellipse with semiaxes $`3\sqrt{1-c^2/16}`$ and $`2\sqrt{1-c^2/16}`$, shrinking as $`|c|`$ increases and becoming a point at $`|c|=4`$.

## 4. Verification and Consistency Checks

- **Example $`c=2`$:** factor $`\sqrt{1-\frac4{16}}=\frac{\sqrt3}{2}\approx0.866`$; semiaxes $`\approx2.60`$ and $`1.73`$. Point $`(3\cdot0.866,0,2)`$: $`\frac{6.75}{9}+0+\frac{4}{16}=0.75+0.25=1`$ ✔.
- **Poles:** $`(0,0,4)`$: $`0+0+1=1`$ ✔.
