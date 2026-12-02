# Exercise 12. Homogeneous System

## 1. Problem Statement

Solve

```math
\begin{cases}x+2y-z=0,\\2x+4y-2z=0,\\x-y+2z=0.\end{cases}
```

Give all solutions in parametric form and explain why $`(0,0,0)`$ always satisfies a homogeneous system.

**What we are looking for:** the complete solution set in parametric form, and the reason the zero vector is always a solution.

## 2. Theoretical Background and Concepts

- A system $`A\mathbf x=0`$ (all right-hand sides equal to $`0`$) is called **homogeneous**.
- It always has the **trivial solution** $`\mathbf x=0`$. It has nontrivial solutions exactly when there is at least one free variable (equivalently, for a square matrix, when $`\det A=0`$).
- For a homogeneous system, the right-hand side column stays $`0`$ under all row operations, so it is enough to reduce $`A`$ itself.

## 3. Detailed Step-by-Step Solution

### Step 1 – Coefficient matrix

```math
A=\begin{pmatrix}1&2&-1\\2&4&-2\\1&-1&2\end{pmatrix}
```

<sub>Explanation: the right-hand side is all zeros and stays zero during elimination, so I only need to work with the coefficients.</sub>

### Step 2 – $`R_2\leftarrow R_2-2R_1`$, $`R_3\leftarrow R_3-R_1`$

```math
\begin{pmatrix}1&2&-1\\0&0&0\\0&-3&3\end{pmatrix}
```

<sub>Explanation: the second equation is exactly twice the first, so it becomes a zero row. For row 3: (1, −1, 2) − (1, 2, −1) = (0, −3, 3).</sub>

### Step 3 – Swap $`R_2\leftrightarrow R_3`$

```math
\begin{pmatrix}1&2&-1\\0&-3&3\\0&0&0\end{pmatrix}
```

Pivots in the columns of $`x`$ and $`y`$; $`z`$ is **free**: $`z=s`$, $`s\in\mathbb R`$.

<sub>Explanation: after moving the zero row down, there are two pivots and three unknowns, so one variable, z, is free.</sub>

### Step 4 – Back substitution

- Row 2: $`-3y+3z=0\Rightarrow y=z=s`$.
- Row 1: $`x+2y-z=0\Rightarrow x=-2s+s=-s`$.

```math
\begin{pmatrix}x\\y\\z\end{pmatrix}=s\begin{pmatrix}-1\\1\\1\end{pmatrix},\qquad s\in\mathbb R.
```

<sub>Explanation: y must equal z, and then x is −z. All solutions are multiples of one vector (−1, 1, 1), so they form a line through the origin.</sub>

### Step 5 – Why $`(0,0,0)`$ always works

Substituting $`x=y=z=0`$ into any linear equation without a constant term gives
```math
a_1\cdot0+a_2\cdot0+a_3\cdot0=0,
```
which is true for **all** coefficients. In matrix form: $`A\cdot0=0`$ for every matrix $`A`$. So every homogeneous system has at least the trivial solution, and it can never be inconsistent. In our parametric form, $`(0,0,0)`$ is obtained for $`s=0`$.

<sub>Explanation: if all unknowns are zero, every term on the left is zero, and the right side is also zero, so every equation is automatically true.</sub>

### Final Answer

```math
(x,y,z)=s\,(-1,\,1,\,1),\qquad s\in\mathbb R.
```

The system has infinitely many solutions forming a line through the origin; the zero vector ($`s=0`$) is always a solution of a homogeneous system because $`A\cdot0=0`$.

## 4. Verification and Consistency Checks

- **Check the direction vector** $`(-1,1,1)`$:
  - $`-1+2-1=0`$ ✔
  - $`-2+4-2=0`$ ✔
  - $`-1-1+2=0`$ ✔
  Since the system is homogeneous, every multiple $`s(-1,1,1)`$ also satisfies it.
- **Determinant:** the echelon form has a zero row, so $`\det A=0`$, which is exactly the condition for nontrivial solutions. ✔
