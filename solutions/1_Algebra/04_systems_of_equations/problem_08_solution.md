# Exercise 8. Two Systems with the Same Coefficient Matrix

## 1. Problem Statement

Solve by elimination the two systems

```math
\begin{cases}2x+y=5,\\x-y=1,\end{cases}\qquad\qquad \begin{cases}2x+y=1,\\x-y=4.\end{cases}
```

Compare the successive elimination steps. Which part of the calculation is the same in both cases, and why?

**What we are looking for:** both solutions, a side-by-side comparison of the elimination steps, and an explanation of what is shared.

## 2. Theoretical Background and Concepts

- Both systems have the **same coefficient matrix** $`A=\begin{pmatrix}2&1\\1&-1\end{pmatrix}`$ and different right-hand sides $`b_1=\begin{pmatrix}5\\1\end{pmatrix}`$, $`b_2=\begin{pmatrix}1\\4\end{pmatrix}`$.
- The choice of row operations in elimination depends **only on the entries of $`A`$** (the pivots and the numbers below them), not on $`b`$. The right-hand side just "follows along".
- Therefore both systems can be solved at once with a doubly augmented matrix $`[A\mid b_1\ b_2]`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Both systems in one augmented matrix

```math
\left[\begin{array}{cc|c|c}2&1&5&1\\1&-1&1&4\end{array}\right]
```

<sub>Explanation: since the left part is the same, I write both right-hand sides next to each other and do the elimination only once.</sub>

### Step 2 – $`R_1\leftrightarrow R_2`$ (pivot 1)

```math
\left[\begin{array}{cc|c|c}1&-1&1&4\\2&1&5&1\end{array}\right]
```

<sub>Explanation: I swap the equations so that the first pivot is 1; this decision depends only on the coefficients on the left.</sub>

### Step 3 – $`R_2\leftarrow R_2-2R_1`$

```math
\left[\begin{array}{cc|c|c}1&-1&1&4\\0&3&3&-7\end{array}\right]
```

<sub>Explanation: on the left, (2, 1) − 2·(1, −1) = (0, 3). On the right: 5 − 2·1 = 3 for the first system and 1 − 2·4 = −7 for the second.</sub>

### Step 4 – Back substitution for each system

**System 1** (column $`b_1`$): $`3y=3\Rightarrow y=1`$; $`x-y=1\Rightarrow x=2`$.

**System 2** (column $`b_2`$): $`3y=-7\Rightarrow y=-\frac73`$; $`x-y=4\Rightarrow x=4-\frac73=\frac53`$.

<sub>Explanation: the triangular left part is the same, so back substitution follows the same pattern; only the numbers from the right-hand side differ.</sub>

### Step 5 – Comparison of the steps

| Step | Left part ($`A`$) | Right side, system 1 | Right side, system 2 |
|---|---|---|---|
| start | $`\begin{pmatrix}2&1\\1&-1\end{pmatrix}`$ | $`(5,1)`$ | $`(1,4)`$ |
| $`R_1\leftrightarrow R_2`$ | $`\begin{pmatrix}1&-1\\2&1\end{pmatrix}`$ | $`(1,5)`$ | $`(4,1)`$ |
| $`R_2\leftarrow R_2-2R_1`$ | $`\begin{pmatrix}1&-1\\0&3\end{pmatrix}`$ | $`(1,3)`$ | $`(4,-7)`$ |

**The same in both cases:** the sequence of row operations (the swap and $`R_2\leftarrow R_2-2R_1`$), the multiplier $`2`$, the pivots $`1`$ and $`3`$, and the resulting triangular matrix $`\begin{pmatrix}1&-1\\0&3\end{pmatrix}`$.

**Why:** the operations are chosen to create zeros in $`A`$, so they are determined entirely by $`A`$. The right-hand side only undergoes the same operations and does not influence which operations are chosen.

<sub>Explanation: the row operations are decided by the coefficient matrix alone, so all the "planning" is shared. Only the last column changes from one system to the other.</sub>

### Final Answer

- System 1: $`x=2,\ y=1`$.
- System 2: $`x=\frac53,\ y=-\frac73`$.

The row operations and the reduced coefficient matrix are identical in both cases, because they depend only on the common coefficient matrix $`A`$.

## 4. Verification and Consistency Checks

- **System 1:** $`2\cdot2+1=5`$ ✔, $`2-1=1`$ ✔.
- **System 2:** $`2\cdot\frac53-\frac73=\frac{10-7}{3}=1`$ ✔, $`\frac53+\frac73=\frac{12}{3}=4`$ ✔.
- **Inverse check:** $`A^{-1}=\frac{1}{-3}\begin{pmatrix}-1&-1\\-1&2\end{pmatrix}=\frac13\begin{pmatrix}1&1\\1&-2\end{pmatrix}`$; $`A^{-1}b_1=\frac13(6,3)=(2,1)`$ ✔ and $`A^{-1}b_2=\frac13(5,-7)=(\frac53,-\frac73)`$ ✔.
