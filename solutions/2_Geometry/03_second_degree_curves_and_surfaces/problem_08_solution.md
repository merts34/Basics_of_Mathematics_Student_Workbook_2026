# Exercise 8. Sphere

## 1. Problem Statement

Reduce

```math
x^2+y^2+z^2-4x+2y-6z-2=0
```

to canonical form. Find the center and radius. Give two points on the sphere and check them in the equation.

**What we are looking for:** the canonical form $`(x-x_0)^2+(y-y_0)^2+(z-z_0)^2=r^2`$, center, radius, and two checked points.

## 2. Theoretical Background and Concepts

- A sphere with center $`(x_0,y_0,z_0)`$ and radius $`r`$ is the set of points at distance $`r`$ from the center:
  $`\displaystyle (x-x_0)^2+(y-y_0)^2+(z-z_0)^2=r^2.`$
- We obtain it by completing the square in each variable separately — exactly as for a circle, with one more variable.

## 3. Detailed Step-by-Step Solution

### Step 1 – Grouping

```math
(x^2-4x)+(y^2+2y)+(z^2-6z)=2.
```

<sub>Explanation: I collect the terms of each variable and move the constant to the right.</sub>

### Step 2 – Completing the squares

```math
x^2-4x=(x-2)^2-4,\quad y^2+2y=(y+1)^2-1,\quad z^2-6z=(z-3)^2-9.
```

<sub>Explanation: half of each linear coefficient goes into the bracket, and I subtract its square: 4, 1 and 9.</sub>

### Step 3 – Canonical form

```math
(x-2)^2+(y+1)^2+(z-3)^2=2+4+1+9=16.
```

<sub>Explanation: moving the subtracted constants to the right gives 16.</sub>

### Step 4 – Center and radius

```math
\text{center } C=(2,-1,3),\qquad r=4.
```

<sub>Explanation: the center makes each bracket zero; the radius is √16 = 4.</sub>

### Step 5 – Two points and checks

Move 4 units from the center along the $`x`$-axis and along the $`z`$-axis:

```math
P_1=(6,-1,3),\qquad P_2=(2,-1,7).
```

| Point | Original equation | |
|---|---|---|
| $`P_1=(6,-1,3)`$ | $`36+1+9-24-2-18-2=0`$ | ✔ |
| $`P_2=(2,-1,7)`$ | $`4+1+49-8-2-42-2=0`$ | ✔ |

<sub>Explanation: points 4 units from the center in a coordinate direction are certainly on the sphere; substituting them into the original equation gives 0, as it should.</sub>

### Final Answer

```math
(x-2)^2+(y+1)^2+(z-3)^2=16,\qquad \text{center }(2,-1,3),\qquad r=4.
```

Points on the sphere: $`(6,-1,3)`$ and $`(2,-1,7)`$.

## 4. Verification and Consistency Checks

- **Center in the original left side:** $`4+1+9-8-2-18-2=-16=-r^2`$ ✔ (the left side equals $`(\dots)^2+(\dots)^2+(\dots)^2-16`$).
- **A non-axis point:** $`(2+\frac{4}{\sqrt2},\,-1,\,3+\frac{4}{\sqrt2})`$ is at distance $`\sqrt{8+8}=4`$ from $`C`$ ✔.
