# Exercise 12. A Parameter Revealed by a Row Operation

## 1. Problem Statement

For

```math
A(t)=\begin{pmatrix}1&2&3\\2&4&t\\0&1&1\end{pmatrix}
```

find the values of $`t`$ for which the matrix is not invertible.

Before computing the determinant, perform the operation

```math
R_2\leftarrow R_2-2R_1
```

and use the resulting structure. At the end, explain what special thing happens to the rows for the value of the parameter you found.

**What we are looking for:** all $`t`$ with $`\det A(t)=0`$, found with the help of one row operation, and an interpretation in terms of the rows.

## 2. Theoretical Background and Concepts

- $`A(t)`$ is not invertible $`\iff\det A(t)=0`$.
- $`R_2\leftarrow R_2-2R_1`$ is a replacement operation, so it **does not change** the determinant.
- Swapping two rows multiplies the determinant by $`-1`$; the determinant of a triangular matrix is the product of its diagonal.

## 3. Detailed Step-by-Step Solution

### Step 1 – The operation $`R_2\leftarrow R_2-2R_1`$

```math
(2,4,t)-2(1,2,3)=(0,0,t-6).
```

```math
A'(t)=\begin{pmatrix}1&2&3\\0&0&t-6\\0&1&1\end{pmatrix},\qquad \det A'(t)=\det A(t).
```

<sub>Explanation: subtracting twice row 1 kills the first two entries of row 2, and only t − 6 is left. The determinant does not change.</sub>

### Step 2 – Using the structure

Swap $`R_2`$ and $`R_3`$ to get a triangular matrix (this changes the sign):

```math
\begin{pmatrix}1&2&3\\0&1&1\\0&0&t-6\end{pmatrix},\qquad \det=1\cdot1\cdot(t-6)=t-6.
```

Therefore

```math
\det A(t)=-(t-6)=6-t.
```

<sub>Explanation: after swapping rows 2 and 3 the matrix is triangular, so its determinant is the product of the diagonal, t − 6. Because of the swap I must change the sign, so det A(t) = 6 − t.</sub>

### Step 3 – When is the matrix not invertible?

```math
\det A(t)=6-t=0\iff t=6.
```

<sub>Explanation: the matrix fails to be invertible only when the determinant is zero, which happens for exactly one value, t = 6.</sub>

### Step 4 – What happens to the rows for $`t=6`$

For $`t=6`$,

```math
A(6)=\begin{pmatrix}1&2&3\\2&4&6\\0&1&1\end{pmatrix},
```

and the second row is exactly **twice the first row**: $`(2,4,6)=2(1,2,3)`$. The operation $`R_2\leftarrow R_2-2R_1`$ then produces a **zero row**. The rows are linearly dependent, the matrix "loses" a dimension, and so it is not invertible.

<sub>Explanation: for t = 6 the second row becomes a copy of the first row multiplied by 2. A repeated row gives no new direction, so the determinant is zero and the matrix has no inverse.</sub>

### Final Answer

```math
\det A(t)=6-t,\qquad A(t)\text{ is not invertible exactly for } t=6.
```

For $`t=6`$ the second row equals $`2\times`$ the first row, so the rows are linearly dependent.

## 4. Verification and Consistency Checks

**Sarrus' rule** for general $`t`$:

- downward: $`1\cdot4\cdot1+2\cdot t\cdot0+3\cdot2\cdot1=4+0+6=10`$;
- upward: $`3\cdot4\cdot0+1\cdot t\cdot1+2\cdot2\cdot1=0+t+4=t+4`$;

```math
\det A(t)=10-(t+4)=6-t. \ ✔
```

For a sample value, $`t=0`$: $`\det A(0)=6\neq0`$, so $`A(0)`$ is invertible, consistent with the answer that only $`t=6`$ is exceptional. ✔
