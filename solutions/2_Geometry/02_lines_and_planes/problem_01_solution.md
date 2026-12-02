# Exercise 1. Line Through Two Points

## 1. Problem Statement

Find the equation of the line through $`A=(1,2)`$ and $`B=(4,-1)`$ in parametric and general form. Identify a direction vector and an example of a normal vector. Check that both points satisfy the equation you obtain.

**What we are looking for:** a parametric equation, a general equation $`ax+by+c=0`$, a direction vector, a normal vector, and a check with $`A`$ and $`B`$.

## 2. Theoretical Background and Concepts

- **Parametric form:** a line is "a point + multiples of a direction": $`(x,y)=A+t\,v`$, $`t\in\mathbb R`$, where $`v`$ is a **direction vector** (parallel to the line).
- **General form:** $`ax+by+c=0`$, where $`n=(a,b)`$ is a **normal vector** (perpendicular to the line).
- In the plane, if $`v=(v_1,v_2)`$ is a direction vector, then $`n=(v_2,-v_1)`$ is a normal vector, because $`n\cdot v=v_2v_1-v_1v_2=0`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Direction vector

```math
v=\overrightarrow{AB}=B-A=(4-1,\ -1-2)=(3,-3).
```

A simpler parallel choice is $`(1,-1)`$.

<sub>Explanation: the arrow from A to B lies along the line, so it is a direction vector. Any nonzero multiple works too, so I can simplify it to (1, −1).</sub>

### Step 2 – Parametric form

```math
(x,y)=(1,2)+t(3,-3),\qquad\text{i.e.}\qquad x=1+3t,\ \ y=2-3t,\quad t\in\mathbb R.
```

<sub>Explanation: start at A and move any multiple t of the direction vector; t = 0 gives A and t = 1 gives B.</sub>

### Step 3 – Normal vector

From $`v=(3,-3)`$: $`n=(-3,-3)`$, or more simply $`n=(1,1)`$. Check: $`(1,1)\cdot(3,-3)=3-3=0`$.

<sub>Explanation: a normal vector must be perpendicular to the direction; swapping the coordinates and changing one sign does that. I simplify it to (1, 1).</sub>

### Step 4 – General form

With $`n=(1,1)`$ and the point $`A=(1,2)`$:

```math
1\cdot(x-1)+1\cdot(y-2)=0\quad\Longrightarrow\quad x+y-3=0.
```

<sub>Explanation: a point (x, y) is on the line exactly when the vector from A to it is perpendicular to n, which gives this equation.</sub>

### Step 5 – Checking both points

- $`A=(1,2)`$: $`1+2-3=0`$ ✔
- $`B=(4,-1)`$: $`4-1-3=0`$ ✔

<sub>Explanation: both given points satisfy the general equation, so it describes the right line.</sub>

### Final Answer

- Parametric: $`(x,y)=(1,2)+t(3,-3)`$, $`t\in\mathbb R`$.
- General: $`x+y-3=0`$.
- Direction vector: $`v=(3,-3)`$ (or $`(1,-1)`$); normal vector: $`n=(1,1)`$.

## 4. Verification and Consistency Checks

- **Parametric → general:** from $`x=1+3t`$, $`y=2-3t`$ we get $`x+y=3`$ for every $`t`$. ✔
- **Parameter for $`B`$:** $`t=1`$ gives $`(4,-1)=B`$. ✔
- **Slope:** $`y=-x+3`$ has slope $`-1`$, and the direction $`(1,-1)`$ also has slope $`-1`$. ✔
