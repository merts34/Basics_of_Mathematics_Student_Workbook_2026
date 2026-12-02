# Exercise 7. Inverse of a Product

## 1. Problem Statement

For

```math
A=\begin{pmatrix}1&1\\0&1\end{pmatrix},\qquad B=\begin{pmatrix}2&0\\0&3\end{pmatrix}
```

compute $`(AB)^{-1}`$ and $`B^{-1}A^{-1}`$. Check that the results are the same and explain the meaning of the reversed order.

**What we are looking for:** two matrices computed in different ways, a comparison, and an explanation of the "reversed order" rule.

## 2. Theoretical Background and Concepts

- **Inverse of a product:** if $`A`$ and $`B`$ are invertible, then
  $`\displaystyle (AB)^{-1}=B^{-1}A^{-1}.`$
  Proof: $`(AB)(B^{-1}A^{-1})=A(BB^{-1})A^{-1}=AIA^{-1}=AA^{-1}=I`$ (and similarly in the other order).
- Inverse of a diagonal matrix: invert each diagonal entry.

## 3. Detailed Step-by-Step Solution

### Step 1 – Computing $`AB`$

```math
AB=\begin{pmatrix}1&1\\0&1\end{pmatrix}\begin{pmatrix}2&0\\0&3\end{pmatrix}=\begin{pmatrix}2&3\\0&3\end{pmatrix}.
```

<sub>Explanation: multiplying by the diagonal matrix B from the right multiplies the first column of A by 2 and the second column by 3.</sub>

### Step 2 – $`(AB)^{-1}`$ by the $`2\times2`$ formula

```math
\det(AB)=2\cdot3-3\cdot0=6,\qquad (AB)^{-1}=\frac16\begin{pmatrix}3&-3\\0&2\end{pmatrix}=\begin{pmatrix}\frac12&-\frac12\\0&\frac13\end{pmatrix}.
```

<sub>Explanation: the determinant is 6; I swap the diagonal, change the signs of the off-diagonal entries and divide by 6.</sub>

### Step 3 – The separate inverses

```math
A^{-1}=\begin{pmatrix}1&-1\\0&1\end{pmatrix},\qquad B^{-1}=\begin{pmatrix}\frac12&0\\0&\frac13\end{pmatrix}.
```

<sub>Explanation: A has determinant 1, so its inverse just has the sign of the 1 in the corner changed. B is diagonal, so I invert each diagonal number.</sub>

### Step 4 – $`B^{-1}A^{-1}`$

```math
B^{-1}A^{-1}=\begin{pmatrix}\frac12&0\\0&\frac13\end{pmatrix}\begin{pmatrix}1&-1\\0&1\end{pmatrix}=\begin{pmatrix}\frac12&-\frac12\\0&\frac13\end{pmatrix}.
```

<sub>Explanation: multiplying by the diagonal matrix from the left multiplies the first row by ½ and the second row by ⅓.</sub>

### Step 5 – Comparison

```math
(AB)^{-1}=\begin{pmatrix}\frac12&-\frac12\\0&\frac13\end{pmatrix}=B^{-1}A^{-1}. \ ✔
```

For comparison, the **wrong** order gives a different matrix:

```math
A^{-1}B^{-1}=\begin{pmatrix}1&-1\\0&1\end{pmatrix}\begin{pmatrix}\frac12&0\\0&\frac13\end{pmatrix}=\begin{pmatrix}\frac12&-\frac13\\0&\frac13\end{pmatrix}\neq(AB)^{-1}.
```

<sub>Explanation: both ways of computing give the same matrix, which confirms the rule. The order A⁻¹B⁻¹ gives a different top-right entry, so the order really matters.</sub>

### Step 6 – Meaning of the reversed order

$`ABx`$ means: **first** apply $`B`$ (scale), **then** apply $`A`$ (shear). To undo this, we must first undo the **last** operation ($`A`$, using $`A^{-1}`$) and only then undo the first one ($`B`$, using $`B^{-1}`$). Written as a product (acting from right to left): $`B^{-1}A^{-1}`$.

Everyday analogy: putting on socks and then shoes is undone by taking off the shoes first and then the socks.

<sub>Explanation: the last thing done must be the first thing undone. In AB, A acts last, so A⁻¹ must act first, which puts it on the right: B⁻¹A⁻¹.</sub>

### Final Answer

```math
(AB)^{-1}=B^{-1}A^{-1}=\begin{pmatrix}\frac12&-\frac12\\0&\frac13\end{pmatrix}.
```

The order is reversed because undoing a sequence of transformations must start with the one applied last.

## 4. Verification and Consistency Checks

- **Definition check:**
  $`\displaystyle (AB)(B^{-1}A^{-1})=\begin{pmatrix}2&3\\0&3\end{pmatrix}\begin{pmatrix}\frac12&-\frac12\\0&\frac13\end{pmatrix}=\begin{pmatrix}1&-1+1\\0&1\end{pmatrix}=I. \ ✔`$
- **Determinant:** $`\det(B^{-1}A^{-1})=\frac12\cdot\frac13=\frac16=\frac{1}{\det(AB)}`$. ✔
