# Exercise 4. Parabola

## 1. Problem Statement

For

```math
y^2=12x,
```

identify the vertex, axis of symmetry, and opening direction. Find points on the parabola for $`x=3`$ and use them to make a sketch.

**What we are looking for:** vertex, axis, opening direction, the points with $`x=3`$, and a sketch.

## 2. Theoretical Background and Concepts

- Canonical parabola $`y^2=4cx`$ ($`c>0`$): vertex $`(0,0)`$, axis of symmetry = the $`x`$-axis, opens to the right, focus $`(c,0)`$, directrix $`x=-c`$.
- Symmetry: replacing $`y`$ by $`-y`$ does not change $`y^2`$, so the curve is symmetric with respect to the $`x`$-axis.

## 3. Detailed Step-by-Step Solution

### Step 1 – Vertex, axis, opening

- **Vertex:** $`(0,0)`$ — the only point with $`x=0`$ (then $`y^2=0`$).
- **Axis of symmetry:** the $`x`$-axis ($`y=0`$), because the equation contains only $`y^2`$.
- **Opening direction:** to the **right**, since $`x=\frac{y^2}{12}\ge0`$, and $`x`$ grows as $`|y|`$ grows.

<sub>Explanation: only y is squared, so the parabola lies on its side and is symmetric about the x-axis. Since x equals y²/12, x can never be negative, so it opens to the right.</sub>

### Step 2 – Focus and directrix (extra)

$`4c=12\Rightarrow c=3`$: focus $`F=(3,0)`$, directrix $`x=-3`$.

<sub>Explanation: comparing with y² = 4cx gives c = 3, which locates the focus.</sub>

### Step 3 – Points for $`x=3`$

```math
y^2=12\cdot3=36\ \Rightarrow\ y=\pm6:\qquad (3,6),\ (3,-6).
```

These points lie exactly above and below the focus (the "latus rectum", of length $`12`$).

<sub>Explanation: putting x = 3 gives y² = 36, so y is 6 or −6; two symmetric points.</sub>

### Step 4 – Sketch

```
          y
          |          . (3, 6)
          |     .
          |  .
          |.
  --------o----F-------- x      vertex (0,0), focus F = (3,0)
          |'
          |  '
          |     '
          |          ' (3, -6)
   x = -3 (directrix) to the left
```

### Final Answer

Vertex $`(0,0)`$, axis of symmetry: the $`x`$-axis, opens to the right. For $`x=3`$: points $`(3,6)`$ and $`(3,-6)`$. (Focus $`(3,0)`$, directrix $`x=-3`$.)

## 4. Verification and Consistency Checks

- **Points:** $`6^2=36=12\cdot3`$ ✔; $`(-6)^2=36`$ ✔.
- **Focus–directrix property for $`(3,6)`$:** distance to $`F=(3,0)`$ is $`6`$; distance to the line $`x=-3`$ is $`3-(-3)=6`$ ✔.
- **Another point:** $`x=12\Rightarrow y=\pm12`$; $`144=12\cdot12`$ ✔.
