# Exercise 11. Two Similar Surfaces

## 1. Problem Statement

Compare

```math
x^2+y^2-z^2=1\qquad\text{and}\qquad x^2+y^2-z^2=-1.
```

For several values $`z=c`$, check whether the cross-section exists and what its radius is. Based on this, describe qualitatively the difference between the surfaces and make sketches.

**What we are looking for:** the horizontal cross-sections of both surfaces for several heights, and the qualitative difference between them.

## 2. Theoretical Background and Concepts

- Substituting $`z=c`$ gives $`x^2+y^2=R^2`$, a circle centered on the $`z`$-axis with radius $`R`$ — **if** the right side is $`\ge0`$.
- Both surfaces are **surfaces of revolution** around the $`z`$-axis (they depend on $`x,y`$ only through $`x^2+y^2`$).

## 3. Detailed Step-by-Step Solution

### Step 1 – Surface 1: $`x^2+y^2=1+c^2`$

```math
R(c)=\sqrt{1+c^2}.
```

| $`c`$ | $`0`$ | $`\pm1`$ | $`\pm2`$ | $`\pm3`$ |
|---|---|---|---|---|
| $`R`$ | $`1`$ | $`\sqrt2\approx1.41`$ | $`\sqrt5\approx2.24`$ | $`\sqrt{10}\approx3.16`$ |

The right side $`1+c^2\ge1>0`$ **always**, so every horizontal section exists; the smallest one is the circle of radius $`1`$ at $`z=0`$ (the "waist").

<sub>Explanation: for this surface the radius is never zero; at height 0 it is 1 and it grows as I go up or down. So the surface is one connected tube that is narrowest in the middle.</sub>

### Step 2 – Surface 2: $`x^2+y^2=c^2-1`$

| $`c`$ | $`0`$ | $`\pm0.5`$ | $`\pm1`$ | $`\pm2`$ | $`\pm3`$ |
|---|---|---|---|---|---|
| section | none | none | point $`(0,0,\pm1)`$ | $`R=\sqrt3\approx1.73`$ | $`R=\sqrt8\approx2.83`$ |

- For $`|c|<1`$: $`c^2-1<0`$, **no** points.
- For $`|c|=1`$: a single point.
- For $`|c|>1`$: circles with $`R=\sqrt{c^2-1}`$, growing with $`|c|`$.

<sub>Explanation: here the right side is negative between heights −1 and 1, so there is a gap with no surface at all. Above 1 and below −1 the circles start from a point and grow.</sub>

### Step 3 – Qualitative difference

- **Surface 1** is a **hyperboloid of one sheet**: one connected piece, like a cooling tower or an hourglass-shaped tube, with a circular waist of radius 1 at $`z=0`$.
- **Surface 2** is a **hyperboloid of two sheets**: two separate "bowls", one for $`z\ge1`$ and one for $`z\le-1`$, with vertices $`(0,0,\pm1)`$ and an empty gap between them.

Both have the same asymptotic cone $`x^2+y^2=z^2`$: for large $`|c|`$ both radii are approximately $`|c|`$.

<sub>Explanation: changing the sign of the right side from +1 to −1 changes everything: the first surface has a hole through the middle but is one piece, while the second splits into two separate caps.</sub>

### Sketches

```
   x²+y²-z²=1  (one sheet)          x²+y²-z²=-1  (two sheets)

     \          /                      \          /
      \        /                        \        /
       \      /                          \______/      <- upper sheet, z >= 1
        )    (    <- waist R=1, z=0          o (0,0,1)
       /      \                           (empty for |z| < 1)
      /        \                             o (0,0,-1)
     /          \                         /------\     <- lower sheet, z <= -1
                                         /        \
```

### Final Answer

- $`x^2+y^2-z^2=1`$: sections exist for **all** $`c`$, radius $`\sqrt{1+c^2}\ge1`$ → one connected surface (hyperboloid of one sheet).
- $`x^2+y^2-z^2=-1`$: sections exist only for $`|c|\ge1`$, radius $`\sqrt{c^2-1}`$ → two separate pieces (hyperboloid of two sheets).

## 4. Verification and Consistency Checks

- **Surface 1, $`c=2`$:** point $`(\sqrt5,0,2)`$: $`5+0-4=1`$ ✔.
- **Surface 2, $`c=2`$:** point $`(\sqrt3,0,2)`$: $`3+0-4=-1`$ ✔.
- **Surface 2, $`c=0`$:** $`x^2+y^2=-1`$ is impossible ✔ (no points between the sheets).
