# Exercise 15. Two Methods for Solving the Same System

## 1. Problem Statement

For

```math
A=\begin{pmatrix}2&1\\1&3\end{pmatrix},\qquad b=\begin{pmatrix}7\\8\end{pmatrix}
```

solve $`Ax=b`$ in two ways:

1. using $`A^{-1}b`$,
2. using Gaussian elimination.

Compare both solutions, the number of essential steps, and state which method was simpler in this example.

**What we are looking for:** the solution $`x=(x_1,x_2)^T`$ obtained by two methods, and a comparison of the methods.

## 2. Theoretical Background and Concepts

- **Method 1 (inverse):** if $`\det A\neq0`$, then $`x=A^{-1}b`$. For $`2\times2`$ matrices $`A^{-1}`$ is given by the explicit formula.
- **Method 2 (Gaussian elimination):** write the augmented matrix $`[A\mid b]`$, use row operations to reach an upper triangular form, then solve by back substitution. Row operations do not change the set of solutions.

The system written out:

```math
\begin{cases}2x_1+x_2=7\\ x_1+3x_2=8\end{cases}
```

## 3. Detailed Step-by-Step Solution

### Method 1 – Using $`A^{-1}b`$

**Step 1.1 – Inverse:**

```math
\det A=6-1=5,\qquad A^{-1}=\frac15\begin{pmatrix}3&-1\\-1&2\end{pmatrix}.
```

<sub>Explanation: the determinant is 5, so the inverse exists; I use the 2 by 2 formula.</sub>

**Step 1.2 – Multiply by $`b`$:**

```math
x=\frac15\begin{pmatrix}3&-1\\-1&2\end{pmatrix}\begin{pmatrix}7\\8\end{pmatrix}=\frac15\begin{pmatrix}21-8\\-7+16\end{pmatrix}=\frac15\begin{pmatrix}13\\9\end{pmatrix}=\begin{pmatrix}\frac{13}{5}\\[2pt]\frac95\end{pmatrix}.
```

<sub>Explanation: I multiply the inverse by the right-hand side; the first entry is (21 − 8)/5 and the second is (−7 + 16)/5.</sub>

### Method 2 – Gaussian elimination

**Step 2.1 – Augmented matrix and swap** (to get a pivot equal to 1 and avoid fractions):

```math
\left[\begin{array}{cc|c}2&1&7\\1&3&8\end{array}\right]\xrightarrow{R_1\leftrightarrow R_2}\left[\begin{array}{cc|c}1&3&8\\2&1&7\end{array}\right]
```

<sub>Explanation: I swap the equations so that the first one starts with 1, which makes the next step simpler. Swapping equations does not change the solutions.</sub>

**Step 2.2 – Eliminate $`x_1`$ from the second equation:** $`R_2\leftarrow R_2-2R_1`$

```math
\left[\begin{array}{cc|c}1&3&8\\0&-5&-9\end{array}\right]
```

<sub>Explanation: (2, 1 | 7) minus 2 times (1, 3 | 8) gives (0, −5 | −9). Now the second equation contains only x₂.</sub>

**Step 2.3 – Back substitution:**

```math
-5x_2=-9\ \Rightarrow\ x_2=\frac95,\qquad x_1=8-3x_2=8-\frac{27}{5}=\frac{13}{5}.
```

<sub>Explanation: I solve the last equation for x₂ and then put it into the first equation to find x₁.</sub>

### Comparison

| | Method 1 ($`A^{-1}b`$) | Method 2 (elimination) |
|---|---|---|
| Result | $`x=(\tfrac{13}{5},\tfrac95)`$ | $`x=(\tfrac{13}{5},\tfrac95)`$ |
| Essential steps | determinant, building $`A^{-1}`$, matrix–vector product (4 multiplications, 2 additions, then dividing by 5) | one swap, one row operation, two back-substitution steps |
| Extra result | gives $`A^{-1}`$, reusable for other right-hand sides $`b`$ | only the solution for this $`b`$ |

Both methods give the **same solution**. In this example **Gaussian elimination was simpler**: it needed fewer operations and the fractions appeared only at the very end. The inverse method becomes worthwhile when we must solve $`Ax=b`$ for **many different** vectors $`b`$ with the same $`A`$, because $`A^{-1}`$ is computed only once. For larger matrices, elimination is almost always cheaper than computing the full inverse.

<sub>Explanation: both methods agree, but elimination took fewer steps here. The inverse is only worth computing if I need to solve many systems with the same matrix.</sub>

### Final Answer

```math
x=\begin{pmatrix}\frac{13}{5}\\[2pt]\frac95\end{pmatrix}=\begin{pmatrix}2.6\\1.8\end{pmatrix}.
```

Both methods give the same solution; in this example Gaussian elimination was simpler.

## 4. Verification and Consistency Checks

**Substitution into the original system:**

```math
2\cdot\frac{13}{5}+\frac95=\frac{26+9}{5}=\frac{35}{5}=7\ ✔,\qquad \frac{13}{5}+3\cdot\frac95=\frac{13+27}{5}=\frac{40}{5}=8\ ✔.
```

**Consistency with Exercise 6:** the matrix $`A`$ is the same as there, and the same $`A^{-1}=\frac15\begin{pmatrix}3&-1\\-1&2\end{pmatrix}`$ was used, illustrating that once $`A^{-1}`$ is known it can be reused for a new right-hand side. ✔
