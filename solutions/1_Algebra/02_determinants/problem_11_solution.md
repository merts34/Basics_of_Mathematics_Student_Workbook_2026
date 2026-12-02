# Exercise 11. Shortening the Calculation with Row Operations

## 1. Problem Statement

Compute

```math
\det\begin{pmatrix}1&2&3\\1&3&4\\1&4&6\end{pmatrix}
```

by first performing row operations that create as many zeros as possible. State which operations do not change the determinant.

**What we are looking for:** the value of the determinant obtained efficiently, and a list of operations that keep the determinant unchanged.

## 2. Theoretical Background and Concepts

- **Operations that do NOT change the determinant:** adding a multiple of one row to another row, $`R_i\leftarrow R_i+cR_j`$ ($`i\neq j`$). (The same holds for columns.)
- Operations that DO change it: swapping two rows (factor $`-1`$) and multiplying a row by $`c`$ (factor $`c`$).
- **Plan:** the first column is $`(1,1,1)^T`$, so subtracting $`R_1`$ from the other rows immediately produces zeros. Then a triangular matrix appears, whose determinant is the product of the diagonal.

## 3. Detailed Step-by-Step Solution

### Step 1 – $`R_2\leftarrow R_2-R_1`$ and $`R_3\leftarrow R_3-R_1`$

```math
(1,3,4)-(1,2,3)=(0,1,1),\qquad (1,4,6)-(1,2,3)=(0,2,3).
```

```math
\begin{pmatrix}1&2&3\\0&1&1\\0&2&3\end{pmatrix}\qquad\det\text{ unchanged.}
```

<sub>Explanation: all three rows start with 1, so subtracting the first row from the others clears the first column. These are replacement operations, so the determinant does not change.</sub>

### Step 2 – $`R_3\leftarrow R_3-2R_2`$

```math
(0,2,3)-2(0,1,1)=(0,0,1).
```

```math
\begin{pmatrix}1&2&3\\0&1&1\\0&0&1\end{pmatrix}\qquad\det\text{ unchanged.}
```

<sub>Explanation: one more replacement operation removes the 2 under the second pivot. Now the matrix is upper triangular.</sub>

### Step 3 – Reading off the determinant

```math
\det=1\cdot1\cdot1=1.
```

<sub>Explanation: for a triangular matrix the determinant is the product of the diagonal entries, and all three are 1.</sub>

### Final Answer

```math
\det\begin{pmatrix}1&2&3\\1&3&4\\1&4&6\end{pmatrix}=1.
```

All operations used were of the form $`R_i\leftarrow R_i+cR_j`$ (adding a multiple of another row), which do not change the determinant.

## 4. Verification and Consistency Checks

**Sarrus' rule** on the original matrix:

- downward: $`1\cdot3\cdot6+2\cdot4\cdot1+3\cdot1\cdot4=18+8+12=38`$;
- upward: $`3\cdot3\cdot1+1\cdot4\cdot4+2\cdot1\cdot6=9+16+12=37`$;

```math
\det=38-37=1. \ ✔
```

The row-operation method needed only three simple subtractions and one multiplication of the diagonal, compared with twelve multiplications in Sarrus' rule.
