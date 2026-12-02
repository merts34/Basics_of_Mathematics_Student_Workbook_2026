# Exercise 2. A Line in Space

## 1. Problem Statement

Given

```math
L:(x,y,z)=(2,-1,3)+t(1,2,-2).
```

State a point on the line and its direction vector, check whether $`P=(4,3,-1)`$ lies on $`L`$, and find the point corresponding to $`t=-1`$.

**What we are looking for:** a point and direction of $`L`$, a membership test for $`P`$, and the point for $`t=-1`$.

## 2. Theoretical Background and Concepts

- Parametric form "point + direction": $`L=\{p_0+t\,v:\ t\in\mathbb R\}`$. Here $`p_0`$ is the point for $`t=0`$, and $`v`$ is the direction vector.
- A point $`P`$ lies on $`L`$ $`\iff`$ there is **one** value of $`t`$ satisfying **all three** coordinate equations, i.e. $`P-p_0`$ is a multiple of $`v`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Point and direction

```math
p_0=(2,-1,3),\qquad v=(1,2,-2).
```

<sub>Explanation: the fixed part of the formula is a point on the line (t = 0), and the vector multiplied by t is the direction.</sub>

### Step 2 – Does $`P=(4,3,-1)`$ lie on $`L`$?

We need one $`t`$ with

```math
2+t=4,\qquad -1+2t=3,\qquad 3-2t=-1.
```

From the first equation $`t=2`$. Check the others: $`-1+2\cdot2=3`$ ✔ and $`3-2\cdot2=-1`$ ✔. The same $`t=2`$ works for all three coordinates, so **$`P`$ lies on $`L`$**.

Equivalently: $`P-p_0=(2,4,-4)=2(1,2,-2)=2v`$.

<sub>Explanation: I find t from the first coordinate and check that the same t gives the other two coordinates. It does, so P is on the line, at parameter t = 2.</sub>

### Step 3 – Point for $`t=-1`$

```math
(2,-1,3)+(-1)(1,2,-2)=(2-1,\ -1-2,\ 3+2)=(1,-3,5).
```

<sub>Explanation: I put t = −1 into the formula; this means moving one step against the direction vector.</sub>

### Final Answer

- Point on $`L`$: $`(2,-1,3)`$; direction vector: $`(1,2,-2)`$.
- $`P=(4,3,-1)`$ lies on $`L`$ (for $`t=2`$).
- For $`t=-1`$: the point $`(1,-3,5)`$.

## 4. Verification and Consistency Checks

- **Collinearity check:** $`(1,-3,5)-(2,-1,3)=(-1,-2,2)=-v`$, so the point for $`t=-1`$ is on $`L`$. ✔
- **Counterexample check:** a point such as $`(4,3,0)`$ would give $`t=2`$ from $`x`$ and $`y`$, but $`3-2\cdot2=-1\neq0`$, so it would not lie on $`L`$ — the test really uses all three coordinates. ✔
