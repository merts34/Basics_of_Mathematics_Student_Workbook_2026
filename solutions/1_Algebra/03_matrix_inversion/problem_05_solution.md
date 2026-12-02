# Exercise 5. A 3×3 Matrix

## 1. Problem Statement

Use Gauss–Jordan elimination to find the inverse of

```math
A=\begin{pmatrix}1&1&0\\0&1&1\\1&0&1\end{pmatrix}.
```

Check the result by multiplication.

**What we are looking for:** $`A^{-1}`$ by row-reducing $`[A\mid I]`$, and a check $`AA^{-1}=I`$.

## 2. Theoretical Background and Concepts

- **Gauss–Jordan:** apply row operations to $`[A\mid I]`$ until the left block is $`I`$; then the right block is $`A^{-1}`$ (see Exercise 4 for why).
- Allowed operations: $`R_i\leftarrow R_i+cR_j`$, $`R_i\leftarrow cR_i`$ ($`c\neq0`$), $`R_i\leftrightarrow R_j`$.
- Strategy: first create zeros **below** the diagonal (going down), then make the pivots equal to $`1`$, then create zeros **above** the diagonal (going up).

## 3. Detailed Step-by-Step Solution

### Step 1 – Starting matrix

```math
\left[\begin{array}{ccc|ccc}1&1&0&1&0&0\\0&1&1&0&1&0\\1&0&1&0&0&1\end{array}\right]
```

<sub>Explanation: A on the left, the 3 by 3 identity on the right.</sub>

### Step 2 – $`R_3\leftarrow R_3-R_1`$

```math
\left[\begin{array}{ccc|ccc}1&1&0&1&0&0\\0&1&1&0&1&0\\0&-1&1&-1&0&1\end{array}\right]
```

<sub>Explanation: I clear the 1 in the bottom-left corner using the first row: (1, 0, 1 | 0, 0, 1) − (1, 1, 0 | 1, 0, 0) = (0, −1, 1 | −1, 0, 1).</sub>

### Step 3 – $`R_3\leftarrow R_3+R_2`$

```math
\left[\begin{array}{ccc|ccc}1&1&0&1&0&0\\0&1&1&0&1&0\\0&0&2&-1&1&1\end{array}\right]
```

<sub>Explanation: adding row 2 removes the −1 under the second pivot. Now the left block is upper triangular.</sub>

### Step 4 – $`R_3\leftarrow \frac12R_3`$

```math
\left[\begin{array}{ccc|ccc}1&1&0&1&0&0\\0&1&1&0&1&0\\0&0&1&-\frac12&\frac12&\frac12\end{array}\right]
```

<sub>Explanation: I divide row 3 by 2 so that the last pivot becomes 1.</sub>

### Step 5 – $`R_2\leftarrow R_2-R_3`$

```math
\left[\begin{array}{ccc|ccc}1&1&0&1&0&0\\0&1&0&\frac12&\frac12&-\frac12\\0&0&1&-\frac12&\frac12&\frac12\end{array}\right]
```

<sub>Explanation: going upwards, I clear the 1 above the third pivot: (0, 1, 1 | 0, 1, 0) − (0, 0, 1 | −½, ½, ½) = (0, 1, 0 | ½, ½, −½).</sub>

### Step 6 – $`R_1\leftarrow R_1-R_2`$

```math
\left[\begin{array}{ccc|ccc}1&0&0&\frac12&-\frac12&\frac12\\0&1&0&\frac12&\frac12&-\frac12\\0&0&1&-\frac12&\frac12&\frac12\end{array}\right]
```

<sub>Explanation: finally I clear the 1 above the second pivot. The left block is now the identity, so the right block is the inverse.</sub>

### Final Answer

```math
A^{-1}=\frac12\begin{pmatrix}1&-1&1\\1&1&-1\\-1&1&1\end{pmatrix}.
```

## 4. Verification and Consistency Checks

**Multiplication** $`AA^{-1}`$ (we compute $`A\cdot\begin{pmatrix}1&-1&1\\1&1&-1\\-1&1&1\end{pmatrix}`$ and then divide by 2):

```math
\begin{pmatrix}1&1&0\\0&1&1\\1&0&1\end{pmatrix}\begin{pmatrix}1&-1&1\\1&1&-1\\-1&1&1\end{pmatrix}
=\begin{pmatrix}1+1+0 & -1+1+0 & 1-1+0\\ 0+1-1 & 0+1+1 & 0-1+1\\ 1+0-1 & -1+0+1 & 1+0+1\end{pmatrix}
=\begin{pmatrix}2&0&0\\0&2&0\\0&0&2\end{pmatrix}.
```

Dividing by 2 gives $`I`$, so $`AA^{-1}=I`$. ✔

**Determinant check:** $`\det A=1\cdot(1-0)-1\cdot(0-1)+0=2`$, and the factor $`\frac12`$ in front of $`A^{-1}`$ matches $`\frac{1}{\det A}`$. ✔
