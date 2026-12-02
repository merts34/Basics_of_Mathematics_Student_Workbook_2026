# Exercise 4. Plane Through Three Points

## 1. Problem Statement

Find the equation of the plane through

```math
A=(1,0,0),\quad B=(0,1,0),\quad C=(0,0,1).
```

First construct two vectors lying in the plane, and then use the cross product. Check the resulting equation on all three points.

**What we are looking for:** two in-plane vectors, a normal vector, the equation of the plane, and checks at $`A,B,C`$.

## 2. Theoretical Background and Concepts

- $`\overrightarrow{AB}`$ and $`\overrightarrow{AC}`$ lie in the plane; if they are not parallel, $`n=\overrightarrow{AB}\times\overrightarrow{AC}`$ is a normal vector.
- Then the plane is $`n\cdot(X-A)=0`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – In-plane vectors

```math
\overrightarrow{AB}=B-A=(-1,1,0),\qquad \overrightarrow{AC}=C-A=(-1,0,1).
```

<sub>Explanation: both arrows start at A and end at points of the plane, so they lie in it.</sub>

### Step 2 – Normal vector

```math
n=\overrightarrow{AB}\times\overrightarrow{AC}=\big(1\cdot1-0\cdot0,\ \ 0\cdot(-1)-(-1)\cdot1,\ \ (-1)\cdot0-1\cdot(-1)\big)=(1,1,1).
```

<sub>Explanation: the cross product is perpendicular to both in-plane vectors, so it is perpendicular to the plane.</sub>

### Step 3 – Equation

```math
1\cdot(x-1)+1\cdot y+1\cdot z=0\quad\Longrightarrow\quad x+y+z=1.
```

<sub>Explanation: I use the normal (1, 1, 1) and the point A in the point-normal form and simplify.</sub>

### Step 4 – Checks

- $`A=(1,0,0)`$: $`1+0+0=1`$ ✔
- $`B=(0,1,0)`$: $`0+1+0=1`$ ✔
- $`C=(0,0,1)`$: $`0+0+1=1`$ ✔

<sub>Explanation: all three points satisfy the equation.</sub>

### Final Answer

```math
x+y+z=1.
```

## 4. Verification and Consistency Checks

- **Perpendicularity:** $`n\cdot\overrightarrow{AB}=-1+1+0=0`$ ✔, $`n\cdot\overrightarrow{AC}=-1+0+1=0`$ ✔.
- **Intercepts:** the plane $`x+y+z=1`$ cuts each coordinate axis at $`1`$, i.e. exactly at $`A,B,C`$ — consistent with the symmetric data. ✔
