# Exercise 6. Parameter and Invertibility

## 1. Problem Statement

For

```math
A(t)=\begin{pmatrix}t&1\\2&t\end{pmatrix}
```

find all values of $`t`$ for which the matrix is not invertible. Explain how your answer is related to the determinant being zero.

**What we are looking for:** all real numbers $`t`$ that make $`A(t)`$ singular (non-invertible).

## 2. Theoretical Background and Concepts

- A square matrix is **invertible if and only if its determinant is nonzero**. Therefore $`A(t)`$ is *not* invertible exactly when $`\det A(t)=0`$.
- For a $`2\times2`$ matrix: $`\det\begin{pmatrix}a&b\\c&d\end{pmatrix}=ad-bc`$.
- $`\det A(t)=0`$ also means that the rows (and columns) are linearly dependent — one is a multiple of the other.

## 3. Detailed Step-by-Step Solution

### Step 1 – Computing the determinant as a function of $`t`$

```math
\det A(t)=t\cdot t-1\cdot2=t^2-2.
```

<sub>Explanation: I use the 2 by 2 rule with letters instead of numbers; the result is a quadratic expression in t.</sub>

### Step 2 – Solving $`\det A(t)=0`$

```math
t^2-2=0\iff t^2=2\iff t=\sqrt2\ \text{ or }\ t=-\sqrt2.
```

<sub>Explanation: the matrix is not invertible exactly when the determinant is zero, so I solve this equation and get two values.</sub>

### Step 3 – Interpretation

- For $`t=\pm\sqrt2`$ the determinant is $`0`$, so $`A(t)`$ has **no inverse**: the rows are dependent. For example, for $`t=\sqrt2`$:
  $`\displaystyle \text{row}_2=(2,\sqrt2)=\sqrt2\cdot(\sqrt2,1)=\sqrt2\cdot\text{row}_1.`$
- For every other real $`t`$ the determinant is nonzero and $`A(t)`$ **is invertible**, with
  $`\displaystyle A(t)^{-1}=\frac{1}{t^2-2}\begin{pmatrix}t&-1\\-2&t\end{pmatrix}.`$

<sub>Explanation: for these two special values the second row becomes a multiple of the first row, so the matrix squashes the plane onto a line and cannot be reversed. For all other t the inverse formula works.</sub>

### Final Answer

$`A(t)`$ is not invertible exactly for

```math
t=\sqrt2\quad\text{and}\quad t=-\sqrt2,
```

because these are the only values for which $`\det A(t)=t^2-2=0`$.

## 4. Verification and Consistency Checks

- **Substitution:** $`\det A(\sqrt2)=2-2=0`$ ✔ and $`\det A(-\sqrt2)=2-2=0`$ ✔.
- **Dependence for $`t=-\sqrt2`$:** $`\text{row}_2=(2,-\sqrt2)=-\sqrt2\cdot(-\sqrt2,1)=-\sqrt2\cdot\text{row}_1`$. ✔
- **Example of an invertible case:** $`t=0`$ gives $`\det=-2\neq0`$ and $`A(0)=\begin{pmatrix}0&1\\2&0\end{pmatrix}`$, whose inverse is $`\begin{pmatrix}0&\tfrac12\\1&0\end{pmatrix}`$; their product is $`I`$. ✔
