# Exercise 1. From a System to a Matrix

## 1. Problem Statement

Write the system

```math
\begin{cases}2x-y+z=4,\\x+3y-2z=1,\\3x+y+z=7.\end{cases}
```

in the form $`Ax=b`$. Identify the coefficient matrix, the vector of unknowns, and the right-hand side vector. Explain how each row of the matrix corresponds to one equation.

**What we are looking for:** the matrix $`A`$, the vector of unknowns $`\mathbf x`$, the vector $`b`$, and an explanation of the correspondence between rows and equations.

## 2. Theoretical Background and Concepts

- A linear system with $`m`$ equations and $`n`$ unknowns can be written as $`A\mathbf x=b`$, where
  - $`A`$ ($`m\times n`$) is the **coefficient matrix**: row $`i`$ contains the coefficients of equation $`i`$, column $`j`$ contains the coefficients of the $`j`$-th unknown;
  - $`\mathbf x`$ ($`n\times1`$) is the **vector of unknowns**;
  - $`b`$ ($`m\times1`$) is the **right-hand side vector**.
- The product $`A\mathbf x`$ is computed row by row, and row $`i`$ of $`A`$ times $`\mathbf x`$ gives exactly the left side of equation $`i`$.
- (We write $`\mathbf x`$ in bold for the vector, to distinguish it from the unknown $`x`$.)

## 3. Detailed Step-by-Step Solution

### Step 1 – Ordering the unknowns

We fix the order of unknowns as $`x,y,z`$. Missing terms would be written with coefficient $`0`$, and a term like $`-y`$ has coefficient $`-1`$.

<sub>Explanation: each column of the matrix belongs to one unknown, so first I decide the order x, y, z and keep it in every equation.</sub>

### Step 2 – Coefficient matrix, unknowns, right-hand side

```math
A=\begin{pmatrix}2&-1&1\\1&3&-2\\3&1&1\end{pmatrix},\qquad
\mathbf x=\begin{pmatrix}x\\y\\z\end{pmatrix},\qquad
b=\begin{pmatrix}4\\1\\7\end{pmatrix}.
```

<sub>Explanation: I copy the numbers in front of x, y and z from each equation into one row of A, and the numbers on the right of the equals sign into the vector b.</sub>

### Step 3 – The system in matrix form

```math
\begin{pmatrix}2&-1&1\\1&3&-2\\3&1&1\end{pmatrix}\begin{pmatrix}x\\y\\z\end{pmatrix}=\begin{pmatrix}4\\1\\7\end{pmatrix}.
```

<sub>Explanation: this one matrix equation contains all three original equations at once.</sub>

### Step 4 – Rows correspond to equations

Multiplying out $`A\mathbf x`$ row by row:

```math
A\mathbf x=\begin{pmatrix}2x-y+z\\x+3y-2z\\3x+y+z\end{pmatrix}.
```

- Row 1 of $`A`$, $`(2,-1,1)`$, times $`\mathbf x`$ gives $`2x-y+z`$ — the left side of equation 1; it must equal $`b_1=4`$.
- Row 2, $`(1,3,-2)`$, gives $`x+3y-2z`$ — equation 2, equal to $`b_2=1`$.
- Row 3, $`(3,1,1)`$, gives $`3x+y+z`$ — equation 3, equal to $`b_3=7`$.

So $`A\mathbf x=b`$ is equivalent to the three equations of the system. Similarly, column 1 of $`A`$ collects all coefficients of $`x`$, column 2 those of $`y`$, and column 3 those of $`z`$.

<sub>Explanation: when I multiply A by the vector of unknowns, each row produces the left side of one equation. Setting it equal to the matching entry of b gives back that equation.</sub>

### Final Answer

```math
A=\begin{pmatrix}2&-1&1\\1&3&-2\\3&1&1\end{pmatrix},\quad \mathbf x=\begin{pmatrix}x\\y\\z\end{pmatrix},\quad b=\begin{pmatrix}4\\1\\7\end{pmatrix},\qquad A\mathbf x=b.
```

Row $`i`$ of $`A`$ holds the coefficients of equation $`i`$, and $`b_i`$ is its right-hand side.

## 4. Verification and Consistency Checks

- **Sizes:** 3 equations and 3 unknowns, so $`A`$ is $`3\times3`$, $`\mathbf x`$ and $`b`$ are $`3\times1`$; $`(3\times3)(3\times1)=3\times1`$. ✔
- **Back-translation:** multiplying out $`A\mathbf x`$ (Step 4) recreates exactly the original left-hand sides, including the signs $`-y`$ and $`-2z`$. ✔
- **Bonus check (not required):** $`\det A=2(3+2)-(-1)(1+6)+1(1-9)=10+7-8=9\neq0`$, so this system has exactly one solution.
