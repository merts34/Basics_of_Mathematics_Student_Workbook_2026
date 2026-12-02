# Exercise 6. Transpose

## 1. Problem Statement

For

```math
A=\begin{pmatrix}1&2&3\\4&5&6\end{pmatrix},\qquad
B=\begin{pmatrix}1&0\\2&1\\-1&3\end{pmatrix}
```

compute $`A^T`$, $`B^T`$, and $`AB`$. Then verify in this example that

```math
(AB)^T=B^TA^T.
```

**What we are looking for:** two transposes, one product, and a check of the transpose-of-a-product rule.

## 2. Theoretical Background and Concepts

- The **transpose** $`A^T`$ is obtained by turning rows into columns: $`(A^T)_{ij}=a_{ji}`$. If $`A`$ is $`m\times n`$, then $`A^T`$ is $`n\times m`$.
- **Product rule for the transpose:** $`(AB)^T=B^TA^T`$ — the order of the factors is **reversed**.
- Why reversed: $`(AB)_{ji}`$ = row $`j`$ of $`A`$ · column $`i`$ of $`B`$, which is the same as row $`i`$ of $`B^T`$ · column $`j`$ of $`A^T`$, i.e. $`(B^TA^T)_{ij}`$.
- Size check: $`A`$ is $`2\times3`$, $`B`$ is $`3\times2`$, so $`AB`$ is $`2\times2`$; $`B^T`$ is $`2\times3`$, $`A^T`$ is $`3\times2`$, so $`B^TA^T`$ is $`2\times2`$. (Note: $`A^TB^T`$ would be $`3\times3`$, so it cannot be equal to $`(AB)^T`$.)

## 3. Detailed Step-by-Step Solution

### Step 1 – Transposes

```math
A^T=\begin{pmatrix}1&4\\2&5\\3&6\end{pmatrix},\qquad
B^T=\begin{pmatrix}1&2&-1\\0&1&3\end{pmatrix}.
```

<sub>Explanation: the first row of A, (1, 2, 3), becomes the first column of Aᵀ, and the second row (4, 5, 6) becomes the second column. The same is done for B.</sub>

### Step 2 – Computing $`AB`$

```math
AB=\begin{pmatrix}1&2&3\\4&5&6\end{pmatrix}\begin{pmatrix}1&0\\2&1\\-1&3\end{pmatrix}
=\begin{pmatrix}1+4-3 & 0+2+9\\ 4+10-6 & 0+5+18\end{pmatrix}
=\begin{pmatrix}2&11\\8&23\end{pmatrix}.
```

<sub>Explanation: each entry is a row of A times a column of B. For example, the top-right entry is (1, 2, 3)·(0, 1, 3) = 0 + 2 + 9 = 11.</sub>

### Step 3 – Transposing the product

```math
(AB)^T=\begin{pmatrix}2&8\\11&23\end{pmatrix}.
```

<sub>Explanation: I swap rows and columns of AB, so the off-diagonal numbers 11 and 8 change places, while the diagonal stays the same.</sub>

### Step 4 – Computing $`B^TA^T`$

```math
B^TA^T=\begin{pmatrix}1&2&-1\\0&1&3\end{pmatrix}\begin{pmatrix}1&4\\2&5\\3&6\end{pmatrix}
=\begin{pmatrix}1+4-3 & 4+10-6\\ 0+2+9 & 0+5+18\end{pmatrix}
=\begin{pmatrix}2&8\\11&23\end{pmatrix}.
```

<sub>Explanation: now I multiply the transposes in reversed order. Each entry uses the same numbers as in Step 2, which is why the results will match.</sub>

### Step 5 – Comparing

```math
(AB)^T=\begin{pmatrix}2&8\\11&23\end{pmatrix}=B^TA^T. \ ✔
```

<sub>Explanation: all four entries are equal, so the rule (AB)ᵀ = BᵀAᵀ holds in this example.</sub>

### Final Answer

```math
A^T=\begin{pmatrix}1&4\\2&5\\3&6\end{pmatrix},\quad
B^T=\begin{pmatrix}1&2&-1\\0&1&3\end{pmatrix},\quad
AB=\begin{pmatrix}2&11\\8&23\end{pmatrix},
```

```math
(AB)^T=B^TA^T=\begin{pmatrix}2&8\\11&23\end{pmatrix}.
```

## 4. Verification and Consistency Checks

- **Double transpose:** $`(A^T)^T=A`$ — transposing $`A^T`$ turns its columns $`(1,2,3)^T`$ and $`(4,5,6)^T`$ back into rows, giving $`A`$ again. ✔
- **Sizes:** $`A^T`$ is $`3\times2`$ and $`B^T`$ is $`2\times3`$, which matches the rule "$`m\times n`$ becomes $`n\times m`$". ✔
- **Why the order must reverse:** $`A^TB^T`$ is $`(3\times2)(2\times3)=3\times3`$, which cannot equal the $`2\times2`$ matrix $`(AB)^T`$. So the reversed order $`B^TA^T`$ is the only one that even has the right size. ✔
