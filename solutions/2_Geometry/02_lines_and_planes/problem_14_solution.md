# Exercise 14. Contrast: Intersection and Parallelism

## 1. Problem Statement

From the point $`P=(0,0,1)`$, two lines are drawn with direction vectors

```math
v_1=(2,1,-1),\qquad v_2=(2,1,0).
```

For each line, analyze its position relative to the plane $`z=0`$.

For the line that intersects the plane, find the intersection point. For the other line, explain how you can recognize parallelism without solving an equation.

**What we are looking for:** the position of each line relative to $`z=0`$, the intersection point for one, and a quick parallelism argument for the other.

## 2. Theoretical Background and Concepts

- Plane $`z=0`$ has normal $`n=(0,0,1)`$.
- For a line $`p+tv`$: $`v\cdot n\neq0`$ → one intersection point; $`v\cdot n=0`$ → parallel (or contained, if $`p`$ is in the plane).
- Here $`v\cdot n`$ is simply the **$`z`$-coordinate of $`v`$**: it says how fast the line changes height.

## 3. Detailed Step-by-Step Solution

### Step 1 – Line $`L_1:(0,0,1)+t(2,1,-1)`$

$`v_1\cdot n=-1\neq0`$ → $`L_1`$ **intersects** the plane at one point.

```math
z=1-t=0\ \Rightarrow\ t=1,\qquad L_1(1)=(2,1,0).
```

<sub>Explanation: the line goes down by 1 in z for each step, starting at height 1, so after exactly one step it reaches the floor z = 0, at the point (2, 1, 0).</sub>

### Step 2 – Line $`L_2:(0,0,1)+t(2,1,0)`$

$`v_2\cdot n=0`$ → $`L_2`$ is **parallel** to the plane. Since $`P`$ has $`z=1\neq0`$, it is not in the plane, so $`L_2`$ has **no common points** with it.

<sub>Explanation: this direction has no z-component, so the line stays at height 1 forever and never reaches z = 0.</sub>

### Step 3 – Recognizing parallelism without solving

The $`z`$-coordinate of every point of $`L_2`$ is $`1+0\cdot t=1`$ — constant. Just by looking at the third coordinate of $`v_2`$ (which is $`0`$) we know the line moves only horizontally, staying at height $`1`$ above the plane $`z=0`$. No equation needs to be solved.

<sub>Explanation: the zero in the last coordinate of the direction vector tells me immediately that the height never changes, so the line is parallel to the floor.</sub>

### Final Answer

- $`L_1`$ (direction $`v_1`$) intersects $`z=0`$ at $`(2,1,0)`$.
- $`L_2`$ (direction $`v_2`$) is parallel to $`z=0`$ and stays at height $`z=1`$; this is visible from $`v_2\cdot n=0`$ (the $`z`$-component of $`v_2`$ is $`0`$).

## 4. Verification and Consistency Checks

- **Intersection point:** $`(2,1,0)`$ has $`z=0`$ ✔ and $`(2,1,0)-(0,0,1)=(2,1,-1)=v_1`$ ✔ (so it is on $`L_1`$ with $`t=1`$).
- **Distance of $`L_2`$ to the plane:** constant and equal to $`1`$ for all points, as expected for a parallel line. ✔
- **The contrast:** the two directions differ only in the third coordinate ($`-1`$ vs $`0`$), and exactly this coordinate decides the outcome. ✔
