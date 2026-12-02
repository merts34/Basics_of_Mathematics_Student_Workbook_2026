# Exercise 12. A Normal Vector to a Plane

## 1. Problem Statement

Given $`A=(1,0,2)`$, $`B=(2,1,0)`$, and $`C=(0,3,1)`$. Construct two vectors lying in the plane, find a vector perpendicular to both, and check the perpendicularity using dot products.

**What we are looking for:** two in-plane vectors, a normal vector $`n`$, and two dot-product checks.

## 2. Theoretical Background and Concepts

- Three non-collinear points determine a plane. The vectors $`\overrightarrow{AB}`$ and $`\overrightarrow{AC}`$ lie in this plane.
- A **normal vector** is perpendicular to every vector in the plane; it is enough to be perpendicular to two non-parallel in-plane vectors.
- The cross product $`\overrightarrow{AB}\times\overrightarrow{AC}`$ is perpendicular to both factors, so it is a normal vector.

## 3. Detailed Step-by-Step Solution

### Step 1 – In-plane vectors

```math
\overrightarrow{AB}=B-A=(1,1,-2),\qquad \overrightarrow{AC}=C-A=(-1,3,-1).
```

<sub>Explanation: both vectors start at A and end at another point of the plane, so they lie in the plane.</sub>

### Step 2 – Normal vector by the cross product

```math
n=\overrightarrow{AB}\times\overrightarrow{AC}=\big(1\cdot(-1)-(-2)\cdot3,\ \ (-2)\cdot(-1)-1\cdot(-1),\ \ 1\cdot3-1\cdot(-1)\big)=(5,\ 3,\ 4).
```

<sub>Explanation: the cross product of two vectors in the plane is perpendicular to the plane. First coordinate: −1 + 6 = 5; second: 2 + 1 = 3; third: 3 + 1 = 4.</sub>

### Step 3 – Checking perpendicularity

```math
n\cdot\overrightarrow{AB}=5\cdot1+3\cdot1+4\cdot(-2)=5+3-8=0,
```

```math
n\cdot\overrightarrow{AC}=5\cdot(-1)+3\cdot3+4\cdot(-1)=-5+9-4=0.
```

<sub>Explanation: both dot products are zero, so n is perpendicular to both vectors and therefore to the whole plane.</sub>

### Final Answer

```math
\overrightarrow{AB}=(1,1,-2),\qquad \overrightarrow{AC}=(-1,3,-1),\qquad n=(5,3,4).
```

Any nonzero multiple of $`n`$ is also a normal vector.

## 4. Verification and Consistency Checks

- **Plane equation as a check:** with $`n=(5,3,4)`$ and point $`A`$: $`5(x-1)+3y+4(z-2)=0`$, i.e. $`5x+3y+4z=13`$.
  - $`A`$: $`5+0+8=13`$ ✔
  - $`B`$: $`10+3+0=13`$ ✔
  - $`C`$: $`0+9+4=13`$ ✔
- **Non-collinearity:** $`n\neq0`$, so the three points really determine a plane. ✔
