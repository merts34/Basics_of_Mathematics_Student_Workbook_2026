# Exercise 10. Columns of a Matrix Product

## 1. Problem Statement

Given

```math
A=\begin{pmatrix}1&2&0\\0&1&1\end{pmatrix},\qquad
B=\begin{pmatrix}1&2\\-1&0\\3&1\end{pmatrix}.
```

Denote the columns of $`B`$ by $`b_1,b_2`$.

1. Compute $`Ab_1`$ and $`Ab_2`$.
2. Compute the matrix $`AB`$.
3. Compare the results and explain why the columns of $`AB`$ are exactly the vectors $`Ab_1`$ and $`Ab_2`$.

**What we are looking for:** two matrix-vector products, one matrix product, and an explanation of the "column-by-column" view of multiplication.

## 2. Theoretical Background and Concepts

- $`A`$ is $`2\times3`$ and $`B`$ is $`3\times2`$, so $`AB`$ is defined and is $`2\times2`$. Each column of $`B`$ is a vector in $`\mathbb R^3`$, so $`Ab_1`$ and $`Ab_2`$ are defined and lie in $`\mathbb R^2`$.
- **Column view of a product:** if $`B=\begin{pmatrix}b_1 & b_2\end{pmatrix}`$ (written by columns), then
  $`\displaystyle AB=\begin{pmatrix}Ab_1 & Ab_2\end{pmatrix}.`$
  The $`j`$-th column of $`AB`$ is $`A`$ times the $`j`$-th column of $`B`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – The columns of $`B`$

```math
b_1=\begin{pmatrix}1\\-1\\3\end{pmatrix},\qquad b_2=\begin{pmatrix}2\\0\\1\end{pmatrix}.
```

<sub>Explanation: I read the two vertical columns of B; each is a vector with three entries.</sub>

### Step 2 – $`Ab_1`$ and $`Ab_2`$

```math
Ab_1=\begin{pmatrix}1\cdot1+2\cdot(-1)+0\cdot3\\ 0\cdot1+1\cdot(-1)+1\cdot3\end{pmatrix}=\begin{pmatrix}-1\\2\end{pmatrix},
```

```math
Ab_2=\begin{pmatrix}1\cdot2+2\cdot0+0\cdot1\\ 0\cdot2+1\cdot0+1\cdot1\end{pmatrix}=\begin{pmatrix}2\\1\end{pmatrix}.
```

<sub>Explanation: each entry is a row of A times the column vector. For the first entry of Ab₁: 1·1 + 2·(−1) + 0·3 = −1.</sub>

### Step 3 – The full product $`AB`$

```math
AB=\begin{pmatrix}1&2&0\\0&1&1\end{pmatrix}\begin{pmatrix}1&2\\-1&0\\3&1\end{pmatrix}
=\begin{pmatrix}1-2+0 & 2+0+0\\ 0-1+3 & 0+0+1\end{pmatrix}
=\begin{pmatrix}-1&2\\2&1\end{pmatrix}.
```

<sub>Explanation: I use the usual row-by-column rule for every entry of the 2 by 2 result.</sub>

### Step 4 – Comparison and explanation

The first column of $`AB`$ is $`\begin{pmatrix}-1\\2\end{pmatrix}=Ab_1`$ and the second column is $`\begin{pmatrix}2\\1\end{pmatrix}=Ab_2`$. So

```math
AB=\begin{pmatrix}Ab_1 & Ab_2\end{pmatrix}.
```

**Why:** the entry $`(AB)_{ij}`$ is (row $`i`$ of $`A`$) · (column $`j`$ of $`B`$). If we fix $`j`$ and let $`i`$ run over all rows, we take *every* row of $`A`$ times the *same* column $`b_j`$ — and that is exactly the definition of the vector $`Ab_j`$. So computing column $`j`$ of $`AB`$ never uses any column of $`B`$ other than $`b_j`$.

<sub>Explanation: to build the j-th column of AB, I always use the j-th column of B with all rows of A, which is the same as computing A times that column. So a matrix product is just several matrix-vector products placed side by side.</sub>

### Final Answer

```math
Ab_1=\begin{pmatrix}-1\\2\end{pmatrix},\quad Ab_2=\begin{pmatrix}2\\1\end{pmatrix},\quad
AB=\begin{pmatrix}-1&2\\2&1\end{pmatrix}=\begin{pmatrix}Ab_1&Ab_2\end{pmatrix}.
```

The columns of $`AB`$ are $`Ab_1`$ and $`Ab_2`$ because column $`j`$ of $`AB`$ is computed using only column $`j`$ of $`B`$ together with all rows of $`A`$.

## 4. Verification and Consistency Checks

- **Column-combination check (from Exercise 5):** $`Ab_1`$ should equal $`1\cdot a_1+(-1)\cdot a_2+3\cdot a_3`$, where $`a_1,a_2,a_3`$ are the columns of $`A`$:
  $`\displaystyle 1\begin{pmatrix}1\\0\end{pmatrix}-1\begin{pmatrix}2\\1\end{pmatrix}+3\begin{pmatrix}0\\1\end{pmatrix}=\begin{pmatrix}-1\\2\end{pmatrix}. \ ✔`$
- **Second column:** $`2a_1+0a_2+1a_3=\begin{pmatrix}2\\0\end{pmatrix}+\begin{pmatrix}0\\1\end{pmatrix}=\begin{pmatrix}2\\1\end{pmatrix}`$. ✔
- **Size check:** $`(2\times3)(3\times2)\to2\times2`$, and two columns of size 2 give exactly a $`2\times2`$ matrix. ✔
