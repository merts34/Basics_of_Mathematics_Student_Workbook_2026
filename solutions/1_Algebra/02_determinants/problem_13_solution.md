# Exercise 13. Determinant by Elimination

## 1. Problem Statement

Compute the determinant of

```math
A=\begin{pmatrix}1&2&3\\2&5&7\\1&0&2\end{pmatrix}
```

using elimination. Record the effect of every row operation used on the value of the determinant.

**What we are looking for:** $`\det A`$, computed by Gaussian elimination, with a record of how each step affects the determinant.

## 2. Theoretical Background and Concepts

- **Gaussian elimination** creates zeros below the diagonal, column by column, until the matrix is upper triangular $`U`$.
- Effects on the determinant: $`R_i\leftarrow R_i+cR_j`$ → no change; $`R_i\leftrightarrow R_j`$ → factor $`-1`$; $`R_i\leftarrow cR_i`$ → factor $`c`$.
- If only replacement operations are used, $`\det A=\det U=`$ product of the diagonal entries of $`U`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – $`R_2\leftarrow R_2-2R_1`$

```math
(2,5,7)-2(1,2,3)=(0,1,1).
```

```math
\begin{pmatrix}1&2&3\\0&1&1\\1&0&2\end{pmatrix}\qquad\text{effect: none (replacement).}
```

<sub>Explanation: I use the pivot 1 in the top-left corner to clear the 2 below it. Adding a multiple of a row never changes the determinant.</sub>

### Step 2 – $`R_3\leftarrow R_3-R_1`$

```math
(1,0,2)-(1,2,3)=(0,-2,-1).
```

```math
\begin{pmatrix}1&2&3\\0&1&1\\0&-2&-1\end{pmatrix}\qquad\text{effect: none (replacement).}
```

<sub>Explanation: same idea for the third row; now the first column is cleared below the pivot.</sub>

### Step 3 – $`R_3\leftarrow R_3+2R_2`$

```math
(0,-2,-1)+2(0,1,1)=(0,0,1).
```

```math
U=\begin{pmatrix}1&2&3\\0&1&1\\0&0&1\end{pmatrix}\qquad\text{effect: none (replacement).}
```

<sub>Explanation: using the second pivot (1), I clear the −2 below it. The matrix is now upper triangular.</sub>

### Step 4 – Determinant

```math
\det A=\det U=1\cdot1\cdot1=1.
```

<sub>Explanation: no step changed the determinant, so det A equals the product of the diagonal of U, which is 1.</sub>

### Summary of the effects

| Step | Operation | Effect on $`\det`$ | Running factor |
|---|---|---|---|
| 1 | $`R_2\leftarrow R_2-2R_1`$ | none | $`1`$ |
| 2 | $`R_3\leftarrow R_3-R_1`$ | none | $`1`$ |
| 3 | $`R_3\leftarrow R_3+2R_2`$ | none | $`1`$ |

### Final Answer

```math
\det A=1.
```

## 4. Verification and Consistency Checks

**Cofactor expansion along the first row:**

```math
\det A=1\cdot\det\begin{pmatrix}5&7\\0&2\end{pmatrix}-2\cdot\det\begin{pmatrix}2&7\\1&2\end{pmatrix}+3\cdot\det\begin{pmatrix}2&5\\1&0\end{pmatrix}
=1\cdot10-2\cdot(4-7)+3\cdot(0-5)=10+6-15=1. \ ✔
```

Since $`\det A=1\neq0`$, $`A`$ is invertible; moreover, because the determinant is $`1`$, the inverse of $`A`$ has only integer entries (by the adjugate formula $`A^{-1}=\frac{1}{\det A}\mathrm{adj}A`$).
