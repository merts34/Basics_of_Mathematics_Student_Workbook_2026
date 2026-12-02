# Exercise 14. Cone and Cylinder

## 1. Problem Statement

Compare

```math
x^2+y^2=z^2\qquad\text{and}\qquad x^2+y^2=4.
```

For each surface, describe the cross-sections $`z=c`$, $`x=0`$, and $`y=0`$, make a sketch, and explain why the radius of the cross-section depends on $`z`$ in the first case but is constant in the second.

**What we are looking for:** three types of cross-sections for each surface, sketches, and an explanation of the radius behavior.

## 2. Theoretical Background and Concepts

- Both equations involve $`x^2+y^2`$, so both surfaces are symmetric around the $`z`$-axis, and horizontal sections are circles centered on it.
- The right-hand side gives the **squared radius** of the horizontal circle. If it contains $`z`$, the radius changes with height; if it is a constant, it does not.

## 3. Detailed Step-by-Step Solution

### Surface 1: cone $`x^2+y^2=z^2`$

| Section | Equation | Curve |
|---|---|---|
| $`z=c`$ | $`x^2+y^2=c^2`$ | circle of radius $`\lvert c\rvert`$ (a point for $`c=0`$) |
| $`x=0`$ | $`y^2=z^2`$ | two lines $`y=\pm z`$ |
| $`y=0`$ | $`x^2=z^2`$ | two lines $`x=\pm z`$ |

<sub>Explanation: at height c the circle has radius |c|, so it grows linearly with height and shrinks to the vertex at z = 0. Vertical slices through the axis are pairs of crossing lines, the typical cone profile.</sub>

### Surface 2: cylinder $`x^2+y^2=4`$

| Section | Equation | Curve |
|---|---|---|
| $`z=c`$ | $`x^2+y^2=4`$ | circle of radius $`2`$, **for every** $`c`$ |
| $`x=0`$ | $`y^2=4`$ | two parallel lines $`y=\pm2`$ (vertical) |
| $`y=0`$ | $`x^2=4`$ | two parallel lines $`x=\pm2`$ (vertical) |

<sub>Explanation: z does not appear in the equation, so every height gives the same circle of radius 2. Vertical slices are pairs of parallel vertical lines: the walls of a tube.</sub>

### Why the radius behaves differently

In the cone, the radius at height $`z`$ is given by the right-hand side: $`r^2=z^2`$, so $`r=|z|`$ — **proportional to the distance from the vertex**. In the cylinder the equation **does not contain $`z`$ at all**: whatever $`z`$ is, the condition on $`(x,y)`$ is the same, so all horizontal sections are identical circles of radius $`2`$; the surface is the circle $`x^2+y^2=4`$ moved along the whole $`z`$-axis.

<sub>Explanation: the cone's equation ties the radius to the height, so the circles grow as you go up. The cylinder's equation ignores z, so every slice is the same circle.</sub>

### Sketches

```
   Cone x²+y² = z²                 Cylinder x²+y² = 4

     \            /    z = c         |            |
      \__________/    r = |c|        |____________|  r = 2
       \        /                    |            |
        \      /                     |____________|  r = 2
         \    /                      |            |
          \  /                       |____________|  r = 2
           \/  vertex (0,0,0)        |            |
           /\                        |            |
          /  \   (lower nappe)       x = ±2 walls, all heights
```

### Final Answer

- Cone: sections $`z=c`$ are circles of radius $`|c|`$; $`x=0`$ and $`y=0`$ give pairs of lines through the origin ($`y=\pm z`$, $`x=\pm z`$).
- Cylinder: sections $`z=c`$ are circles of radius $`2`$ for every $`c`$; $`x=0`$ and $`y=0`$ give pairs of vertical lines ($`y=\pm2`$, $`x=\pm2`$).

The cone's radius depends on $`z`$ because the equation sets $`r^2=z^2`$; the cylinder's radius is constant because $`z`$ does not appear in its equation.

## 4. Verification and Consistency Checks

- **Cone:** $`(3,4,5)`$: $`9+16=25`$ ✔ (radius $`5`$ at height $`5`$).
- **Cylinder:** $`(2,0,100)`$ and $`(0,-2,-7)`$: $`4=4`$ ✔ for any height.
- **Lines on the cone:** $`(t,0,t)`$ satisfies $`t^2=t^2`$ for all $`t`$ ✔ — the cone is made of straight lines through the vertex.
