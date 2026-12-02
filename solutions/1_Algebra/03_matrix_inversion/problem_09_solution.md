# Exercise 9. Matrix Equation

## 1. Problem Statement

Given

```math
A=\begin{pmatrix}1&2\\0&1\end{pmatrix},\qquad B=\begin{pmatrix}3&1\\2&4\end{pmatrix}.
```

Solve the equation $`AX=B`$ for $`X`$. Before calculating, decide on which side of the equation $`A^{-1}`$ must be used. Then check the result by computing $`AX`$.

**What we are looking for:** the unknown $`2\times2`$ matrix $`X`$, the correct side for multiplying by $`A^{-1}`$, and a check.

## 2. Theoretical Background and Concepts

- Matrix multiplication is not commutative, so we cannot "divide" by $`A`$. Instead, we multiply both sides by $`A^{-1}`$ **on the same side where $`A`$ stands next to $`X`$**.
- In $`AX=B`$, the matrix $`A`$ is on the **left** of $`X`$, so we multiply both sides by $`A^{-1}`$ **from the left**:
  $`\displaystyle A^{-1}AX=A^{-1}B\ \Rightarrow\ X=A^{-1}B.`$
- Multiplying from the right would give $`AXA^{-1}=BA^{-1}`$, which does not isolate $`X`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Choosing the side

$`A`$ multiplies $`X`$ from the left, so $`A^{-1}`$ must be applied **from the left**: $`X=A^{-1}B`$ (and **not** $`BA^{-1}`$).

<sub>Explanation: to cancel A, the inverse has to stand right next to it. A is on the left of X, so the inverse goes on the left of both sides.</sub>

### Step 2 – Inverse of $`A`$

```math
\det A=1,\qquad A^{-1}=\begin{pmatrix}1&-2\\0&1\end{pmatrix}.
```

<sub>Explanation: the determinant is 1, so the inverse is just A with the diagonal swapped (it is the same) and the sign of the off-diagonal entry changed.</sub>

### Step 3 – Computing $`X=A^{-1}B`$

```math
X=\begin{pmatrix}1&-2\\0&1\end{pmatrix}\begin{pmatrix}3&1\\2&4\end{pmatrix}
=\begin{pmatrix}3-4 & 1-8\\ 2 & 4\end{pmatrix}
=\begin{pmatrix}-1&-7\\2&4\end{pmatrix}.
```

<sub>Explanation: multiplying by A⁻¹ from the left subtracts twice the second row of B from the first row, and leaves the second row as it is.</sub>

### Step 4 – Check: computing $`AX`$

```math
AX=\begin{pmatrix}1&2\\0&1\end{pmatrix}\begin{pmatrix}-1&-7\\2&4\end{pmatrix}
=\begin{pmatrix}-1+4 & -7+8\\ 2 & 4\end{pmatrix}
=\begin{pmatrix}3&1\\2&4\end{pmatrix}=B. \ ✔
```

<sub>Explanation: putting X back into the original equation gives exactly B, so the solution is correct.</sub>

### Final Answer

```math
X=A^{-1}B=\begin{pmatrix}-1&-7\\2&4\end{pmatrix}.
```

## 4. Verification and Consistency Checks

- **Substitution:** $`AX=B`$ was confirmed in Step 4. ✔
- **The wrong side gives a wrong answer:**
  $`\displaystyle BA^{-1}=\begin{pmatrix}3&1\\2&4\end{pmatrix}\begin{pmatrix}1&-2\\0&1\end{pmatrix}=\begin{pmatrix}3&-5\\2&0\end{pmatrix},`$
  and $`A\cdot BA^{-1}=\begin{pmatrix}7&-5\\2&0\end{pmatrix}\neq B`$. This shows that the side on which $`A^{-1}`$ is used really matters. ✔
- **Determinant:** $`\det X=\det A^{-1}\det B=1\cdot(12-2)=10`$; directly $`(-1)\cdot4-(-7)\cdot2=-4+14=10`$. ✔
