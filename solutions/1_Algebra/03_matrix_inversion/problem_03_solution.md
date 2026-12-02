# Exercise 3. When Does the Inverse Not Exist?

## 1. Problem Statement

For

```math
A=\begin{pmatrix}2&4\\1&2\end{pmatrix}
```

explain in two ways why $`A^{-1}`$ does not exist: using the determinant and using dependence between the rows.

**What we are looking for:** two independent arguments showing that $`A`$ is not invertible, and how they are connected.

## 2. Theoretical Background and Concepts

- **Determinant criterion:** $`A`$ is invertible $`\iff\det A\neq0`$.
- **Row criterion:** $`A`$ is invertible $`\iff`$ its rows are linearly independent. If one row is a multiple of another, the rows are dependent.
- These are two faces of the same fact: dependent rows always give $`\det A=0`$, and $`\det A=0`$ always means the rows are dependent.

## 3. Detailed Step-by-Step Solution

### Step 1 – Argument 1: the determinant

```math
\det A=2\cdot2-4\cdot1=4-4=0.
```

The $`2\times2`$ inverse formula would require division by $`\det A=0`$, which is impossible. So $`A^{-1}`$ does not exist.

<sub>Explanation: the determinant is zero, and a matrix with zero determinant never has an inverse; the formula would ask me to divide by zero.</sub>

### Step 2 – Argument 2: dependence between the rows

```math
R_1=(2,4)=2\cdot(1,2)=2R_2.
```

The first row is twice the second row, so the rows are linearly dependent. Consequently, $`A`$ sends different vectors to the same result. For example,

```math
A\begin{pmatrix}2\\-1\end{pmatrix}=\begin{pmatrix}4-4\\2-2\end{pmatrix}=\begin{pmatrix}0\\0\end{pmatrix}=A\begin{pmatrix}0\\0\end{pmatrix}.
```

If $`A^{-1}`$ existed, applying it to both sides would give $`\begin{pmatrix}2\\-1\end{pmatrix}=\begin{pmatrix}0\\0\end{pmatrix}`$, which is false. So $`A^{-1}`$ cannot exist.

<sub>Explanation: the first row is just twice the second row, so the matrix only "sees" one direction. It sends the nonzero vector (2, −1) to zero, and no inverse could turn zero back into (2, −1).</sub>

### Step 3 – Connection between the two arguments

Using the row operation $`R_1\leftarrow R_1-2R_2`$ (which does not change the determinant) we get

```math
\begin{pmatrix}0&0\\1&2\end{pmatrix},
```

a matrix with a zero row and therefore determinant $`0`$. The dependence of the rows is exactly what makes the determinant vanish.

<sub>Explanation: the two arguments are really the same: because the rows are dependent, I can create a zero row without changing the determinant, and a zero row means the determinant is zero.</sub>

### Final Answer

$`A^{-1}`$ does not exist because $`\det A=0`$, and equivalently because the rows are dependent: $`R_1=2R_2`$.

## 4. Verification and Consistency Checks

- **Gauss–Jordan attempt:** $`\left[\begin{array}{cc|cc}2&4&1&0\\1&2&0&1\end{array}\right]\xrightarrow{R_1\leftarrow R_1-2R_2}\left[\begin{array}{cc|cc}0&0&1&-2\\1&2&0&1\end{array}\right]`$. A zero row appears on the left, so the identity matrix can never be reached — confirming that there is no inverse. ✔
- **Columns are dependent too:** $`C_2=(4,2)^T=2C_1`$, as expected for a singular matrix. ✔
