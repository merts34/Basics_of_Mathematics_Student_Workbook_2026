# Exercise 7. Using Properties Instead of Recomputing

## 1. Problem Statement

Suppose that for a $`3\times3`$ matrix, $`\det A=-4`$. Compute

```math
\det(2A),\qquad \det(A^T),\qquad \det(A^2),\qquad \det(-A).
```

Justify each answer using the appropriate property.

**What we are looking for:** four determinants, obtained only from $`\det A=-4`$ and general properties (we do not know the entries of $`A`$).

## 2. Theoretical Background and Concepts

For an $`n\times n`$ matrix $`A`$ and a number $`c`$:

1. **Scalar multiple:** $`\det(cA)=c^n\det A`$ (each of the $`n`$ rows is multiplied by $`c`$, and each row contributes one factor $`c`$).
2. **Transpose:** $`\det(A^T)=\det A`$.
3. **Product:** $`\det(AB)=\det A\cdot\det B`$, so $`\det(A^k)=(\det A)^k`$.

Here $`n=3`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – $`\det(2A)`$

```math
\det(2A)=2^3\det A=8\cdot(-4)=-32.
```

<sub>Explanation: multiplying the matrix by 2 multiplies each of the 3 rows by 2, and each row gives one factor 2 in the determinant, so the determinant is multiplied by 2·2·2 = 8, not by 2.</sub>

### Step 2 – $`\det(A^T)`$

```math
\det(A^T)=\det A=-4.
```

<sub>Explanation: transposing swaps rows and columns, and the determinant treats rows and columns in the same way, so the value does not change.</sub>

### Step 3 – $`\det(A^2)`$

```math
\det(A^2)=\det(A\cdot A)=\det A\cdot\det A=(-4)^2=16.
```

<sub>Explanation: the determinant of a product is the product of the determinants, so I just square −4.</sub>

### Step 4 – $`\det(-A)`$

```math
\det(-A)=\det\big((-1)A\big)=(-1)^3\det A=(-1)\cdot(-4)=4.
```

<sub>Explanation: −A is the scalar −1 times A. Since the matrix is 3 by 3, the factor is (−1)³ = −1, so the sign of the determinant flips from −4 to 4.</sub>

### Final Answer

```math
\det(2A)=-32,\qquad \det(A^T)=-4,\qquad \det(A^2)=16,\qquad \det(-A)=4.
```

## 4. Verification and Consistency Checks

- **Concrete example:** take $`A=\begin{pmatrix}-4&0&0\\0&1&0\\0&0&1\end{pmatrix}`$, which has $`\det A=-4`$.
  - $`2A=\mathrm{diag}(-8,2,2)`$, $`\det=-32`$ ✔
  - $`A^T=A`$, $`\det=-4`$ ✔
  - $`A^2=\mathrm{diag}(16,1,1)`$, $`\det=16`$ ✔
  - $`-A=\mathrm{diag}(4,-1,-1)`$, $`\det=4\cdot(-1)\cdot(-1)=4`$ ✔
- **Common mistake:** writing $`\det(2A)=2\det A=-8`$ is wrong; the exponent $`n=3`$ must be used.
- **Parity check:** for odd $`n`$, $`\det(-A)=-\det A`$; for even $`n`$ it would be $`\det(-A)=\det A`$. Here $`n=3`$ is odd, consistent with the sign change. ✔
