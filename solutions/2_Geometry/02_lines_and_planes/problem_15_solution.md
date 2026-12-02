# Exercise 15. Complete Classification of a Line Relative to a Plane

## 1. Problem Statement

Let

```math
L:p+tv,\qquad \Pi:n\cdot x=d.
```

State the conditions distinguishing the three cases: one intersection point, parallel with no common points, and the line contained in the plane. Then illustrate each case with your own simple numerical example.

**What we are looking for:** a general criterion in terms of $`v\cdot n`$ and $`n\cdot p`$, with an example for each case.

## 2. Theoretical Background and Concepts

A point $`p+tv`$ of the line lies in the plane exactly when

```math
n\cdot(p+tv)=d\quad\Longleftrightarrow\quad (v\cdot n)\,t=d-n\cdot p.
```

This is a linear equation $`at=b`$ in one unknown $`t`$, with $`a=v\cdot n`$ and $`b=d-n\cdot p`$. Such an equation has:
- one solution if $`a\neq0`$;
- every $`t`$ as a solution if $`a=0`$ and $`b=0`$;
- no solution if $`a=0`$ and $`b\neq0`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – The classification

| Case | Condition | Meaning |
|---|---|---|
| one intersection point | $`v\cdot n\neq0`$ | the line crosses the plane; $`t=\dfrac{d-n\cdot p}{v\cdot n}`$ |
| parallel, no common points | $`v\cdot n=0`$ and $`n\cdot p\neq d`$ | direction lies "along" the plane, point is off the plane |
| line contained in the plane | $`v\cdot n=0`$ and $`n\cdot p=d`$ | direction along the plane and one point in it |

<sub>Explanation: substituting the line into the plane gives a simple equation for t. If the coefficient of t is not zero, there is exactly one t. If it is zero, either every t works (line inside) or none works (parallel).</sub>

### Step 2 – Geometric meaning of the conditions

- $`v\cdot n`$ measures the rate at which the line moves in the normal direction; $`v\cdot n=0`$ means $`v`$ is perpendicular to the normal, i.e. parallel to the plane.
- $`n\cdot p=d`$ means the starting point of the line lies in the plane.

<sub>Explanation: the first test checks the direction of the line, the second checks its position. Both together decide the case.</sub>

### Step 3 – Examples (plane $`\Pi: z=0`$, so $`n=(0,0,1)`$, $`d=0`$)

**(a) One intersection point:** $`p=(0,0,2)`$, $`v=(1,0,-1)`$.
$`v\cdot n=-1\neq0`$; $`t=\frac{0-2}{-1}=2`$; point $`(2,0,0)`$.

**(b) Parallel, no common points:** $`p=(0,0,2)`$, $`v=(1,1,0)`$.
$`v\cdot n=0`$, $`n\cdot p=2\neq0`$ → the line stays at height $`z=2`$.

**(c) Line in the plane:** $`p=(1,2,0)`$, $`v=(1,1,0)`$.
$`v\cdot n=0`$, $`n\cdot p=0=d`$ → every point $`(1+t,2+t,0)`$ is in the plane.

<sub>Explanation: I use the floor z = 0 as the plane. A line going downward hits it once, a horizontal line above it never touches it, and a horizontal line drawn on the floor lies completely in it.</sub>

### Final Answer

- One intersection point $`\iff v\cdot n\neq0`$.
- Parallel with no common points $`\iff v\cdot n=0`$ and $`n\cdot p\neq d`$.
- Line contained in the plane $`\iff v\cdot n=0`$ and $`n\cdot p=d`$.

Examples (plane $`z=0`$): (a) $`(0,0,2)+t(1,0,-1)`$ meets it at $`(2,0,0)`$; (b) $`(0,0,2)+t(1,1,0)`$ is parallel; (c) $`(1,2,0)+t(1,1,0)`$ lies in it.

## 4. Verification and Consistency Checks

- **(a):** $`(0,0,2)+2(1,0,-1)=(2,0,0)`$, $`z=0`$ ✔.
- **(b):** $`z=2`$ for all $`t`$, never $`0`$ ✔.
- **(c):** $`z=0`$ for all $`t`$ ✔.
- **Consistency with earlier exercises:** Exercise 7 was case (c), Exercise 8 case (a), and Exercise 14 contained cases (a) and (b). ✔
