# Exercise 4. Matrix Multiplication and Noncommutativity

## 1. Problem Statement

For

```math
A=\begin{pmatrix}1&2\\0&1\end{pmatrix},\qquad
B=\begin{pmatrix}2&0\\3&1\end{pmatrix}
```

compute $`AB`$ and $`BA`$. Is $`AB=BA`$? Use this example to explain what noncommutativity of matrix multiplication means.

**What we are looking for:** the two products, a comparison, and an explanation of noncommutativity.

## 2. Theoretical Background and Concepts

- **Row-by-column rule:** the entry in row $`i`$, column $`j`$ of $`XY`$ is the dot product of row $`i`$ of $`X`$ with column $`j`$ of $`Y`$:
  $`\displaystyle (XY)_{ij}=\sum_k x_{ik}\,y_{kj}.`$
- Both $`A`$ and $`B`$ are $`2\times2`$, so both $`AB`$ and $`BA`$ are defined and both are $`2\times2`$.
- **Commutativity** means $`XY=YX`$. For real numbers this is always true ($`2\cdot3=3\cdot2`$). For matrices it is **not true in general** — matrix multiplication is **noncommutative**. One counterexample is enough to prove that the property fails in general.

## 3. Detailed Step-by-Step Solution

### Step 1 – Computing $`AB`$

```math
AB=\begin{pmatrix}1&2\\0&1\end{pmatrix}\begin{pmatrix}2&0\\3&1\end{pmatrix}
=\begin{pmatrix}1\cdot2+2\cdot3 & 1\cdot0+2\cdot1\\ 0\cdot2+1\cdot3 & 0\cdot0+1\cdot1\end{pmatrix}
=\begin{pmatrix}8&2\\3&1\end{pmatrix}.
```

<sub>Explanation: for each entry I take a row of A and a column of B, multiply matching numbers and add. For the top-left entry: row 1 of A is (1, 2), column 1 of B is (2, 3), so 1·2 + 2·3 = 8.</sub>

### Step 2 – Computing $`BA`$

```math
BA=\begin{pmatrix}2&0\\3&1\end{pmatrix}\begin{pmatrix}1&2\\0&1\end{pmatrix}
=\begin{pmatrix}2\cdot1+0\cdot0 & 2\cdot2+0\cdot1\\ 3\cdot1+1\cdot0 & 3\cdot2+1\cdot1\end{pmatrix}
=\begin{pmatrix}2&4\\3&7\end{pmatrix}.
```

<sub>Explanation: now B is on the left, so I use the rows of B and the columns of A. For the bottom-right entry: row 2 of B is (3, 1), column 2 of A is (2, 1), so 3·2 + 1·1 = 7.</sub>

### Step 3 – Comparing the two results

```math
AB=\begin{pmatrix}8&2\\3&1\end{pmatrix}\neq\begin{pmatrix}2&4\\3&7\end{pmatrix}=BA.
```

Three of the four entries are different, so $`AB\neq BA`$.

<sub>Explanation: two matrices are equal only if all entries are equal. Here the top-left entries are already different (8 and 2), so the products are not equal.</sub>

### Step 4 – What noncommutativity means

Noncommutativity means that **in general $`XY\neq YX`$**: the order of the factors changes the result. The reason is visible in the definition: in $`AB`$ we combine *rows of $`A`$* with *columns of $`B`$*, while in $`BA`$ we combine *rows of $`B`$* with *columns of $`A`$* — these are completely different calculations.

Geometrically, $`A`$ is a horizontal shear ($`x\mapsto x+2y`$) and $`B`$ scales and shears in a different way; doing "first $`B`$, then $`A`$" (that is $`AB`$ acting on a vector) is a different transformation from "first $`A`$, then $`B`$" ($`BA`$).

Consequences: when working with matrices, we must not swap factors, e.g. $`(A+B)^2=A^2+AB+BA+B^2`$, which is **not** $`A^2+2AB+B^2`$ unless $`AB=BA`$.

<sub>Explanation: with numbers the order of multiplication doesn't matter, but with matrices it does, because each order uses different rows and columns. This example proves it with concrete numbers.</sub>

### Final Answer

```math
AB=\begin{pmatrix}8&2\\3&1\end{pmatrix},\qquad BA=\begin{pmatrix}2&4\\3&7\end{pmatrix},\qquad AB\neq BA.
```

Matrix multiplication is not commutative: changing the order of the factors can change the result.

## 4. Verification and Consistency Checks

- **Trace check:** the trace (sum of diagonal entries) of $`AB`$ and $`BA`$ is always the same, even when the products differ: $`\mathrm{tr}(AB)=8+1=9`$ and $`\mathrm{tr}(BA)=2+7=9`$. ✔
- **Determinant check:** $`\det(AB)=\det(BA)=\det A\cdot\det B`$. Here $`\det A=1`$, $`\det B=2`$, and
  $`\det(AB)=8\cdot1-2\cdot3=2`$, $`\det(BA)=2\cdot7-4\cdot3=2`$. ✔
- These two checks agree with known theory, which makes an arithmetic error in the products very unlikely.
