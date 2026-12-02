# Exercise 8. Determinant of a Product

## 1. Problem Statement

Let $`A,B`$ be square matrices such that $`\det A=3`$ and $`\det B=-5`$. Compute $`\det(AB)`$, $`\det(BA)`$ and, if it exists, $`\det(A^{-1}B)`$. Explain why the first two results are equal even though usually $`AB\neq BA`$.

**What we are looking for:** three determinants, a check whether $`A^{-1}`$ exists, and an explanation of why $`\det(AB)=\det(BA)`$.

## 2. Theoretical Background and Concepts

- **Product rule (Cauchy):** for square matrices of the same size, $`\det(AB)=\det A\cdot\det B`$.
- **Inverse rule:** $`A`$ is invertible iff $`\det A\neq0`$, and then $`\det(A^{-1})=\dfrac{1}{\det A}`$ (because $`AA^{-1}=I`$ gives $`\det A\cdot\det A^{-1}=\det I=1`$).

## 3. Detailed Step-by-Step Solution

### Step 1 – $`\det(AB)`$

```math
\det(AB)=\det A\cdot\det B=3\cdot(-5)=-15.
```

<sub>Explanation: the determinant of a product is the product of the two determinants.</sub>

### Step 2 – $`\det(BA)`$

```math
\det(BA)=\det B\cdot\det A=(-5)\cdot3=-15.
```

<sub>Explanation: same rule, now with B first. The answer is again −15.</sub>

### Step 3 – Does $`A^{-1}`$ exist?

$`\det A=3\neq0`$, so $`A`$ is invertible and $`\det(A^{-1})=\dfrac13`$.

<sub>Explanation: a matrix has an inverse exactly when its determinant is not zero; 3 is not zero, so A⁻¹ exists, and its determinant is 1 over 3.</sub>

### Step 4 – $`\det(A^{-1}B)`$

```math
\det(A^{-1}B)=\det(A^{-1})\cdot\det B=\frac13\cdot(-5)=-\frac53.
```

<sub>Explanation: I apply the product rule once more, using 1/3 for the determinant of the inverse.</sub>

### Step 5 – Why $`\det(AB)=\det(BA)`$ although $`AB\neq BA`$

The matrices $`AB`$ and $`BA`$ are in general different, but their determinants are both the product of the **numbers** $`\det A`$ and $`\det B`$. Multiplication of real numbers is commutative ($`3\cdot(-5)=(-5)\cdot3`$), so the two determinants must be equal.

Geometrically, $`|\det|`$ is the factor by which a matrix scales volumes, and the sign says whether orientation is reversed. Applying $`A`$ and then $`B`$, or $`B`$ and then $`A`$, gives different transformations, but in both cases volumes are scaled by $`3\cdot5=15`$ and orientation is reversed once (because of the negative $`\det B`$).

<sub>Explanation: the matrices AB and BA can be different, but the determinant only remembers one number from each matrix, and numbers can be multiplied in any order. So the determinants always agree.</sub>

### Final Answer

```math
\det(AB)=-15,\qquad \det(BA)=-15,\qquad \det(A^{-1}B)=-\frac53.
```

$`\det(AB)=\det(BA)`$ because both equal the product of the numbers $`\det A`$ and $`\det B`$, and multiplication of numbers is commutative.

## 4. Verification and Consistency Checks

- **Concrete example ($`2\times2`$):** $`A=\begin{pmatrix}3&0\\0&1\end{pmatrix}`$ ($`\det=3`$), $`B=\begin{pmatrix}1&1\\0&-5\end{pmatrix}`$ ($`\det=-5`$).
  $`AB=\begin{pmatrix}3&3\\0&-5\end{pmatrix}`$, $`BA=\begin{pmatrix}3&1\\0&-5\end{pmatrix}`$ — different matrices, but both have determinant $`3\cdot(-5)=-15`$. ✔
  $`A^{-1}B=\begin{pmatrix}\tfrac13&\tfrac13\\0&-5\end{pmatrix}`$ has determinant $`\tfrac13\cdot(-5)=-\tfrac53`$. ✔
- **Consistency:** $`\det(A\cdot A^{-1}B)=\det A\cdot\det(A^{-1}B)=3\cdot(-\tfrac53)=-5=\det B`$, as it must be since $`A\,A^{-1}B=B`$. ✔
