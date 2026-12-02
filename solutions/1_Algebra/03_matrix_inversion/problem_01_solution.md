# Exercise 1. Definition of the Inverse

## 1. Problem Statement

For

```math
A=\begin{pmatrix}2&1\\1&1\end{pmatrix},\qquad B=\begin{pmatrix}1&-1\\-1&2\end{pmatrix}
```

check, without using a formula, whether $`B=A^{-1}`$. Compute $`AB`$ and $`BA`$ and relate the result to the definition of the inverse.

**What we are looking for:** the two products $`AB`$ and $`BA`$, and a decision, based only on the definition, whether $`B`$ is the inverse of $`A`$.

## 2. Theoretical Background and Concepts

- **Definition:** a square matrix $`B`$ is the inverse of a square matrix $`A`$ if
  $`\displaystyle AB=I\quad\text{and}\quad BA=I,`$
  where $`I`$ is the identity matrix. Then we write $`B=A^{-1}`$.
- The identity matrix plays the role of the number $`1`$: $`I=\begin{pmatrix}1&0\\0&1\end{pmatrix}`$ and $`IX=XI=X`$.
- So to check a candidate inverse we only need to multiply — no formula is required.

## 3. Detailed Step-by-Step Solution

### Step 1 – Computing $`AB`$

```math
AB=\begin{pmatrix}2&1\\1&1\end{pmatrix}\begin{pmatrix}1&-1\\-1&2\end{pmatrix}
=\begin{pmatrix}2\cdot1+1\cdot(-1) & 2\cdot(-1)+1\cdot2\\ 1\cdot1+1\cdot(-1) & 1\cdot(-1)+1\cdot2\end{pmatrix}
=\begin{pmatrix}1&0\\0&1\end{pmatrix}=I.
```

<sub>Explanation: I multiply rows of A by columns of B. For example, the top-left entry is 2·1 + 1·(−1) = 1, and the top-right entry is 2·(−1) + 1·2 = 0.</sub>

### Step 2 – Computing $`BA`$

```math
BA=\begin{pmatrix}1&-1\\-1&2\end{pmatrix}\begin{pmatrix}2&1\\1&1\end{pmatrix}
=\begin{pmatrix}1\cdot2+(-1)\cdot1 & 1\cdot1+(-1)\cdot1\\ (-1)\cdot2+2\cdot1 & (-1)\cdot1+2\cdot1\end{pmatrix}
=\begin{pmatrix}1&0\\0&1\end{pmatrix}=I.
```

<sub>Explanation: now B is on the left. Matrix multiplication usually depends on the order, so I must check this product too, and it also gives the identity.</sub>

### Step 3 – Relating to the definition

Both conditions of the definition are satisfied: $`AB=I`$ and $`BA=I`$. Therefore

```math
B=A^{-1}.
```

<sub>Explanation: the definition says B is the inverse of A if multiplying them in either order gives the identity. Both products are I, so B really is the inverse of A.</sub>

### Final Answer

```math
AB=BA=I,\quad\text{so}\quad B=A^{-1}=\begin{pmatrix}1&-1\\-1&2\end{pmatrix}.
```

## 4. Verification and Consistency Checks

- **Determinant check:** $`\det A=2-1=1`$ and $`\det B=2-1=1`$. Since $`\det(AB)=\det A\cdot\det B=1=\det I`$, the result is consistent. ✔
- **Comparison with the $`2\times2`$ formula** (only as a check): $`A^{-1}=\frac{1}{1}\begin{pmatrix}1&-1\\-1&2\end{pmatrix}=B`$. ✔
- **Action on a vector:** $`A\begin{pmatrix}1\\0\end{pmatrix}=\begin{pmatrix}2\\1\end{pmatrix}`$ and $`B\begin{pmatrix}2\\1\end{pmatrix}=\begin{pmatrix}2-1\\-2+2\end{pmatrix}=\begin{pmatrix}1\\0\end{pmatrix}`$, so $`B`$ undoes what $`A`$ did. ✔
