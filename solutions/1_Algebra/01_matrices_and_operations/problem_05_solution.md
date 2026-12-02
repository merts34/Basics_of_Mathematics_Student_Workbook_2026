# Exercise 5. Matrix Times Vector

## 1. Problem Statement

Let

```math
A=\begin{pmatrix}2&-1\\1&3\end{pmatrix},\qquad
x=\begin{pmatrix}4\\2\end{pmatrix}.
```

Compute $`Ax`$. Then express $`Ax`$ as a linear combination of the columns of $`A`$, with coefficients coming from the vector $`x`$.

**What we are looking for:** the vector $`Ax`$, computed in two ways: row by row and as a combination of columns.

## 2. Theoretical Background and Concepts

- $`A`$ is $`2\times2`$ and $`x`$ is $`2\times1`$, so $`Ax`$ is defined and is a $`2\times1`$ vector.
- **Row view:** each entry of $`Ax`$ is a row of $`A`$ times the vector $`x`$:
  $`\displaystyle (Ax)_i=a_{i1}x_1+a_{i2}x_2.`$
- **Column view:** if $`a_1,a_2`$ are the columns of $`A`$ and $`x=(x_1,x_2)^T`$, then
  $`\displaystyle Ax=x_1a_1+x_2a_2.`$
  So $`Ax`$ is a **linear combination of the columns of $`A`$**, and the entries of $`x`$ are the weights (coefficients).

## 3. Detailed Step-by-Step Solution

### Step 1 – Computing $`Ax`$ row by row

```math
Ax=\begin{pmatrix}2&-1\\1&3\end{pmatrix}\begin{pmatrix}4\\2\end{pmatrix}
=\begin{pmatrix}2\cdot4+(-1)\cdot2\\ 1\cdot4+3\cdot2\end{pmatrix}
=\begin{pmatrix}6\\10\end{pmatrix}.
```

<sub>Explanation: the first entry uses the first row of A: 2·4 + (−1)·2 = 6. The second entry uses the second row: 1·4 + 3·2 = 10.</sub>

### Step 2 – Identifying the columns of $`A`$

```math
a_1=\begin{pmatrix}2\\1\end{pmatrix},\qquad a_2=\begin{pmatrix}-1\\3\end{pmatrix}.
```

<sub>Explanation: I split the matrix A into its two vertical columns; they will be the "building blocks" of the result.</sub>

### Step 3 – Writing $`Ax`$ as a linear combination of the columns

The coefficients are the entries of $`x`$: $`x_1=4`$ and $`x_2=2`$. Therefore

```math
Ax=4\,a_1+2\,a_2=4\begin{pmatrix}2\\1\end{pmatrix}+2\begin{pmatrix}-1\\3\end{pmatrix}
=\begin{pmatrix}8\\4\end{pmatrix}+\begin{pmatrix}-2\\6\end{pmatrix}
=\begin{pmatrix}6\\10\end{pmatrix}.
```

<sub>Explanation: the first entry of x tells me how many times to take the first column, and the second entry tells me how many times to take the second column. Adding them gives the same vector (6, 10) as in Step 1.</sub>

### Final Answer

```math
Ax=\begin{pmatrix}6\\10\end{pmatrix}
=4\begin{pmatrix}2\\1\end{pmatrix}+2\begin{pmatrix}-1\\3\end{pmatrix}.
```

## 4. Verification and Consistency Checks

- **Two methods, same result:** the row view (Step 1) and the column view (Step 3) both give $`(6,10)^T`$. ✔
- **Why the two views agree:** in the row view, the first entry is $`2\cdot4+(-1)\cdot2`$; in the column view, the first entry is $`4\cdot2+2\cdot(-1)`$. These are the same products, just grouped differently. ✔
- **Size check:** $`(2\times2)(2\times1)\to2\times1`$, so the result must be a vector with two entries. ✔
- **Meaning:** the column view shows that every possible result $`Ax`$ lies in the set of combinations of the columns of $`A`$ (the column space of $`A`$). This idea will be important when solving systems $`Ax=b`$.
