# Exercise 13. Intersection of a Sphere and a Plane

## 1. Problem Statement

Given the sphere

```math
x^2+y^2+z^2=25
```

and the plane $`z=3`$, find the equation of the intersection curve and its radius. Then describe what happens for $`z=c`$ depending on $`c`$.

**What we are looking for:** the intersection curve for $`z=3`$, its radius, and a general description for $`z=c`$.

## 2. Theoretical Background and Concepts

- The sphere has center $`(0,0,0)`$ and radius $`5`$.
- Intersecting with the horizontal plane $`z=c`$: substitute $`z=c`$ to get $`x^2+y^2=25-c^2`$.
- By Pythagoras: a plane at distance $`|c|`$ from the center cuts a circle of radius $`\sqrt{R^2-c^2}`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Substituting $`z=3`$

```math
x^2+y^2+9=25\quad\Longrightarrow\quad x^2+y^2=16,\qquad z=3.
```

<sub>Explanation: I put z = 3 into the sphere equation; what remains is an equation in x and y.</sub>

### Step 2 – The intersection curve

A **circle** in the plane $`z=3`$, center $`(0,0,3)`$, radius $`r=4`$:

```math
\begin{cases}x^2+y^2=16\\ z=3\end{cases}
```

<sub>Explanation: x² + y² = 16 is a circle of radius 4; it lies at height 3, with its center on the z-axis.</sub>

### Step 3 – Geometric check (Pythagoras)

The center of the sphere, the center of the circle $`(0,0,3)`$, and any point of the circle form a right triangle: $`3^2+r^2=5^2\Rightarrow r=4`$ ✔.

<sub>Explanation: the distance from the sphere's center to the plane (3), the circle's radius, and the sphere's radius (5) form a 3-4-5 right triangle.</sub>

### Step 4 – General case $`z=c`$

```math
x^2+y^2=25-c^2.
```

| Value of $`c`$ | Intersection |
|---|---|
| $`\lvert c\rvert<5`$ | circle with radius $`\sqrt{25-c^2}`$ (largest, $`r=5`$, for $`c=0`$ — a "great circle") |
| $`\lvert c\rvert=5`$ | a single point $`(0,0,\pm5)`$ — the plane is **tangent** to the sphere |
| $`\lvert c\rvert>5`$ | empty — the plane misses the sphere |

<sub>Explanation: the further the plane is from the center, the smaller the circle. At distance 5 the plane just touches the sphere at one point, and beyond that it doesn't meet the sphere at all.</sub>

### Final Answer

For $`z=3`$: the circle $`x^2+y^2=16`$, $`z=3`$, with center $`(0,0,3)`$ and radius $`4`$. For $`z=c`$: a circle of radius $`\sqrt{25-c^2}`$ if $`|c|<5`$, a single point if $`|c|=5`$, and no intersection if $`|c|>5`$.

## 4. Verification and Consistency Checks

- **Point on the circle:** $`(4,0,3)`$: $`16+0+9=25`$ ✔; $`(0,-4,3)`$: $`0+16+9=25`$ ✔.
- **Tangent case:** $`(0,0,5)`$: $`0+0+25=25`$ ✔.
- **Other example:** $`c=4`$: radius $`\sqrt{25-16}=3`$ (the 3-4-5 triangle again, with roles swapped) ✔.
