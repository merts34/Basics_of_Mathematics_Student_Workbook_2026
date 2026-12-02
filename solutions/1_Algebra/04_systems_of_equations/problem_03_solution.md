# Exercise 3. Inconsistent System

## 1. Problem Statement

Solve or show that the system is inconsistent:

```math
\begin{cases}x+2y=3,\\2x+4y=7.\end{cases}
```

Show how the contradiction appears in the matrix after elimination and interpret it in terms of equations.

**What we are looking for:** a decision whether the system has solutions, the row of the eliminated matrix that shows it, and an interpretation.

## 2. Theoretical Background and Concepts

- A system is **inconsistent** if it has no solution.
- In the augmented matrix, inconsistency shows up as a row of the form
  $`\displaystyle \left[\begin{array}{cc|c}0&0&c\end{array}\right]\quad\text{with } c\neq0,`$
  which represents the false equation $`0x+0y=c`$, i.e. $`0=c`$.
- Row operations do not change the set of solutions, so if the reduced system has no solution, neither does the original one.

## 3. Detailed Step-by-Step Solution

### Step 1 – Augmented matrix

```math
\left[\begin{array}{cc|c}1&2&3\\2&4&7\end{array}\right]
```

<sub>Explanation: I write the coefficients of x and y and the right-hand sides in one matrix.</sub>

### Step 2 – Elimination: $`R_2\leftarrow R_2-2R_1`$

```math
\left[\begin{array}{cc|c}1&2&3\\0&0&1\end{array}\right]
```

<sub>Explanation: (2, 4 | 7) − 2·(1, 2 | 3) = (0, 0 | 1). Both coefficients in the second row disappear, but the right-hand side does not.</sub>

### Step 3 – Reading the contradiction

The second row means

```math
0\cdot x+0\cdot y=1\quad\Longleftrightarrow\quad 0=1,
```

which is false for **every** choice of $`x`$ and $`y`$. Therefore the system is **inconsistent** — it has no solution.

<sub>Explanation: the last row says zero equals one, which is impossible, so no pair of numbers can satisfy the system.</sub>

### Step 4 – Interpretation in terms of equations

Multiplying the first equation by 2 gives $`2x+4y=6`$. The second equation says $`2x+4y=7`$. The **same expression** $`2x+4y`$ cannot be equal to both $`6`$ and $`7`$.

Geometrically, both equations describe lines with the same slope ($`y=-\tfrac12x+\tfrac32`$ and $`y=-\tfrac12x+\tfrac74`$) but different intercepts: they are **parallel and distinct**, so they never intersect.

<sub>Explanation: the left sides of the equations are proportional but the right sides are not. In the plane these are two parallel lines that never meet, so there is no common point.</sub>

### Final Answer

The system is **inconsistent** (no solution). After $`R_2\leftarrow R_2-2R_1`$ the row $`[0\ \ 0\mid 1]`$ appears, which means $`0=1`$.

## 4. Verification and Consistency Checks

- **Determinant check:** $`\det\begin{pmatrix}1&2\\2&4\end{pmatrix}=4-4=0`$, so the system cannot have a unique solution; it has either none or infinitely many. Since $`b=(3,7)`$ is not proportional to the row relation ($`7\neq2\cdot3`$), it has none. ✔
- **Try a point on the first line:** $`(x,y)=(3,0)`$ satisfies $`x+2y=3`$, but $`2\cdot3+4\cdot0=6\neq7`$. Any point on the first line gives $`2x+4y=6`$, never $`7`$. ✔
