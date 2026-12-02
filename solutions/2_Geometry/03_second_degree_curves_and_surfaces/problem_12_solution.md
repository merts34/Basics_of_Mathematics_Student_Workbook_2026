# Exercise 12. Recognizing a Surface from Cross-Sections

## 1. Problem Statement

A certain surface has the following properties:

- the cross-section $`z=0`$ is a point,
- for $`z>0`$, the cross-sections $`z=\text{const}`$ are circles with increasing radius,
- vertical cross-sections through the $`Oz`$ axis are parabolas.

Propose a simple equation for such a surface and justify your choice.

**What we are looking for:** an equation satisfying all three properties, with a check of each property.

## 2. Theoretical Background and Concepts

- "Horizontal sections are circles centered on the $`z`$-axis" means the equation depends on $`x,y`$ only through $`x^2+y^2=r^2`$ (a surface of revolution around $`Oz`$): $`r=f(z)`$ or $`z=g(r)`$.
- "Vertical sections through $`Oz`$ are parabolas" means that in such a plane (where $`r`$ is the distance from the axis) we have $`z=k\,r^2`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Choosing the profile

In a vertical plane through the $`Oz`$ axis, the curve should be a parabola with vertex at the origin (because the section $`z=0`$ is just the point at the origin) and opening upward (because for $`z>0`$ there are sections). The simplest choice is

```math
z=r^2.
```

<sub>Explanation: in a vertical slice through the z-axis the surface must look like a parabola starting at the origin and opening upward, so the simplest profile is z = r².</sub>

### Step 2 – Rotating around $`Oz`$

Replacing $`r^2`$ by $`x^2+y^2`$:

```math
z=x^2+y^2.
```

<sub>Explanation: rotating that parabola around the z-axis turns r² into x² + y², which gives a bowl-shaped surface.</sub>

### Step 3 – Checking the three properties

1. **$`z=0`$:** $`x^2+y^2=0\Rightarrow x=y=0`$ → the single point $`(0,0,0)`$ ✔.
2. **$`z=c>0`$:** $`x^2+y^2=c`$ → circle of radius $`\sqrt c`$, which **increases** with $`c`$ ✔.
3. **Vertical sections through $`Oz`$:** e.g. $`y=0`$ gives $`z=x^2`$, $`x=0`$ gives $`z=y^2`$; in general, in the plane spanned by $`Oz`$ and the unit direction $`(\cos\alpha,\sin\alpha,0)`$ we have $`x=r\cos\alpha`$, $`y=r\sin\alpha`$ and $`z=r^2`$ — a parabola ✔.

<sub>Explanation: each of the three given properties is satisfied: a point at height 0, growing circles above, and parabolas in every vertical plane through the axis.</sub>

### Final Answer

```math
z=x^2+y^2
```

(circular paraboloid). More generally, $`z=k(x^2+y^2)`$ with any $`k>0`$ also works.

## 4. Verification and Consistency Checks

- **Example points:** $`(1,0,1)`$ and $`(0,2,4)`$ satisfy $`z=x^2+y^2`$ ✔.
- **Why not a cone?** The cone $`z=\sqrt{x^2+y^2}`$ also has a point at $`z=0`$ and growing circles, but its vertical sections are **lines** ($`z=|x|`$), not parabolas ✔ — so the third property is what selects the paraboloid.
- **Why not $`z<0`$?** For $`z<0`$ there are no sections, consistent with the description (which mentions only $`z\ge0`$) ✔.
