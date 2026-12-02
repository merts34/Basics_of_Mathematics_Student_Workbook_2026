# Exercise 12. Finding Inverses Without Starting from Scratch

## 1. Problem Statement

It is known that

```math
A^{-1}=\begin{pmatrix}2&-1\\-3&2\end{pmatrix}.
```

Without finding $`A`$, compute $`(3A)^{-1}`$, $`(A^T)^{-1}`$, and $`(A^2)^{-1}`$. Justify each result using the appropriate property.

**What we are looking for:** three inverses expressed through the known matrix $`A^{-1}`$.

## 2. Theoretical Background and Concepts

For an invertible matrix $`A`$ and a number $`c\neq0`$:

1. **Scalar multiple:** $`(cA)^{-1}=\dfrac1c A^{-1}`$, because $`(cA)\left(\frac1cA^{-1}\right)=\frac{c}{c}AA^{-1}=I`$.
2. **Transpose:** $`(A^T)^{-1}=(A^{-1})^T`$, because $`A^T(A^{-1})^T=(A^{-1}A)^T=I^T=I`$.
3. **Power:** $`(A^2)^{-1}=(A^{-1})^2`$, because $`(AA)^{-1}=A^{-1}A^{-1}`$ (inverse of a product, reversed order — here both factors are the same).

## 3. Detailed Step-by-Step Solution

### Step 1 – $`(3A)^{-1}`$

```math
(3A)^{-1}=\frac13A^{-1}=\frac13\begin{pmatrix}2&-1\\-3&2\end{pmatrix}=\begin{pmatrix}\frac23&-\frac13\\-1&\frac23\end{pmatrix}.
```

<sub>Explanation: if A is made 3 times bigger, its inverse must be 3 times smaller, so I divide A⁻¹ by 3.</sub>

### Step 2 – $`(A^T)^{-1}`$

```math
(A^T)^{-1}=(A^{-1})^T=\begin{pmatrix}2&-3\\-1&2\end{pmatrix}.
```

<sub>Explanation: the inverse of the transpose is the transpose of the inverse, so I just swap rows and columns of the given A⁻¹.</sub>

### Step 3 – $`(A^2)^{-1}`$

```math
(A^2)^{-1}=(A^{-1})^2=\begin{pmatrix}2&-1\\-3&2\end{pmatrix}\begin{pmatrix}2&-1\\-3&2\end{pmatrix}
=\begin{pmatrix}4+3 & -2-2\\ -6-6 & 3+4\end{pmatrix}
=\begin{pmatrix}7&-4\\-12&7\end{pmatrix}.
```

<sub>Explanation: undoing A twice means applying A⁻¹ twice, so I square the given inverse.</sub>

### Final Answer

```math
(3A)^{-1}=\begin{pmatrix}\frac23&-\frac13\\-1&\frac23\end{pmatrix},\qquad
(A^T)^{-1}=\begin{pmatrix}2&-3\\-1&2\end{pmatrix},\qquad
(A^2)^{-1}=\begin{pmatrix}7&-4\\-12&7\end{pmatrix}.
```

## 4. Verification and Consistency Checks

To check, we find $`A`$ itself (only for verification): $`\det A^{-1}=4-3=1`$, so
$`A=(A^{-1})^{-1}=\begin{pmatrix}2&1\\3&2\end{pmatrix}`$.

- $`(3A)\cdot(3A)^{-1}=\begin{pmatrix}6&3\\9&6\end{pmatrix}\begin{pmatrix}\frac23&-\frac13\\-1&\frac23\end{pmatrix}=\begin{pmatrix}4-3&-2+2\\6-6&-3+4\end{pmatrix}=I`$. ✔
- $`A^T(A^T)^{-1}=\begin{pmatrix}2&3\\1&2\end{pmatrix}\begin{pmatrix}2&-3\\-1&2\end{pmatrix}=\begin{pmatrix}4-3&-6+6\\2-2&-3+4\end{pmatrix}=I`$. ✔
- $`A^2=\begin{pmatrix}2&1\\3&2\end{pmatrix}^2=\begin{pmatrix}7&4\\12&7\end{pmatrix}`$, and $`\begin{pmatrix}7&4\\12&7\end{pmatrix}\begin{pmatrix}7&-4\\-12&7\end{pmatrix}=\begin{pmatrix}49-48&-28+28\\84-84&-48+49\end{pmatrix}=I`$. ✔
