# Exercise 4. Gauss–Jordan

## 1. Problem Statement

Find $`A^{-1}`$ using the Gauss–Jordan method for

```math
A=\begin{pmatrix}1&2\\3&5\end{pmatrix}.
```

Show the augmented matrix $`[A\mid I]`$ after successive operations and explain why obtaining $`I`$ on the left gives the inverse on the right.

**What we are looking for:** $`A^{-1}`$ obtained by row reduction of $`[A\mid I]`$, with every intermediate matrix, and an explanation of why the method works.

## 2. Theoretical Background and Concepts

- **Gauss–Jordan method:** write the augmented matrix $`[A\mid I]`$ and apply elementary row operations to the whole matrix until the left part becomes $`I`$. Then the right part is $`A^{-1}`$:
  $`\displaystyle [A\mid I]\ \longrightarrow\ [I\mid A^{-1}].`$
- Every elementary row operation is the same as multiplying from the left by an **elementary matrix** $`E`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Starting matrix

```math
\left[\begin{array}{cc|cc}1&2&1&0\\3&5&0&1\end{array}\right]
```

<sub>Explanation: I write A on the left and the identity matrix on the right; every operation will be applied to the whole row, on both sides.</sub>

### Step 2 – $`R_2\leftarrow R_2-3R_1`$

```math
\left[\begin{array}{cc|cc}1&2&1&0\\0&-1&-3&1\end{array}\right]
```

<sub>Explanation: I remove the 3 under the first pivot: (3, 5 | 0, 1) minus 3 times (1, 2 | 1, 0) gives (0, −1 | −3, 1).</sub>

### Step 3 – $`R_2\leftarrow -R_2`$

```math
\left[\begin{array}{cc|cc}1&2&1&0\\0&1&3&-1\end{array}\right]
```

<sub>Explanation: I multiply the second row by −1 so that the second pivot becomes 1.</sub>

### Step 4 – $`R_1\leftarrow R_1-2R_2`$

```math
\left[\begin{array}{cc|cc}1&0&-5&2\\0&1&3&-1\end{array}\right]
```

<sub>Explanation: finally I clear the 2 above the second pivot: (1, 2 | 1, 0) minus 2 times (0, 1 | 3, −1) gives (1, 0 | −5, 2). The left side is now the identity.</sub>

### Step 5 – Reading off the inverse

```math
A^{-1}=\begin{pmatrix}-5&2\\3&-1\end{pmatrix}.
```

<sub>Explanation: once the left part is I, the right part is the inverse matrix.</sub>

### Step 6 – Why the method works

Each row operation equals left multiplication by an elementary matrix. The three operations used correspond to $`E_1,E_2,E_3`$, and they turned $`A`$ into $`I`$:

```math
E_3E_2E_1\,A=I.
```

This means that the product $`E_3E_2E_1`$ **is** $`A^{-1}`$. The same operations were applied to the right block, which started as $`I`$, so the right block became

```math
E_3E_2E_1\,I=A^{-1}.
```

In other words, the right side "records" all the operations that turned $`A`$ into $`I`$, and the combination of these operations is exactly the inverse.

<sub>Explanation: the row operations together act like one matrix that turns A into I, which is by definition A inverse. Since I applied the same operations to the identity on the right, the right side became that same matrix, A inverse.</sub>

### Final Answer

```math
A^{-1}=\begin{pmatrix}-5&2\\3&-1\end{pmatrix}.
```

## 4. Verification and Consistency Checks

- **Multiplication:**
  $`\displaystyle AA^{-1}=\begin{pmatrix}1&2\\3&5\end{pmatrix}\begin{pmatrix}-5&2\\3&-1\end{pmatrix}=\begin{pmatrix}-5+6&2-2\\-15+15&6-5\end{pmatrix}=I. \ ✔`$
- **$`2\times2`$ formula:** $`\det A=5-6=-1`$, so $`A^{-1}=\frac{1}{-1}\begin{pmatrix}5&-2\\-3&1\end{pmatrix}=\begin{pmatrix}-5&2\\3&-1\end{pmatrix}`$. ✔
