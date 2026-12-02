# Exercise 3. Plane Through a Point with a Given Normal Vector

## 1. Problem Statement

Find the equation of the plane through $`P=(1,-2,3)`$ and perpendicular to $`n=(2,1,-1)`$. Check the result by substituting the point $`P`$ and explain the role of the normal vector.

**What we are looking for:** the general equation of the plane, a check with $`P`$, and an explanation of the normal vector.

## 2. Theoretical Background and Concepts

- A point $`X=(x,y,z)`$ lies in the plane through $`P`$ with normal $`n`$ $`\iff`$ the vector $`\overrightarrow{PX}`$ lies in the plane $`\iff`$ $`\overrightarrow{PX}\perp n`$:
  $`\displaystyle n\cdot(X-P)=0.`$
- Expanded, this gives the general form $`ax+by+cz=d`$ with $`(a,b,c)=n`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Point-normal equation

```math
2(x-1)+1\cdot(y+2)+(-1)(z-3)=0.
```

<sub>Explanation: the vector from P to any point (x, y, z) of the plane must be perpendicular to n, so their dot product must be zero.</sub>

### Step 2 – Simplifying

```math
2x-2+y+2-z+3=0\quad\Longrightarrow\quad 2x+y-z+3=0\quad(\text{or } 2x+y-z=-3).
```

<sub>Explanation: I multiply out the brackets and collect the constants: −2 + 2 + 3 = 3.</sub>

### Step 3 – Check with $`P`$

```math
2\cdot1+(-2)-3+3=2-2-3+3=0. \ ✔
```

<sub>Explanation: the given point satisfies the equation, so the plane really passes through P.</sub>

### Step 4 – Role of the normal vector

The normal vector $`n=(2,1,-1)`$ fixes the **orientation** ("tilt") of the plane: the plane consists of all directions perpendicular to $`n`$. Its coordinates become the coefficients of $`x,y,z`$ in the equation. The point $`P`$ then fixes the **position** of the plane (the constant term). Planes with the same normal but different constants are parallel.

<sub>Explanation: the normal vector decides which way the plane faces, and its numbers appear in front of x, y, z. The point decides where the plane is, which gives the constant.</sub>

### Final Answer

```math
2x+y-z+3=0.
```

## 4. Verification and Consistency Checks

- **Another point of the plane:** take $`P+(1,0,2)=(2,-2,5)`$; the shift $`(1,0,2)`$ is perpendicular to $`n`$ ($`2+0-2=0`$). Check: $`4-2-5+3=0`$ ✔.
- **Normal read back from the equation:** the coefficients $`(2,1,-1)`$ equal $`n`$. ✔
