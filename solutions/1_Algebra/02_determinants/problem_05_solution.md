# Exercise 5. Row Operations

## 1. Problem Statement

For

```math
A=\begin{pmatrix}1&2&3\\2&1&0\\-1&4&2\end{pmatrix}
```

find $`\det A`$ by simplifying the matrix with row operations. At each step, indicate whether and how the determinant changes.

**What we are looking for:** $`\det A`$, obtained by reducing $`A`$ to triangular form while keeping track of how each operation affects the determinant.

## 2. Theoretical Background and Concepts

Effect of elementary row operations on the determinant:

| Operation | Effect on $`\det`$ |
|---|---|
| $`R_i\leftarrow R_i+cR_j`$ ($`i\neq j`$) | **no change** |
| $`R_i\leftrightarrow R_j`$ | multiplied by $`-1`$ |
| $`R_i\leftarrow cR_i`$ | multiplied by $`c`$ |

Strategy: use only replacement operations (no change) to reach an upper triangular matrix, then multiply the diagonal entries.

## 3. Detailed Step-by-Step Solution

### Step 1 – $`R_2\leftarrow R_2-2R_1`$

```math
(2,1,0)-2(1,2,3)=(0,-3,-6).
```

```math
\begin{pmatrix}1&2&3\\0&-3&-6\\-1&4&2\end{pmatrix}\qquad \det\text{ unchanged.}
```

<sub>Explanation: subtracting a multiple of another row is a replacement operation, so the determinant stays the same. It creates a zero below the first pivot.</sub>

### Step 2 – $`R_3\leftarrow R_3+R_1`$

```math
(-1,4,2)+(1,2,3)=(0,6,5).
```

```math
\begin{pmatrix}1&2&3\\0&-3&-6\\0&6&5\end{pmatrix}\qquad \det\text{ unchanged.}
```

<sub>Explanation: again a replacement operation, so no change in the determinant. Now the whole first column below the top is zero.</sub>

### Step 3 – $`R_3\leftarrow R_3+2R_2`$

```math
(0,6,5)+2(0,-3,-6)=(0,0,-7).
```

```math
U=\begin{pmatrix}1&2&3\\0&-3&-6\\0&0&-7\end{pmatrix}\qquad \det\text{ unchanged.}
```

<sub>Explanation: adding twice row 2 cancels the 6 in row 3. Still a replacement, so the determinant of U equals det A.</sub>

### Step 4 – Determinant of the triangular matrix

```math
\det A=\det U=1\cdot(-3)\cdot(-7)=21.
```

<sub>Explanation: U is triangular, so its determinant is the product of the diagonal. Since no step changed the determinant, this is also det A.</sub>

### Final Answer

```math
\det A=21.
```

Only replacement operations were used, so the determinant never changed during the reduction.

## 4. Verification and Consistency Checks

**Sarrus' rule** directly on $`A`$:

- downward: $`1\cdot1\cdot2=2`$, $`2\cdot0\cdot(-1)=0`$, $`3\cdot2\cdot4=24`$; sum $`26`$;
- upward: $`3\cdot1\cdot(-1)=-3`$, $`1\cdot0\cdot4=0`$, $`2\cdot2\cdot2=8`$; sum $`5`$;

```math
\det A=26-5=21. \ ✔
```
