# Exercise 12. Intersection Line of Two Planes

## 1. Problem Statement

Find a parametric equation of the line that is the intersection of

```math
x+y+z=3,\qquad x-y+z=1.
```

Find its direction vector in two ways: from the system of equations and from the cross product of the normal vectors. Compare the results.

**What we are looking for:** a parametric description of the intersection line, and its direction obtained in two ways.

## 2. Theoretical Background and Concepts

- The intersection line is the solution set of the $`2\times3`$ system; it has one free variable.
- The line lies in both planes, so its direction is perpendicular to both normals $`n_1,n_2`$; hence it is parallel to $`n_1\times n_2`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Solving the system

Subtract the second equation from the first:

```math
(x+y+z)-(x-y+z)=3-1\ \Rightarrow\ 2y=2\ \Rightarrow\ y=1.
```

Then $`x+z=2`$. Let $`z=s`$ (free): $`x=2-s`$.

```math
(x,y,z)=(2-s,\ 1,\ s)=(2,1,0)+s(-1,0,1),\qquad s\in\mathbb R.
```

<sub>Explanation: subtracting the equations removes x and z and gives y = 1. Then one unknown stays free, which I call s; the solutions form a line.</sub>

### Step 2 – Direction from the system

```math
v_{\text{sys}}=(-1,0,1).
```

<sub>Explanation: the vector multiplied by s is the direction of the line.</sub>

### Step 3 – Direction from the cross product

$`n_1=(1,1,1)`$, $`n_2=(1,-1,1)`$:

```math
n_1\times n_2=\big(1\cdot1-1\cdot(-1),\ \ 1\cdot1-1\cdot1,\ \ 1\cdot(-1)-1\cdot1\big)=(2,0,-2).
```

<sub>Explanation: the line lies in both planes, so its direction is perpendicular to both normals; the cross product gives such a vector.</sub>

### Step 4 – Comparison

```math
(2,0,-2)=-2\cdot(-1,0,1).
```

The two directions are **parallel** (they differ only by the factor $`-2`$), so they describe the same line direction. A direction vector is only defined up to a nonzero factor.

<sub>Explanation: the two vectors have different lengths and opposite orientation, but they lie on the same line, so both are valid direction vectors.</sub>

### Final Answer

```math
(x,y,z)=(2,1,0)+s(-1,0,1),\qquad s\in\mathbb R.
```

Direction from the system: $`(-1,0,1)`$; from $`n_1\times n_2`$: $`(2,0,-2)=-2(-1,0,1)`$ — the same direction.

## 4. Verification and Consistency Checks

- **The point $`(2,1,0)`$:** $`2+1+0=3`$ ✔, $`2-1+0=1`$ ✔.
- **General point:** $`(2-s)+1+s=3`$ ✔ and $`(2-s)-1+s=1`$ ✔ for all $`s`$.
- **Direction ⟂ normals:** $`(-1,0,1)\cdot(1,1,1)=0`$ ✔, $`(-1,0,1)\cdot(1,-1,1)=0`$ ✔.
