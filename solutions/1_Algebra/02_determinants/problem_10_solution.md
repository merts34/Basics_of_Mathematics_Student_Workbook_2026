# Exercise 10. Detecting Dependence

## 1. Problem Statement

Without carrying out a full determinant calculation, explain why

```math
\det\begin{pmatrix}1&2&3\\2&4&6\\0&1&5\end{pmatrix}=0.
```

Identify a specific dependence between the rows and connect it with noninvertibility of the matrix.

**What we are looking for:** a structural reason for the zero determinant, an explicit row dependence, and its consequence for invertibility.

## 2. Theoretical Background and Concepts

- If one row of a square matrix is a **multiple of another row** (or, more generally, a linear combination of the other rows), the rows are **linearly dependent** and the determinant is $`0`$.
- Reason: the replacement operation $`R_i\leftarrow R_i-cR_j`$ does not change the determinant, and it turns a multiple row into a **zero row**; a matrix with a zero row has determinant $`0`$ (every term of the determinant contains one entry from that row).
- $`\det A=0\iff A`$ is not invertible $`\iff`$ there is a nonzero vector $`x`$ with $`Ax=0`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Spotting the dependence

Compare the first two rows:

```math
R_2=(2,4,6)=2\cdot(1,2,3)=2R_1.
```

So the rows satisfy the linear relation

```math
2R_1-R_2+0\cdot R_3=0.
```

<sub>Explanation: every number in the second row is exactly twice the number above it, so the second row is just a copy of the first row stretched by 2.</sub>

### Step 2 – Why this forces $`\det=0`$

Perform $`R_2\leftarrow R_2-2R_1`$ (this does not change the determinant):

```math
\det\begin{pmatrix}1&2&3\\2&4&6\\0&1&5\end{pmatrix}=\det\begin{pmatrix}1&2&3\\0&0&0\\0&1&5\end{pmatrix}=0,
```

because a matrix with a row of zeros has determinant zero.

<sub>Explanation: subtracting twice row 1 from row 2 doesn't change the determinant, but it makes row 2 all zeros. A zero row makes every product in the determinant zero, so the determinant is 0.</sub>

### Step 3 – Connection with noninvertibility

Since $`\det=0`$, the matrix is **not invertible**. Concretely:

- the rows span only a plane, not the whole space $`\mathbb R^3`$ (the second row adds no new direction);
- the matrix squashes $`\mathbb R^3`$ into a lower-dimensional set, so different vectors are sent to the same image and the map cannot be reversed. For example, the nonzero vector $`x=(7,-5,1)^T`$ satisfies
  $`\displaystyle \begin{pmatrix}1&2&3\\2&4&6\\0&1&5\end{pmatrix}\begin{pmatrix}7\\-5\\1\end{pmatrix}=\begin{pmatrix}7-10+3\\14-20+6\\0-5+5\end{pmatrix}=\begin{pmatrix}0\\0\\0\end{pmatrix}.`$
  If an inverse existed, we would get $`x=A^{-1}0=0`$, a contradiction.

<sub>Explanation: because one row repeats information from another, the matrix loses a dimension. It sends a nonzero vector to zero, and no inverse could bring it back, so the matrix is not invertible.</sub>

### Final Answer

The determinant is $`0`$ because the second row is twice the first row: $`R_2=2R_1`$. Rows that are linearly dependent give a zero determinant, so the matrix is not invertible.

## 4. Verification and Consistency Checks

- **Full calculation as a check** (Sarrus): downward $`1\cdot4\cdot5+2\cdot6\cdot0+3\cdot2\cdot1=20+0+6=26`$; upward $`3\cdot4\cdot0+1\cdot6\cdot1+2\cdot2\cdot5=0+6+20=26`$; $`\det=26-26=0`$. ✔
- **Null vector check:** the vector $`(7,-5,1)^T`$ found above is indeed sent to $`0`$ (computed in Step 3). ✔
