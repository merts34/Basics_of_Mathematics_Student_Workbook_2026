# Exercise 1. Determinant of a 2×2 Matrix

## 1. Problem Statement

Compute

```math
\det\begin{pmatrix}3&-2\\5&4\end{pmatrix},\qquad \det\begin{pmatrix}1&7\\2&14\end{pmatrix}.
```

Which matrix is invertible? Justify your answer.

**What we are looking for:** two numbers (the determinants) and a decision, based on them, about which matrix has an inverse.

## 2. Theoretical Background and Concepts

- For a $`2\times2`$ matrix the determinant is "main diagonal product minus the other diagonal product":
  $`\displaystyle \det\begin{pmatrix}a&b\\c&d\end{pmatrix}=ad-bc.`$
- **Invertibility criterion:** a square matrix $`A`$ is invertible if and only if $`\det A\neq0`$.
- For $`2\times2`$ matrices this is visible in the inverse formula
  $`\displaystyle \begin{pmatrix}a&b\\c&d\end{pmatrix}^{-1}=\frac{1}{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix},`$
  which requires division by $`ad-bc`$, so it only works when $`ad-bc\neq0`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – First determinant

```math
\det\begin{pmatrix}3&-2\\5&4\end{pmatrix}=3\cdot4-(-2)\cdot5=12+10=22.
```

<sub>Explanation: I multiply the numbers on the main diagonal (3 and 4), then subtract the product of the other diagonal (−2 and 5). Minus a negative number becomes plus, so the result is 22.</sub>

### Step 2 – Second determinant

```math
\det\begin{pmatrix}1&7\\2&14\end{pmatrix}=1\cdot14-7\cdot2=14-14=0.
```

<sub>Explanation: same rule: 1 times 14 minus 7 times 2 gives zero.</sub>

### Step 3 – Deciding invertibility

- The first matrix has determinant $`22\neq0`$, so it **is invertible**. Its inverse is
  $`\displaystyle \frac{1}{22}\begin{pmatrix}4&2\\-5&3\end{pmatrix}.`$
- The second matrix has determinant $`0`$, so it is **not invertible**. The reason is visible in its rows: the second row $`(2,14)`$ is exactly $`2`$ times the first row $`(1,7)`$, so the rows are linearly dependent and the matrix "squashes" the plane onto a line, which cannot be undone.

<sub>Explanation: a matrix has an inverse only if its determinant is not zero. The second matrix fails because its second row is just twice the first row, so it carries no new information.</sub>

### Final Answer

```math
\det\begin{pmatrix}3&-2\\5&4\end{pmatrix}=22,\qquad \det\begin{pmatrix}1&7\\2&14\end{pmatrix}=0.
```

Only the first matrix is invertible, because its determinant is nonzero.

## 4. Verification and Consistency Checks

- **Checking the inverse of the first matrix:**
  $`\displaystyle \begin{pmatrix}3&-2\\5&4\end{pmatrix}\cdot\frac{1}{22}\begin{pmatrix}4&2\\-5&3\end{pmatrix} =\frac{1}{22}\begin{pmatrix}12+10&6-6\\20-20&10+12\end{pmatrix}=\begin{pmatrix}1&0\\0&1\end{pmatrix}. \ ✔`$
- **Checking the second matrix is singular:** the vector $`x=(7,-1)^T`$ is nonzero but
  $`\begin{pmatrix}1&7\\2&14\end{pmatrix}\begin{pmatrix}7\\-1\end{pmatrix}=\begin{pmatrix}0\\0\end{pmatrix}`$, so the matrix sends a nonzero vector to zero and cannot have an inverse. ✔
