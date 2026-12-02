# Exercise 10. Triangle Area from Vectors

## 1. Problem Statement

The points $`A=(0,0,0)`$, $`B=(2,1,0)`$, and $`C=(1,3,2)`$ form a triangle. Construct $`\overrightarrow{AB}`$ and $`\overrightarrow{AC}`$, compute the area of the parallelogram using the cross product, and then find the area of the triangle. Explain the factor $`\frac12`$.

**What we are looking for:** the two edge vectors, the parallelogram area, the triangle area, and the reason for $`\tfrac12`$.

## 2. Theoretical Background and Concepts

- The length of the cross product equals the area of the parallelogram spanned by the two vectors:
  $`\displaystyle \text{Area}_{\text{parallelogram}}=\|\overrightarrow{AB}\times\overrightarrow{AC}\|.`$
- Triangle $`ABC`$ is half of that parallelogram:
  $`\displaystyle \text{Area}_{\triangle}=\tfrac12\|\overrightarrow{AB}\times\overrightarrow{AC}\|.`$

## 3. Detailed Step-by-Step Solution

### Step 1 – Edge vectors

```math
\overrightarrow{AB}=B-A=(2,1,0),\qquad \overrightarrow{AC}=C-A=(1,3,2).
```

<sub>Explanation: since A is the origin, the vectors from A are just the coordinates of B and C.</sub>

### Step 2 – Cross product

```math
\overrightarrow{AB}\times\overrightarrow{AC}=\big(1\cdot2-0\cdot3,\ \ 0\cdot1-2\cdot2,\ \ 2\cdot3-1\cdot1\big)=(2,\ -4,\ 5).
```

<sub>Explanation: I apply the cross-product formula; the result is a vector perpendicular to the triangle.</sub>

### Step 3 – Area of the parallelogram

```math
\|(2,-4,5)\|=\sqrt{4+16+25}=\sqrt{45}=3\sqrt5\approx6.71.
```

<sub>Explanation: the length of the cross product is the area of the parallelogram built on AB and AC.</sub>

### Step 4 – Area of the triangle

```math
\text{Area}_{\triangle ABC}=\frac12\cdot3\sqrt5=\frac{3\sqrt5}{2}\approx3.35.
```

<sub>Explanation: the triangle is exactly half of the parallelogram, so I divide by 2.</sub>

### Step 5 – Why $`\tfrac12`$

The parallelogram has vertices $`A,\ B,\ C,\ D=B+C-A=(3,4,2)`$. Its diagonal $`BC`$ cuts it into two **congruent triangles**, $`ABC`$ and $`DCB`$ (opposite sides of a parallelogram are equal). So each triangle has exactly half of the parallelogram's area.

<sub>Explanation: a diagonal cuts a parallelogram into two identical triangles, so one triangle is half of the parallelogram.</sub>

### Final Answer

```math
\overrightarrow{AB}=(2,1,0),\quad \overrightarrow{AC}=(1,3,2),\quad \overrightarrow{AB}\times\overrightarrow{AC}=(2,-4,5),
```

```math
\text{Area}_{\text{parallelogram}}=3\sqrt5,\qquad \text{Area}_{\triangle ABC}=\frac{3\sqrt5}{2}\approx3.35.
```

## 4. Verification and Consistency Checks

- **Lagrange identity:** $`\|\overrightarrow{AB}\|^2\|\overrightarrow{AC}\|^2-(\overrightarrow{AB}\cdot\overrightarrow{AC})^2=5\cdot14-5^2=70-25=45=\|(2,-4,5)\|^2`$. ✔
- **Angle formula:** $`\cos\angle A=\frac{5}{\sqrt5\sqrt{14}}`$, $`\sin\angle A=\sqrt{1-\frac{25}{70}}=\sqrt{\frac{45}{70}}`$, and $`\tfrac12\|AB\|\|AC\|\sin\angle A=\tfrac12\sqrt{70}\sqrt{\tfrac{45}{70}}=\tfrac12\sqrt{45}`$. ✔
- **Perpendicularity:** $`(2,-4,5)\cdot(2,1,0)=0`$ ✔, $`(2,-4,5)\cdot(1,3,2)=2-12+10=0`$ ✔.
