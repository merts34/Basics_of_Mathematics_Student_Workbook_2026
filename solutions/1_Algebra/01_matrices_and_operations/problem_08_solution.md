# Exercise 8. Row Operations and Their Reversibility

## 1. Problem Statement

For

```math
A=\begin{pmatrix}1&2&-1\\2&4&1\\-1&1&3\end{pmatrix}
```

perform, in order:

1. $`R_2\leftarrow R_2-2R_1`$,
2. $`R_3\leftarrow R_3+R_1`$,
3. interchange $`R_2`$ and $`R_3`$.

Write the matrix after each step. Then, for each of the three operations, state an operation that reverses it.

**What we are looking for:** three intermediate matrices and an inverse (undo) operation for each step.

## 2. Theoretical Background and Concepts

There are three types of **elementary row operations**:

| Type | Operation | Inverse operation |
|---|---|---|
| Replacement | $`R_i\leftarrow R_i+cR_j`$ ($`i\neq j`$) | $`R_i\leftarrow R_i-cR_j`$ |
| Scaling | $`R_i\leftarrow cR_i`$ ($`c\neq0`$) | $`R_i\leftarrow \frac1c R_i`$ |
| Interchange | $`R_i\leftrightarrow R_j`$ | $`R_i\leftrightarrow R_j`$ (the same swap again) |

Every elementary row operation is **reversible**, so it does not lose information. This is why row operations can be used to solve systems of equations: the new system has exactly the same solutions as the old one.

Notation: $`R_i\leftarrow R_i-2R_1`$ means "replace row $`i`$ by row $`i`$ minus 2 times row 1"; all other rows stay unchanged.

## 3. Detailed Step-by-Step Solution

### Step 1 – $`R_2\leftarrow R_2-2R_1`$

```math
R_2-2R_1=(2,4,1)-2(1,2,-1)=(2-2,\ 4-4,\ 1+2)=(0,0,3).
```

```math
A_1=\begin{pmatrix}1&2&-1\\0&0&3\\-1&1&3\end{pmatrix}.
```

<sub>Explanation: I subtract twice the first row from the second row. This creates a zero in the first position of row 2, and here also in the second position.</sub>

### Step 2 – $`R_3\leftarrow R_3+R_1`$

```math
R_3+R_1=(-1,1,3)+(1,2,-1)=(0,3,2).
```

```math
A_2=\begin{pmatrix}1&2&-1\\0&0&3\\0&3&2\end{pmatrix}.
```

<sub>Explanation: adding row 1 to row 3 cancels the −1 in the first column, so now the whole first column below the top is zero.</sub>

### Step 3 – Interchange $`R_2`$ and $`R_3`$

```math
A_3=\begin{pmatrix}1&2&-1\\0&3&2\\0&0&3\end{pmatrix}.
```

<sub>Explanation: row 2 had a zero in the second column, so I swap it with row 3. Now the matrix has a staircase (upper triangular) shape, which is the goal of elimination.</sub>

### Step 4 – Inverse operations

| Step | Operation | Reverse operation | Why it works |
|---|---|---|---|
| 1 | $`R_2\leftarrow R_2-2R_1`$ | $`R_2\leftarrow R_2+2R_1`$ | $`R_1`$ was not changed, so adding $`2R_1`$ back restores the old $`R_2`$ |
| 2 | $`R_3\leftarrow R_3+R_1`$ | $`R_3\leftarrow R_3-R_1`$ | $`R_1`$ was not changed, so subtracting it removes what was added |
| 3 | $`R_2\leftrightarrow R_3`$ | $`R_2\leftrightarrow R_3`$ | swapping the same two rows twice returns them to their places |

To go from $`A_3`$ back to $`A`$, the reverse operations must be applied in **reverse order**: first undo step 3, then step 2, then step 1.

<sub>Explanation: each operation can be undone because the row we used (row 1) stays the same. To get back to the start, I undo the last step first, like taking off shoes before socks.</sub>

### Final Answer

```math
A_1=\begin{pmatrix}1&2&-1\\0&0&3\\-1&1&3\end{pmatrix},\quad
A_2=\begin{pmatrix}1&2&-1\\0&0&3\\0&3&2\end{pmatrix},\quad
A_3=\begin{pmatrix}1&2&-1\\0&3&2\\0&0&3\end{pmatrix}.
```

Reverse operations: $`R_2\leftarrow R_2+2R_1`$, $`R_3\leftarrow R_3-R_1`$, $`R_2\leftrightarrow R_3`$.

## 4. Verification and Consistency Checks

- **Undoing all steps** (in reverse order):
  - swap $`R_2\leftrightarrow R_3`$ in $`A_3`$: we get $`A_2`$ ✔
  - $`R_3\leftarrow R_3-R_1`$: $`(0,3,2)-(1,2,-1)=(-1,1,3)`$, we get $`A_1`$ ✔
  - $`R_2\leftarrow R_2+2R_1`$: $`(0,0,3)+(2,4,-2)=(2,4,1)`$, we get $`A`$ ✔
- **Determinant check:** replacement operations do not change the determinant, and one row swap changes its sign. $`\det A_3=1\cdot3\cdot3=9`$ (product of the diagonal of a triangular matrix), so $`\det A`$ should be $`-9`$. Direct computation:
  $`\det A=1(4\cdot3-1\cdot1)-2(2\cdot3-1\cdot(-1))+(-1)(2\cdot1-4\cdot(-1))=11-14-6=-9`$. ✔
