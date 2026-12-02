# Exercise 15. Combining Determinant Properties

## 1. Problem Statement

Let $`A`$ and $`B`$ be invertible $`2\times2`$ matrices with

```math
\det A=-2,\qquad \det B=3.
```

Without finding the entries of the matrices, compute

```math
\det\left(B^{-1}A^TB\right).
```

State the determinant properties you use in order and explain why the factors involving $`B`$ eventually cancel.

**What we are looking for:** one number, obtained only from properties of the determinant.

## 2. Theoretical Background and Concepts

The properties used:

1. **Product rule:** $`\det(XYZ)=\det X\cdot\det Y\cdot\det Z`$ (apply $`\det(XY)=\det X\det Y`$ twice).
2. **Inverse rule:** $`\det(B^{-1})=\dfrac{1}{\det B}`$ (valid because $`B`$ is invertible, $`\det B\neq0`$).
3. **Transpose rule:** $`\det(A^T)=\det A`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Product rule

```math
\det\left(B^{-1}A^TB\right)=\det(B^{-1})\cdot\det(A^T)\cdot\det B.
```

<sub>Explanation: the determinant of a product of matrices is the product of their determinants, so I split it into three numbers.</sub>

### Step 2 – Inverse rule

```math
\det(B^{-1})=\frac{1}{\det B}=\frac13.
```

<sub>Explanation: since B times B⁻¹ is the identity, whose determinant is 1, the determinant of B⁻¹ must be 1 divided by the determinant of B.</sub>

### Step 3 – Transpose rule

```math
\det(A^T)=\det A=-2.
```

<sub>Explanation: transposing does not change the determinant.</sub>

### Step 4 – Putting it together

```math
\det\left(B^{-1}A^TB\right)=\frac13\cdot(-2)\cdot3=-2.
```

<sub>Explanation: the factors 1/3 and 3 cancel each other, so only −2 is left.</sub>

### Step 5 – Why the $`B`$-factors cancel

The matrices $`B^{-1}`$ and $`B`$ do not cancel as matrices (we cannot move them next to each other, because $`B^{-1}A^TB\neq A^T`$ in general). But after taking determinants we have **numbers**, which commute:

```math
\det(B^{-1})\cdot\det(A^T)\cdot\det B=\det(A^T)\cdot\underbrace{\det(B^{-1})\cdot\det B}_{=\det(B^{-1}B)=\det I=1}.
```

So $`\det(B^{-1}XB)=\det X`$ for every square matrix $`X`$: a "change of basis" $`X\mapsto B^{-1}XB`$ never changes the determinant. The value $`\det B=3`$ actually plays no role in the answer.

<sub>Explanation: as matrices, B⁻¹ and B are on opposite sides of Aᵀ and cannot be cancelled directly. But their determinants are just numbers, 1/3 and 3, and numbers can be rearranged and multiplied to 1.</sub>

### Final Answer

```math
\det\left(B^{-1}A^TB\right)=-2.
```

Properties used in order: product rule, inverse rule, transpose rule. The $`B`$-factors cancel because $`\det(B^{-1})\det B=1`$.

## 4. Verification and Consistency Checks

- **Concrete example:** $`A=\begin{pmatrix}-2&0\\0&1\end{pmatrix}`$ ($`\det=-2`$), $`B=\begin{pmatrix}1&1\\0&3\end{pmatrix}`$ ($`\det=3`$), $`B^{-1}=\begin{pmatrix}1&-\tfrac13\\0&\tfrac13\end{pmatrix}`$.
  $`A^TB=\begin{pmatrix}-2&-2\\0&3\end{pmatrix}`$, and
  $`\displaystyle B^{-1}A^TB=\begin{pmatrix}1&-\tfrac13\\0&\tfrac13\end{pmatrix}\begin{pmatrix}-2&-2\\0&3\end{pmatrix}=\begin{pmatrix}-2&-3\\0&1\end{pmatrix},`$
  whose determinant is $`(-2)\cdot1-(-3)\cdot0=-2`$. ✔
- **Independence of $`B`$:** the result does not depend on $`\det B`$, consistent with the cancellation argument. ✔
