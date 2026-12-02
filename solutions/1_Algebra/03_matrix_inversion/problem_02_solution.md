# Exercise 2. Formula for a 2×2 Matrix

## 1. Problem Statement

Find the inverse of

```math
A=\begin{pmatrix}3&2\\5&4\end{pmatrix}
```

using the formula for a $`2\times2`$ matrix. At the end, check the result by computing one product with $`A`$.

**What we are looking for:** the matrix $`A^{-1}`$ and a check that $`AA^{-1}=I`$.

## 2. Theoretical Background and Concepts

For $`A=\begin{pmatrix}a&b\\c&d\end{pmatrix}`$ with $`\det A=ad-bc\neq0`$:

```math
A^{-1}=\frac{1}{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}.
```

In words: **swap** the two diagonal entries, **change the sign** of the two off-diagonal entries, and **divide** everything by the determinant. If $`\det A=0`$, the inverse does not exist.

## 3. Detailed Step-by-Step Solution

### Step 1 – Determinant

```math
\det A=3\cdot4-2\cdot5=12-10=2\neq0.
```

<sub>Explanation: I first check that the determinant is not zero; otherwise there would be no inverse. Here it is 2, so the inverse exists.</sub>

### Step 2 – Swap and change signs

Swap $`a=3`$ and $`d=4`$; change the signs of $`b=2`$ and $`c=5`$:

```math
\begin{pmatrix}4&-2\\-5&3\end{pmatrix}.
```

<sub>Explanation: this is the "adjugate" matrix: the main diagonal numbers change places, and the other two numbers get a minus sign.</sub>

### Step 3 – Divide by the determinant

```math
A^{-1}=\frac12\begin{pmatrix}4&-2\\-5&3\end{pmatrix}=\begin{pmatrix}2&-1\\-\frac52&\frac32\end{pmatrix}.
```

<sub>Explanation: I divide every entry by the determinant 2 to get the inverse.</sub>

### Final Answer

```math
A^{-1}=\begin{pmatrix}2&-1\\-\frac52&\frac32\end{pmatrix}.
```

## 4. Verification and Consistency Checks

**Product with $`A`$:**

```math
AA^{-1}=\begin{pmatrix}3&2\\5&4\end{pmatrix}\begin{pmatrix}2&-1\\-\frac52&\frac32\end{pmatrix}
=\begin{pmatrix}6-5 & -3+3\\ 10-10 & -5+6\end{pmatrix}=\begin{pmatrix}1&0\\0&1\end{pmatrix}=I. \ ✔
```

**Determinant check:** $`\det A^{-1}=2\cdot\frac32-(-1)\cdot(-\frac52)=3-\frac52=\frac12=\frac{1}{\det A}`$. ✔
