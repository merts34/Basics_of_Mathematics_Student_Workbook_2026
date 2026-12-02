# Exercise 6. Shifted Ellipse

## 1. Problem Statement

Reduce

```math
4x^2+9y^2-16x+18y-11=0
```

to canonical form. Give the center and semiaxis lengths. Check that substituting the coordinates of the center into the left-hand side gives a value consistent with the form you obtained.

**What we are looking for:** the canonical form $`\frac{(x-x_0)^2}{a^2}+\frac{(y-y_0)^2}{b^2}=1`$, the center, the semiaxes, and a check at the center.

## 2. Theoretical Background and Concepts

- Completing the square with a leading coefficient: $`kx^2+mx=k\left(x+\frac{m}{2k}\right)^2-\frac{m^2}{4k}`$.
- A shifted ellipse $`\frac{(x-x_0)^2}{a^2}+\frac{(y-y_0)^2}{b^2}=1`$ is the standard ellipse moved so that its center is at $`(x_0,y_0)`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Grouping and factoring out the coefficients

```math
4(x^2-4x)+9(y^2+2y)=11.
```

<sub>Explanation: I group x-terms and y-terms and take out the numbers in front of x² and y², so that inside the brackets the squares have coefficient 1.</sub>

### Step 2 – Completing the squares

```math
x^2-4x=(x-2)^2-4,\qquad y^2+2y=(y+1)^2-1.
```

```math
4\big[(x-2)^2-4\big]+9\big[(y+1)^2-1\big]=11
```

```math
4(x-2)^2-16+9(y+1)^2-9=11\quad\Longrightarrow\quad 4(x-2)^2+9(y+1)^2=36.
```

<sub>Explanation: completing each square creates extra constants, −4·4 = −16 and −1·9 = −9, which I move to the right: 11 + 16 + 9 = 36.</sub>

### Step 3 – Dividing by 36

```math
\frac{(x-2)^2}{9}+\frac{(y+1)^2}{4}=1.
```

<sub>Explanation: dividing by 36 makes the right side equal to 1, which is the canonical form; 4/36 = 1/9 and 9/36 = 1/4.</sub>

### Step 4 – Center and semiaxes

```math
\text{center } (2,-1),\qquad a=3\ (\text{horizontal}),\qquad b=2\ (\text{vertical}).
```

Vertices: $`(2\pm3,\ -1)=(5,-1),(-1,-1)`$ and $`(2,\ -1\pm2)=(2,1),(2,-3)`$.

<sub>Explanation: the center is where both brackets vanish; the semiaxes are the square roots of 9 and 4.</sub>

### Step 5 – Check at the center

From Step 2, the left-hand side can be written as
```math
L(x,y)=4(x-2)^2+9(y+1)^2-36.
```
At the center the squares vanish, so we expect $`L(2,-1)=-36`$. Direct substitution into the **original** left side:

```math
4\cdot4+9\cdot1-16\cdot2+18\cdot(-1)-11=16+9-32-18-11=-36. \ ✔
```

<sub>Explanation: at the center both squared brackets are zero, so the left side should be exactly −36. Substituting (2, −1) into the original expression indeed gives −36, which confirms the transformation.</sub>

### Final Answer

```math
\frac{(x-2)^2}{9}+\frac{(y+1)^2}{4}=1,\qquad\text{center }(2,-1),\qquad a=3,\ b=2.
```

## 4. Verification and Consistency Checks

- **Vertex $`(5,-1)`$ in the original equation:** $`100+9-80-18-11=0`$ ✔.
- **Vertex $`(2,1)`$:** $`16+9-32+18-11=0`$ ✔.
- **Expanding back:** $`4(x^2-4x+4)+9(y^2+2y+1)-36=4x^2-16x+16+9y^2+18y+9-36=4x^2+9y^2-16x+18y-11`$ ✔.
