# Exercise 7. A Line Relative to a Plane

## 1. Problem Statement

For

```math
L:(x,y,z)=(1,1,0)+t(1,-1,0),\qquad \Pi:x+y+z=2,
```

determine whether the line intersects the plane at one point, is parallel to it, or lies in it. Explain the role of the dot product of the direction vector and the normal vector.

**What we are looking for:** the relative position of $`L`$ and $`\Pi`$ and the role of $`v\cdot n`$.

## 2. Theoretical Background and Concepts

For $`L:p+tv`$ and $`\Pi:n\cdot x=d`$, substitute the line into the plane:

```math
n\cdot(p+tv)=d\iff t\,(v\cdot n)=d-n\cdot p.
```

- $`v\cdot n\neq0`$ → exactly one $`t`$ → **one intersection point**.
- $`v\cdot n=0`$ and $`n\cdot p=d`$ → true for all $`t`$ → **line lies in the plane**.
- $`v\cdot n=0`$ and $`n\cdot p\neq d`$ → no $`t`$ → **parallel, no common points**.

## 3. Detailed Step-by-Step Solution

### Step 1 – Direction vs. normal

```math
v=(1,-1,0),\quad n=(1,1,1),\qquad v\cdot n=1-1+0=0.
```

So the line is parallel to the plane or lies in it.

<sub>Explanation: the dot product is zero, so the direction of the line is perpendicular to the normal, which means the line runs "along" the plane and never cuts through it at a single point.</sub>

### Step 2 – Is the line's point in the plane?

```math
p=(1,1,0):\quad 1+1+0=2=d.
```

The point $`p`$ lies in $`\Pi`$.

<sub>Explanation: the starting point of the line satisfies the plane equation, so the line touches the plane.</sub>

### Step 3 – Conclusion

A line parallel to the plane and having one point in it lies **entirely in the plane**. Indeed, for every $`t`$:
```math
(1+t)+(1-t)+0=2. \ ✔
```

<sub>Explanation: substituting the general point of the line gives 2 for every t, so every point of the line is in the plane.</sub>

### Step 4 – Role of $`v\cdot n`$

$`v\cdot n`$ is the coefficient of $`t`$ in the equation $`t\,(v\cdot n)=d-n\cdot p`$. It measures how fast the line "climbs" in the normal direction:

- if $`v\cdot n\neq0`$, moving along the line changes the value of $`n\cdot x`$, so it reaches the value $`d`$ exactly once → one intersection point;
- if $`v\cdot n=0`$, the value $`n\cdot x`$ is **constant** along the line, so the line is either completely in the plane or never touches it.

<sub>Explanation: the dot product tells whether moving along the line moves you toward or away from the plane. If it's zero, you stay at the same "height" above the plane forever.</sub>

### Final Answer

$`v\cdot n=0`$ and the point $`(1,1,0)`$ satisfies $`x+y+z=2`$, so the line $`L`$ **lies in the plane** $`\Pi`$.

## 4. Verification and Consistency Checks

- **Two more points:** $`t=1`$: $`(2,0,0)`$, $`2+0+0=2`$ ✔; $`t=-3`$: $`(-2,4,0)`$, $`-2+4+0=2`$ ✔.
- **Counter-case:** shifting the line to start at $`(1,1,1)`$ would give $`n\cdot p=3\neq2`$, and the line would be parallel with no common points — showing that the second test (Step 2) is really needed. ✔
