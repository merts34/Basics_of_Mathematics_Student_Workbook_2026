# Exercise 12. Formula for a Matrix Power

## 1. Problem Statement

Let

```math
A=\begin{pmatrix}1&1\\0&1\end{pmatrix}.
```

Compute $`A^2`$, $`A^3`$, and $`A^4`$, and use them to formulate a conjecture for $`A^n`$. Then do not stop after checking one more case: assume the formula is true for $`n`$, multiply by $`A`$, and explain why you obtain exactly the formula for $`n+1`$.

**What we are looking for:** three powers, a general formula for $`A^n`$, and a proof of it by mathematical induction.

## 2. Theoretical Background and Concepts

- $`A^n=\underbrace{A\cdot A\cdots A}_{n\text{ times}}`$, and $`A^{n+1}=A^n\cdot A`$.
- **Mathematical induction** proves a statement $`P(n)`$ for all $`n\ge1`$ in two steps:
  1. **Base case:** check that $`P(1)`$ is true.
  2. **Induction step:** assume $`P(n)`$ is true (induction hypothesis) and show that $`P(n+1)`$ follows.
  Then $`P(1)\Rightarrow P(2)\Rightarrow P(3)\Rightarrow\dots`$, so the statement holds for every $`n`$.
- Checking many examples is not a proof; the induction step is what makes the formula certain.

## 3. Detailed Step-by-Step Solution

### Step 1 – $`A^2`$

```math
A^2=\begin{pmatrix}1&1\\0&1\end{pmatrix}\begin{pmatrix}1&1\\0&1\end{pmatrix}
=\begin{pmatrix}1+0&1+1\\0+0&0+1\end{pmatrix}=\begin{pmatrix}1&2\\0&1\end{pmatrix}.
```

<sub>Explanation: the top-right entry is row 1 times column 2: 1·1 + 1·1 = 2. The other entries stay as in A.</sub>

### Step 2 – $`A^3`$ and $`A^4`$

```math
A^3=A^2A=\begin{pmatrix}1&2\\0&1\end{pmatrix}\begin{pmatrix}1&1\\0&1\end{pmatrix}=\begin{pmatrix}1&1+2\\0&1\end{pmatrix}=\begin{pmatrix}1&3\\0&1\end{pmatrix},
```

```math
A^4=A^3A=\begin{pmatrix}1&3\\0&1\end{pmatrix}\begin{pmatrix}1&1\\0&1\end{pmatrix}=\begin{pmatrix}1&1+3\\0&1\end{pmatrix}=\begin{pmatrix}1&4\\0&1\end{pmatrix}.
```

<sub>Explanation: each time I multiply by A, the top-right number increases by exactly 1, while the diagonal ones and the zero stay the same.</sub>

### Step 3 – Conjecture

| $`n`$ | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| top-right entry of $`A^n`$ | 1 | 2 | 3 | 4 |

Conjecture:

```math
A^n=\begin{pmatrix}1&n\\0&1\end{pmatrix}\quad\text{for every } n\ge1.
```

<sub>Explanation: the top-right entry is always equal to the exponent n, and everything else does not change, so I guess this general formula.</sub>

### Step 4 – Proof by induction

**Base case ($`n=1`$):** $`\begin{pmatrix}1&1\\0&1\end{pmatrix}=A`$. ✔

**Induction step:** assume $`A^n=\begin{pmatrix}1&n\\0&1\end{pmatrix}`$ for some $`n\ge1`$. Then

```math
A^{n+1}=A^n\,A=\begin{pmatrix}1&n\\0&1\end{pmatrix}\begin{pmatrix}1&1\\0&1\end{pmatrix}
=\begin{pmatrix}1\cdot1+n\cdot0 & 1\cdot1+n\cdot1\\ 0\cdot1+1\cdot0 & 0\cdot1+1\cdot1\end{pmatrix}
=\begin{pmatrix}1&n+1\\0&1\end{pmatrix}.
```

This is exactly the formula with $`n`$ replaced by $`n+1`$. Therefore, by induction, the formula holds for all $`n\ge1`$.

**Why it works:** multiplying by $`A`$ from the right adds the first column of the matrix to its second column. The first column of $`A^n`$ is always $`(1,0)^T`$, so each multiplication adds exactly 1 to the top-right entry and 0 to the bottom-right entry.

<sub>Explanation: I assume the formula is true for some n and multiply by A once more. The calculation gives exactly the same formula with n+1, so the pattern can never break: it is true for 1, therefore for 2, therefore for 3, and so on.</sub>

### Final Answer

```math
A^2=\begin{pmatrix}1&2\\0&1\end{pmatrix},\quad
A^3=\begin{pmatrix}1&3\\0&1\end{pmatrix},\quad
A^4=\begin{pmatrix}1&4\\0&1\end{pmatrix},\qquad
A^n=\begin{pmatrix}1&n\\0&1\end{pmatrix}\ \ (n\ge1).
```

## 4. Verification and Consistency Checks

- **Formula vs. computations:** $`n=2,3,4`$ give top-right entries $`2,3,4`$, matching Steps 1–2. ✔
- **Different grouping:** $`A^4=A^2A^2=\begin{pmatrix}1&2\\0&1\end{pmatrix}\begin{pmatrix}1&2\\0&1\end{pmatrix}=\begin{pmatrix}1&4\\0&1\end{pmatrix}`$. ✔ In general the formula gives $`A^mA^n=\begin{pmatrix}1&m+n\\0&1\end{pmatrix}=A^{m+n}`$, consistent with the power rule.
- **Determinant:** $`\det A=1`$, so $`\det A^n=1`$ for all $`n`$; indeed $`1\cdot1-n\cdot0=1`$. ✔
- **Geometric meaning:** $`A`$ is a horizontal shear $`(x,y)\mapsto(x+y,\,y)`$; applying it $`n`$ times shifts by $`ny`$, i.e. $`(x,y)\mapsto(x+ny,\,y)`$, which is exactly the matrix $`\begin{pmatrix}1&n\\0&1\end{pmatrix}`$. ✔
