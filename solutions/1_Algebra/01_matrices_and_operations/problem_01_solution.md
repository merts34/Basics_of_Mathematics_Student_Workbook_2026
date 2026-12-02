# Exercise 1. Matrix Size and Entries

## 1. Problem Statement

Given

```math
A=\begin{pmatrix}2&-1&3\\0&4&5\end{pmatrix},\qquad
B=\begin{pmatrix}1&0\\-2&3\\4&1\end{pmatrix}.
```

1. State the sizes of matrices $`A`$ and $`B`$.
2. Read off the entries $`a_{12}`$, $`a_{23}`$, $`b_{21}`$, and $`b_{32}`$.
3. Write the second row of $`A`$ and the first column of $`B`$ as vectors.

**What we are looking for:** the dimensions of both matrices, four specific entries, and one row and one column written as vectors.

## 2. Theoretical Background and Concepts

- A matrix of size $`m\times n`$ has $`m`$ **rows** (horizontal lines) and $`n`$ **columns** (vertical lines). The number of rows is always written first.
- The entry $`a_{ij}`$ of a matrix $`A`$ is the number standing in **row $`i`$** and **column $`j`$**. The first index is always the row, the second index is always the column.
- A row of an $`m\times n`$ matrix is a **row vector** with $`n`$ entries; a column is a **column vector** with $`m`$ entries.

## 3. Detailed Step-by-Step Solution

### Step 1 – Sizes of the matrices

Matrix $`A`$ has 2 rows and 3 columns, so

```math
A \text{ is } 2\times 3.
```

Matrix $`B`$ has 3 rows and 2 columns, so

```math
B \text{ is } 3\times 2.
```

<sub>Explanation: I count the rows first (top to bottom), then the columns (left to right). A has two rows of three numbers, B has three rows of two numbers, so their sizes are "swapped".</sub>

### Step 2 – Reading off the entries

We label the rows and columns of $`A`$:

| $`A`$ | col 1 | col 2 | col 3 |
|---|---|---|---|
| row 1 | 2 | −1 | 3 |
| row 2 | 0 | 4 | 5 |

- $`a_{12}`$: row 1, column 2 → $`a_{12}=-1`$.
- $`a_{23}`$: row 2, column 3 → $`a_{23}=5`$.

| $`B`$ | col 1 | col 2 |
|---|---|---|
| row 1 | 1 | 0 |
| row 2 | −2 | 3 |
| row 3 | 4 | 1 |

- $`b_{21}`$: row 2, column 1 → $`b_{21}=-2`$.
- $`b_{32}`$: row 3, column 2 → $`b_{32}=1`$.

<sub>Explanation: the first index tells me which row to go to, the second index tells me which column. For example, $`b_{21}`$ means "second row, first column", which is −2.</sub>

### Step 3 – Second row of $`A`$ and first column of $`B`$

The second row of $`A`$ is the row vector

```math
\text{row}_2(A)=\begin{pmatrix}0&4&5\end{pmatrix}.
```

The first column of $`B`$ is the column vector

```math
\text{col}_1(B)=\begin{pmatrix}1\\-2\\4\end{pmatrix}.
```

<sub>Explanation: a row is read horizontally, so it is written as a horizontal vector with 3 entries; a column is read vertically, so it is written as a vertical vector with 3 entries.</sub>

### Final Answer

- $`A`$ is $`2\times3`$, $`B`$ is $`3\times2`$.
- $`a_{12}=-1`$, $`a_{23}=5`$, $`b_{21}=-2`$, $`b_{32}=1`$.
- Second row of $`A`$: $`(0,\ 4,\ 5)`$; first column of $`B`$: $`(1,\ -2,\ 4)^T`$.

## 4. Verification and Consistency Checks

- **Number of entries:** $`A`$ should have $`2\cdot3=6`$ entries and $`B`$ should have $`3\cdot2=6`$ entries. Counting the numbers in each matrix gives 6 in both cases. ✔
- **Index ranges:** for $`A`$ ($`2\times3`$) the row index can be 1–2 and the column index 1–3, so $`a_{12}`$ and $`a_{23}`$ exist. For $`B`$ ($`3\times2`$) the row index can be 1–3 and the column index 1–2, so $`b_{21}`$ and $`b_{32}`$ exist. ✔
- **Vector lengths:** a row of $`A`$ must have as many entries as $`A`$ has columns (3), and a column of $`B`$ must have as many entries as $`B`$ has rows (3). Both vectors have 3 entries. ✔
- **Common mistake to avoid:** reading $`a_{12}`$ as "row 2, column 1" would give 0 instead of −1. The row index always comes first.
