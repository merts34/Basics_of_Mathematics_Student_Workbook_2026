# Exercise 13. Do Four Points Lie in One Plane?

## 1. Problem Statement

Given

```math
A=(0,0,0),\qquad B=(1,2,0),\qquad C=(0,1,1),\qquad D=(2,5,1).
```

1. Construct $`\overrightarrow{AB}`$ and $`\overrightarrow{AC}`$.
2. Find $`n=\overrightarrow{AB}\times\overrightarrow{AC}`$.
3. Construct $`\overrightarrow{AD}`$ and check whether $`\overrightarrow{AD}\cdot n=0`$.
4. Based on this, decide whether $`D`$ lies in the plane determined by $`A,B,C`$, and justify the criterion.

**What we are looking for:** the vectors, the normal $`n`$, the dot product $`\overrightarrow{AD}\cdot n`$, and a decision about coplanarity.

## 2. Theoretical Background and Concepts

- $`n=\overrightarrow{AB}\times\overrightarrow{AC}`$ is perpendicular to the plane through $`A,B,C`$.
- **Criterion:** a point $`D`$ lies in this plane $`\iff`$ the vector $`\overrightarrow{AD}`$ lies in the plane $`\iff`$ $`\overrightarrow{AD}\perp n`$ $`\iff`$ $`\overrightarrow{AD}\cdot n=0`$.
- The number $`\overrightarrow{AD}\cdot(\overrightarrow{AB}\times\overrightarrow{AC})`$ is the **scalar triple product**; its absolute value is the volume of the parallelepiped spanned by the three vectors.

## 3. Detailed Step-by-Step Solution

### Step 1 – $`\overrightarrow{AB}`$ and $`\overrightarrow{AC}`$

```math
\overrightarrow{AB}=(1,2,0),\qquad \overrightarrow{AC}=(0,1,1).
```

<sub>Explanation: A is the origin, so the vectors are just the coordinates of B and C.</sub>

### Step 2 – Normal vector

```math
n=\overrightarrow{AB}\times\overrightarrow{AC}=\big(2\cdot1-0\cdot1,\ \ 0\cdot0-1\cdot1,\ \ 1\cdot1-2\cdot0\big)=(2,\ -1,\ 1).
```

<sub>Explanation: the cross product gives a vector perpendicular to the plane through A, B and C.</sub>

### Step 3 – $`\overrightarrow{AD}`$ and the dot product

```math
\overrightarrow{AD}=(2,5,1),\qquad \overrightarrow{AD}\cdot n=2\cdot2+5\cdot(-1)+1\cdot1=4-5+1=0.
```

<sub>Explanation: I test whether the arrow from A to D is perpendicular to the normal vector; the dot product is zero, so it is.</sub>

### Step 4 – Decision and justification

Since $`\overrightarrow{AD}\cdot n=0`$, the vector $`\overrightarrow{AD}`$ is perpendicular to the normal, so it lies in the plane through $`A`$. Because it starts at $`A`$, its endpoint $`D`$ also lies in the plane. **The four points are coplanar.**

Why the criterion works: the plane consists exactly of the points $`P`$ for which $`\overrightarrow{AP}`$ has no component in the direction of $`n`$. If $`\overrightarrow{AD}\cdot n\neq0`$, $`D`$ would be "above" or "below" the plane, and the parallelepiped spanned by $`\overrightarrow{AB},\overrightarrow{AC},\overrightarrow{AD}`$ would have nonzero volume.

<sub>Explanation: a point is in the plane exactly when the arrow from A to it doesn't go up or down along the normal. Zero dot product means no such movement, so D is in the plane. The flat "box" built on the three arrows has volume zero.</sub>

### Final Answer

```math
\overrightarrow{AB}=(1,2,0),\ \overrightarrow{AC}=(0,1,1),\ n=(2,-1,1),\ \overrightarrow{AD}=(2,5,1),\ \overrightarrow{AD}\cdot n=0.
```

$`D`$ lies in the plane of $`A,B,C`$; all four points are coplanar.

## 4. Verification and Consistency Checks

- **Plane equation:** through $`A=(0,0,0)`$ with normal $`(2,-1,1)`$: $`2x-y+z=0`$. Check: $`B`$: $`2-2+0=0`$ ✔, $`C`$: $`0-1+1=0`$ ✔, $`D`$: $`4-5+1=0`$ ✔.
- **Linear combination:** $`\overrightarrow{AD}=2\overrightarrow{AB}+\overrightarrow{AC}=(2,4,0)+(0,1,1)=(2,5,1)`$ ✔ — $`\overrightarrow{AD}`$ is a combination of the in-plane vectors, so it lies in the plane.
- **Determinant (triple product):** $`\det\begin{pmatrix}1&2&0\\0&1&1\\2&5&1\end{pmatrix}=1(1-5)-2(0-2)+0=-4+4=0`$. ✔
