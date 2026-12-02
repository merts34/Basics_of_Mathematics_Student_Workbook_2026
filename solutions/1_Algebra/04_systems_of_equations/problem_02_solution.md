# Exercise 2. Gaussian Elimination — One Solution

## 1. Problem Statement

Solve using Gaussian elimination:

```math
\begin{cases}x+y+z=6,\\2x-y+z=3,\\x+2y-z=2.\end{cases}
```

After solving, substitute the result into all equations and check consistency.

**What we are looking for:** the values of $`x,y,z`$ obtained by elimination, and a substitution check in all three equations.

## 2. Theoretical Background and Concepts

- **Gaussian elimination:** write the augmented matrix $`[A\mid b]`$ and use elementary row operations to reach **row echelon form** (zeros below the pivots). Then solve from the last equation upwards (**back substitution**).
- Elementary row operations (swapping rows, multiplying a row by a nonzero number, adding a multiple of one row to another) **do not change the set of solutions**.
- If every variable gets a pivot, the solution is unique.

## 3. Detailed Step-by-Step Solution

### Step 1 – Augmented matrix

```math
\left[\begin{array}{ccc|c}1&1&1&6\\2&-1&1&3\\1&2&-1&2\end{array}\right]
```

<sub>Explanation: each row is one equation: the coefficients of x, y, z on the left and the right-hand side after the bar.</sub>

### Step 2 – Eliminating $`x`$: $`R_2\leftarrow R_2-2R_1`$, $`R_3\leftarrow R_3-R_1`$

```math
\left[\begin{array}{ccc|c}1&1&1&6\\0&-3&-1&-9\\0&1&-2&-4\end{array}\right]
```

<sub>Explanation: I use the first row to remove x from the other two equations. For row 2: (2, −1, 1 | 3) − 2·(1, 1, 1 | 6) = (0, −3, −1 | −9).</sub>

### Step 3 – Swap $`R_2\leftrightarrow R_3`$ (to get a pivot equal to 1)

```math
\left[\begin{array}{ccc|c}1&1&1&6\\0&1&-2&-4\\0&-3&-1&-9\end{array}\right]
```

<sub>Explanation: swapping the two equations does not change the solutions, but now the pivot in the second column is 1, which avoids fractions.</sub>

### Step 4 – Eliminating $`y`$: $`R_3\leftarrow R_3+3R_2`$

```math
\left[\begin{array}{ccc|c}1&1&1&6\\0&1&-2&-4\\0&0&-7&-21\end{array}\right]
```

<sub>Explanation: (0, −3, −1 | −9) + 3·(0, 1, −2 | −4) = (0, 0, −7 | −21). The matrix is now in row echelon form.</sub>

### Step 5 – Back substitution

- Row 3: $`-7z=-21\Rightarrow z=3`$.
- Row 2: $`y-2z=-4\Rightarrow y=-4+6=2`$.
- Row 1: $`x+y+z=6\Rightarrow x=6-2-3=1`$.

<sub>Explanation: the last equation contains only z, so I find z first, then put it into the second equation to get y, and finally use the first equation to get x.</sub>

### Final Answer

```math
x=1,\qquad y=2,\qquad z=3.
```

The system has exactly one solution, because every variable has a pivot.

## 4. Verification and Consistency Checks

Substituting $`(x,y,z)=(1,2,3)`$:

| Equation | Left side | Right side | |
|---|---|---|---|
| $`x+y+z=6`$ | $`1+2+3=6`$ | $`6`$ | ✔ |
| $`2x-y+z=3`$ | $`2-2+3=3`$ | $`3`$ | ✔ |
| $`x+2y-z=2`$ | $`1+4-3=2`$ | $`2`$ | ✔ |

All three equations are satisfied, so the solution is consistent. Uniqueness also agrees with the determinant: the echelon form has pivots $`1,1,-7`$, and one row swap was used, so $`\det A=-(1\cdot1\cdot(-7))=7\neq0`$.
