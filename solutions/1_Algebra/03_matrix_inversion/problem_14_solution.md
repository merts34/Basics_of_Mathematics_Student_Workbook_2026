# Exercise 14. A Matrix That Is Its Own Inverse

## 1. Problem Statement

Assume that a square matrix $`A`$ satisfies

```math
A^2=I.
```

Show that

```math
A^{-1}=A.
```

Then give an example of a $`2\times2`$ matrix different from $`I`$ and $`-I`$ that satisfies this condition, and verify it by multiplication.

**What we are looking for:** a short proof that $`A`$ is its own inverse, and a concrete example.

## 2. Theoretical Background and Concepts

- **Definition of the inverse:** $`B=A^{-1}`$ if $`AB=I`$ and $`BA=I`$.
- Matrices with $`A^2=I`$ are called **involutions**: applying them twice returns everything to its original position (for example reflections).

## 3. Detailed Step-by-Step Solution

### Step 1 – Proof that $`A^{-1}=A`$

We check the definition with $`B=A`$:

```math
A\cdot A=A^2=I\qquad\text{and}\qquad A\cdot A=A^2=I.
```

Both conditions $`AB=I`$ and $`BA=I`$ hold for $`B=A`$. Therefore $`A`$ is invertible and

```math
A^{-1}=A.\qquad\blacksquare
```

<sub>Explanation: the definition says the inverse is the matrix that gives I when multiplied with A. Since A times A is I, the matrix A itself does this job, so A is its own inverse.</sub>

### Step 2 – Choosing an example

Take the **reflection across the $`x`$-axis**:

```math
A=\begin{pmatrix}1&0\\0&-1\end{pmatrix},
```

which sends $`(x,y)\mapsto(x,-y)`$. Reflecting twice brings every point back, so we expect $`A^2=I`$. Clearly $`A\neq I`$ and $`A\neq-I`$.

<sub>Explanation: a mirror reflection is a natural example: if you reflect a point and then reflect it again, you are back where you started.</sub>

### Step 3 – Verification by multiplication

```math
A^2=\begin{pmatrix}1&0\\0&-1\end{pmatrix}\begin{pmatrix}1&0\\0&-1\end{pmatrix}=\begin{pmatrix}1\cdot1+0 & 0+0\\ 0+0 & 0+(-1)(-1)\end{pmatrix}=\begin{pmatrix}1&0\\0&1\end{pmatrix}=I. \ ✔
```

<sub>Explanation: multiplying the matrix by itself gives the identity, so this example really satisfies A² = I.</sub>

### Final Answer

If $`A^2=I`$, then $`A\cdot A=I`$ in both orders, so by definition $`A^{-1}=A`$.

Example: $`A=\begin{pmatrix}1&0\\0&-1\end{pmatrix}`$ (reflection across the $`x`$-axis), with $`A^2=I`$.

## 4. Verification and Consistency Checks

- **Another example:** the swap matrix $`P=\begin{pmatrix}0&1\\1&0\end{pmatrix}`$ (reflection across the line $`y=x`$):
  $`\displaystyle P^2=\begin{pmatrix}0\cdot0+1\cdot1 & 0\cdot1+1\cdot0\\ 1\cdot0+0\cdot1 & 1\cdot1+0\cdot0\end{pmatrix}=\begin{pmatrix}1&0\\0&1\end{pmatrix}=I. \ ✔`$
- **Determinant check:** $`A^2=I`$ gives $`(\det A)^2=1`$, so $`\det A=\pm1`$. For our example $`\det A=-1`$ ✔ (reflections reverse orientation).
- **Formula check:** the $`2\times2`$ formula gives $`A^{-1}=\frac{1}{-1}\begin{pmatrix}-1&0\\0&1\end{pmatrix}=\begin{pmatrix}1&0\\0&-1\end{pmatrix}=A`$. ✔
