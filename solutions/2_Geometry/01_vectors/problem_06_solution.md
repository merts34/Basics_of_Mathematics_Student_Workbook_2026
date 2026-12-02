# Exercise 6. Projection and Perpendicular Component

## 1. Problem Statement

Find the projection of $`u=(4,2)`$ onto the direction $`v=(1,1)`$. Then compute

```math
r=u-\mathrm{proj}_v u
```

and verify that $`r\cdot v=0`$. Explain this result geometrically.

**What we are looking for:** the projection vector, the remainder $`r`$, a perpendicularity check, and a geometric explanation.

## 2. Theoretical Background and Concepts

- The **orthogonal projection** of $`u`$ onto the direction of $`v\neq0`$ is
  $`\displaystyle \mathrm{proj}_v u=\frac{u\cdot v}{v\cdot v}\,v.`$
  It is the "shadow" of $`u`$ on the line spanned by $`v`$, when light falls perpendicularly onto that line.
- The remainder $`r=u-\mathrm{proj}_vu`$ is the component of $`u`$ **perpendicular** to $`v`$, so $`u=\mathrm{proj}_vu+r`$ splits $`u`$ into a parallel and a perpendicular part.

## 3. Detailed Step-by-Step Solution

### Step 1 – Dot products

```math
u\cdot v=4\cdot1+2\cdot1=6,\qquad v\cdot v=1+1=2.
```

<sub>Explanation: I need two numbers for the formula: how much u points along v (6), and the squared length of v (2).</sub>

### Step 2 – Projection

```math
\mathrm{proj}_v u=\frac62\,(1,1)=3(1,1)=(3,3).
```

<sub>Explanation: the coefficient 6/2 = 3 tells me how many copies of v make up the shadow of u on the line of v.</sub>

### Step 3 – Perpendicular component

```math
r=u-\mathrm{proj}_vu=(4,2)-(3,3)=(1,-1).
```

<sub>Explanation: whatever is left after removing the parallel part is the part of u that sticks out sideways from the line.</sub>

### Step 4 – Checking $`r\cdot v=0`$

```math
r\cdot v=1\cdot1+(-1)\cdot1=0. \ ✔
```

<sub>Explanation: the dot product is zero, so r is perpendicular to v.</sub>

### Step 5 – Geometric explanation

The projection is defined as the point on the line of $`v`$ that we reach by dropping a **perpendicular** from the tip of $`u`$. The vector $`r`$ is exactly that perpendicular segment, going from the foot of the perpendicular to the tip of $`u`$, so it must be perpendicular to $`v`$. The vectors $`\mathrm{proj}_vu`$, $`r`$ and $`u`$ form a **right triangle**, with $`u`$ as the hypotenuse.

Algebraically: $`r\cdot v=u\cdot v-\frac{u\cdot v}{v\cdot v}\,v\cdot v=u\cdot v-u\cdot v=0`$ for any $`u,v`$.

<sub>Explanation: the projection is the foot of the perpendicular dropped from the tip of u to the line, so the leftover piece r is that perpendicular itself. Together they make a right triangle.</sub>

### Final Answer

```math
\mathrm{proj}_v u=(3,3),\qquad r=(1,-1),\qquad r\cdot v=0.
```

$`u`$ is split into a part along $`v`$ and a part perpendicular to $`v`$; they form a right triangle with hypotenuse $`u`$.

## 4. Verification and Consistency Checks

- **Sum:** $`(3,3)+(1,-1)=(4,2)=u`$. ✔
- **Pythagoras:** $`\|u\|^2=16+4=20`$ and $`\|\mathrm{proj}_vu\|^2+\|r\|^2=18+2=20`$. ✔
