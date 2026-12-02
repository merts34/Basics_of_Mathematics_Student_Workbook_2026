# Exercise 2. Determinant of a 3×3 Matrix

## 1. Problem Statement

For

```math
A=\begin{pmatrix}1&2&-1\\0&3&4\\2&1&5\end{pmatrix}
```

compute $`\det A`$ using Sarrus' rule. Then perform one simple check using a chosen property of the determinant.

**What we are looking for:** the value of $`\det A`$ by Sarrus' rule, plus one independent check.

## 2. Theoretical Background and Concepts

- **Sarrus' rule** (only for $`3\times3`$ matrices): copy the first two columns to the right of the matrix. Add the products of the three "downward" diagonals and subtract the products of the three "upward" diagonals:
  $`\displaystyle \det A=a_{11}a_{22}a_{33}+a_{12}a_{23}a_{31}+a_{13}a_{21}a_{32}-a_{13}a_{22}a_{31}-a_{11}a_{23}a_{32}-a_{12}a_{21}a_{33}.`$
- **Property used for the check – cofactor (Laplace) expansion:** the determinant can be expanded along any row or column; expanding along a column with a zero is quick:
  $`\displaystyle \det A=\sum_i (-1)^{i+j}a_{ij}M_{ij},`$
  where $`M_{ij}`$ is the $`2\times2`$ determinant left after deleting row $`i`$ and column $`j`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Writing the extended scheme

```math
\begin{array}{ccc|cc}
1&2&-1&1&2\\
0&3&4&0&3\\
2&1&5&2&1
\end{array}
```

<sub>Explanation: I copy the first two columns to the right, so that all six diagonals of length three are easy to see.</sub>

### Step 2 – Downward diagonals (with plus sign)

```math
1\cdot3\cdot5=15,\qquad 2\cdot4\cdot2=16,\qquad (-1)\cdot0\cdot1=0.
```

Sum: $`15+16+0=31`$.

<sub>Explanation: these three diagonals go from top-left to bottom-right, and they are added.</sub>

### Step 3 – Upward diagonals (with minus sign)

```math
(-1)\cdot3\cdot2=-6,\qquad 1\cdot4\cdot1=4,\qquad 2\cdot0\cdot5=0.
```

Sum: $`-6+4+0=-2`$.

<sub>Explanation: these three diagonals go from bottom-left to top-right; their total is subtracted at the end.</sub>

### Step 4 – Result

```math
\det A=31-(-2)=33.
```

<sub>Explanation: I subtract the upward sum from the downward sum; subtracting −2 is the same as adding 2.</sub>

### Final Answer

```math
\det A=33.
```

Since $`33\neq0`$, the matrix $`A`$ is invertible.

## 4. Verification and Consistency Checks

**Check by cofactor expansion along the first column** (it contains a zero, so only two terms are needed):

```math
\det A=1\cdot\det\begin{pmatrix}3&4\\1&5\end{pmatrix}-0\cdot(\dots)+2\cdot\det\begin{pmatrix}2&-1\\3&4\end{pmatrix}
=1\cdot(15-4)+2\cdot(8+3)=11+22=33. \ ✔
```

The signs follow the chessboard pattern $`+,-,+`$ down the first column. The independent method gives the same value, so the Sarrus calculation is confirmed.
