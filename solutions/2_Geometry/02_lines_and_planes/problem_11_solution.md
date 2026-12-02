# Exercise 11. Plane Containing a Line and a Point

## 1. Problem Statement

Find the equation of the plane containing

```math
(x,y,z)=(1,0,2)+t(1,1,-1)
```

and the point $`P=(0,2,1)`$. Check that both the entire line and the point lie in the plane you obtain.

**What we are looking for:** two independent directions in the plane, a normal vector, the equation, and checks.

## 2. Theoretical Background and Concepts

- A plane is determined by a point and two non-parallel directions.
- The line gives a point $`p_0=(1,0,2)`$ and a direction $`v=(1,1,-1)`$. A second direction is $`w=\overrightarrow{p_0P}`$, provided $`P`$ is not on the line.
- Normal: $`n=v\times w`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Second direction

```math
w=P-p_0=(0-1,\ 2-0,\ 1-2)=(-1,2,-1).
```

$`w`$ is not a multiple of $`v=(1,1,-1)`$ (the first coordinates would need factor $`-1`$, the second factor $`2`$), so $`P`$ is not on the line and the two directions are independent.

<sub>Explanation: the arrow from a point of the line to P lies in the plane. It's not parallel to the line's direction, so together they span the plane.</sub>

### Step 2 – Normal vector

```math
n=v\times w=\big(1\cdot(-1)-(-1)\cdot2,\ \ (-1)\cdot(-1)-1\cdot(-1),\ \ 1\cdot2-1\cdot(-1)\big)=(1,2,3).
```

<sub>Explanation: the cross product of the two in-plane directions gives a vector perpendicular to the plane.</sub>

### Step 3 – Equation

```math
1(x-1)+2(y-0)+3(z-2)=0\quad\Longrightarrow\quad x+2y+3z=7.
```

<sub>Explanation: point-normal form with the point (1, 0, 2) of the line; the constants give 1 + 6 = 7.</sub>

### Step 4 – Checks

- **Point $`P`$:** $`0+4+3=7`$ ✔
- **Whole line:** for every $`t`$,
  $`\displaystyle (1+t)+2t+3(2-t)=1+t+2t+6-3t=7. \ ✔`$

<sub>Explanation: substituting a general point of the line gives 7 for all t, so the entire line lies in the plane, not just one point.</sub>

### Final Answer

```math
x+2y+3z=7.
```

## 4. Verification and Consistency Checks

- **Normal ⟂ directions:** $`n\cdot v=1+2-3=0`$ ✔, $`n\cdot w=-1+4-3=0`$ ✔.
- **Why the whole line works:** $`n\cdot v=0`$ means the expression $`x+2y+3z`$ does not change along the line, so one point on the plane is enough. ✔
