# Exercise 2. Circle by Completing the Square

## 1. Problem Statement

Reduce

```math
x^2+y^2-6x+4y-3=0
```

to canonical form. Find the center and radius, then substitute two simple points from the circle into both forms of the equation.

**What we are looking for:** the canonical form $`(x-x_0)^2+(y-y_0)^2=r^2`$, the center, the radius, and a check with two points.

## 2. Theoretical Background and Concepts

- **Completing the square:** $`x^2+bx=\left(x+\frac b2\right)^2-\frac{b^2}{4}`$.
- A circle with center $`(x_0,y_0)`$ and radius $`r`$: $`(x-x_0)^2+(y-y_0)^2=r^2`$ (all points at distance $`r`$ from the center).

## 3. Detailed Step-by-Step Solution

### Step 1 – Grouping

```math
(x^2-6x)+(y^2+4y)=3.
```

<sub>Explanation: I put the x-terms together, the y-terms together, and move the constant to the right side.</sub>

### Step 2 – Completing the squares

```math
x^2-6x=(x-3)^2-9,\qquad y^2+4y=(y+2)^2-4.
```

<sub>Explanation: half of −6 is −3, so (x − 3)² gives x² − 6x + 9; I subtract the extra 9. Similarly half of 4 is 2, and I subtract the extra 4.</sub>

### Step 3 – Canonical form

```math
(x-3)^2-9+(y+2)^2-4=3\quad\Longrightarrow\quad (x-3)^2+(y+2)^2=16.
```

<sub>Explanation: moving the numbers 9 and 4 to the right side gives 3 + 9 + 4 = 16.</sub>

### Step 4 – Center and radius

```math
\text{center } (3,-2),\qquad r=\sqrt{16}=4.
```

<sub>Explanation: the center is where both brackets are zero, x = 3 and y = −2; the radius is the square root of 16.</sub>

### Step 5 – Checking two points

Points: $`P_1=(7,-2)`$ (4 to the right of the center) and $`P_2=(3,2)`$ (4 above the center).

| Point | Canonical form | Original form |
|---|---|---|
| $`(7,-2)`$ | $`4^2+0^2=16`$ ✔ | $`49+4-42-8-3=0`$ ✔ |
| $`(3,2)`$ | $`0^2+4^2=16`$ ✔ | $`9+4-18+8-3=0`$ ✔ |

<sub>Explanation: I pick two points obviously at distance 4 from the center and check both equations; both work, so the two forms describe the same circle.</sub>

### Final Answer

```math
(x-3)^2+(y+2)^2=16,\qquad \text{center }(3,-2),\qquad r=4.
```

## 4. Verification and Consistency Checks

- **Expanding back:** $`(x-3)^2+(y+2)^2-16=x^2-6x+9+y^2+4y+4-16=x^2+y^2-6x+4y-3`$ ✔.
- **Center in the original left side:** $`9+4-18-8-3=-16=-r^2`$, as expected (the left side equals $`(x-3)^2+(y+2)^2-16`$). ✔
