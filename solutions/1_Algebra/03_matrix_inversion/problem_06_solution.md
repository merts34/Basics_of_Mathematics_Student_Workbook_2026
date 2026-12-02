# Exercise 6. Solving a System Using the Inverse

## 1. Problem Statement

Solve

```math
Ax=b,
```

where

```math
A=\begin{pmatrix}2&1\\1&3\end{pmatrix},\qquad b=\begin{pmatrix}5\\7\end{pmatrix},
```

using $`x=A^{-1}b`$. Then substitute the resulting vector back into the equation and check the result.

**What we are looking for:** the vector $`x=(x_1,x_2)^T`$, computed as $`A^{-1}b`$, and a substitution check.

## 2. Theoretical Background and Concepts

- If $`A`$ is invertible, multiply both sides of $`Ax=b`$ **from the left** by $`A^{-1}`$:
  $`\displaystyle A^{-1}Ax=A^{-1}b\ \Rightarrow\ Ix=A^{-1}b\ \Rightarrow\ x=A^{-1}b.`$
  The solution exists and is unique.
- $`2\times2`$ inverse formula: $`\begin{pmatrix}a&b\\c&d\end{pmatrix}^{-1}=\dfrac{1}{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Determinant and inverse

```math
\det A=2\cdot3-1\cdot1=5\neq0,\qquad A^{-1}=\frac15\begin{pmatrix}3&-1\\-1&2\end{pmatrix}.
```

<sub>Explanation: the determinant is 5, so the inverse exists. I swap the diagonal entries, change the sign of the others, and divide by 5.</sub>

### Step 2 – Computing $`x=A^{-1}b`$

```math
x=\frac15\begin{pmatrix}3&-1\\-1&2\end{pmatrix}\begin{pmatrix}5\\7\end{pmatrix}
=\frac15\begin{pmatrix}15-7\\-5+14\end{pmatrix}=\frac15\begin{pmatrix}8\\9\end{pmatrix}=\begin{pmatrix}\frac85\\[2pt]\frac95\end{pmatrix}.
```

<sub>Explanation: I multiply the inverse by the right-hand side b. The first entry is (3·5 − 1·7)/5 = 8/5 and the second is (−1·5 + 2·7)/5 = 9/5.</sub>

### Step 3 – Substitution check

```math
Ax=\begin{pmatrix}2&1\\1&3\end{pmatrix}\begin{pmatrix}\frac85\\[2pt]\frac95\end{pmatrix}
=\begin{pmatrix}\frac{16}{5}+\frac95\\[2pt]\frac85+\frac{27}{5}\end{pmatrix}
=\begin{pmatrix}\frac{25}{5}\\[2pt]\frac{35}{5}\end{pmatrix}=\begin{pmatrix}5\\7\end{pmatrix}=b. \ ✔
```

<sub>Explanation: I put the solution back into the original equations. The first gives 25/5 = 5 and the second 35/5 = 7, exactly the right-hand side, so the solution is correct.</sub>

### Final Answer

```math
x=\begin{pmatrix}\frac85\\[2pt]\frac95\end{pmatrix},\qquad\text{i.e. } x_1=1.6,\ x_2=1.8.
```

## 4. Verification and Consistency Checks

- **Substitution:** done in Step 3, both equations $`2x_1+x_2=5`$ and $`x_1+3x_2=7`$ are satisfied. ✔
- **Independent method (elimination):** from the first equation $`x_2=5-2x_1`$; substituting into the second: $`x_1+15-6x_1=7\Rightarrow -5x_1=-8\Rightarrow x_1=\frac85`$, and $`x_2=5-\frac{16}{5}=\frac95`$. ✔
- **Uniqueness:** since $`\det A\neq0`$, this is the only solution.
