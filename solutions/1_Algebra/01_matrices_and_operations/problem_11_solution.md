# Exercise 11. When Do Matrices Commute?

## 1. Problem Statement

Given

```math
A=\begin{pmatrix}1&1\\0&1\end{pmatrix},\qquad
B=\begin{pmatrix}a&b\\c&d\end{pmatrix}.
```

Find the conditions on $`a,b,c,d`$ under which $`AB=BA`$. Describe the general form of all such matrices $`B`$.

**What we are looking for:** equations on $`a,b,c,d`$ that are equivalent to $`AB=BA`$, and a description of all matrices $`B`$ that commute with $`A`$.

## 2. Theoretical Background and Concepts

- Matrix multiplication is not commutative in general (see Exercise 4), but **some pairs** of matrices do commute.
- To find all $`B`$ with $`AB=BA`$, we compute both products with unknown entries and require that **all four corresponding entries are equal**. This gives a system of linear equations in $`a,b,c,d`$.
- Note that $`A=I+N`$ with $`N=\begin{pmatrix}0&1\\0&0\end{pmatrix}`$. Since $`I`$ commutes with everything, $`AB=BA`$ is equivalent to $`NB=BN`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Computing $`AB`$

```math
AB=\begin{pmatrix}1&1\\0&1\end{pmatrix}\begin{pmatrix}a&b\\c&d\end{pmatrix}
=\begin{pmatrix}a+c & b+d\\ c & d\end{pmatrix}.
```

<sub>Explanation: multiplying by A from the left adds the second row of B to the first row and keeps the second row unchanged.</sub>

### Step 2 – Computing $`BA`$

```math
BA=\begin{pmatrix}a&b\\c&d\end{pmatrix}\begin{pmatrix}1&1\\0&1\end{pmatrix}
=\begin{pmatrix}a & a+b\\ c & c+d\end{pmatrix}.
```

<sub>Explanation: multiplying by A from the right adds the first column of B to the second column and keeps the first column unchanged.</sub>

### Step 3 – Setting the entries equal

$`AB=BA`$ means:

| Position | Equation | Simplified |
|---|---|---|
| (1,1) | $`a+c=a`$ | $`c=0`$ |
| (1,2) | $`b+d=a+b`$ | $`d=a`$ |
| (2,1) | $`c=c`$ | always true |
| (2,2) | $`d=c+d`$ | $`c=0`$ |

So the conditions are

```math
c=0\quad\text{and}\quad d=a,
```

while $`b`$ can be any number.

<sub>Explanation: two matrices are equal only if every entry matches, so I get four equations. Two of them say c must be zero, one says d must equal a, and one is always true, so b is free.</sub>

### Step 4 – General form of $`B`$

```math
B=\begin{pmatrix}a&b\\0&a\end{pmatrix},\qquad a,b\in\mathbb R.
```

This can also be written as

```math
B=a\begin{pmatrix}1&0\\0&1\end{pmatrix}+b\begin{pmatrix}0&1\\0&0\end{pmatrix}=aI+bN,
```

or equivalently $`B=(a-b)I+bA`$. So the matrices commuting with $`A`$ are exactly the **combinations of $`I`$ and $`A`$**.

<sub>Explanation: B must be upper triangular with the same number on both diagonal places, and the top-right number can be anything. Such matrices are just combinations of I and A, which obviously commute with A.</sub>

### Final Answer

$`AB=BA`$ if and only if $`c=0`$ and $`d=a`$ ($`b`$ arbitrary). All such matrices have the form

```math
B=\begin{pmatrix}a&b\\0&a\end{pmatrix}=aI+b\begin{pmatrix}0&1\\0&0\end{pmatrix},\qquad a,b\in\mathbb R.
```

## 4. Verification and Consistency Checks

- **General check:** for $`B=\begin{pmatrix}a&b\\0&a\end{pmatrix}`$:
  $`\displaystyle AB=\begin{pmatrix}a&a+b\\0&a\end{pmatrix},\qquad BA=\begin{pmatrix}a&a+b\\0&a\end{pmatrix}. \ ✔`$
- **Concrete example:** $`a=2,\ b=5`$: $`B=\begin{pmatrix}2&5\\0&2\end{pmatrix}`$, $`AB=\begin{pmatrix}2&7\\0&2\end{pmatrix}=BA`$. ✔
- **Counterexample (condition violated):** $`B=\begin{pmatrix}2&0\\3&1\end{pmatrix}`$ from Exercise 4 has $`c=3\neq0`$, and there we indeed found $`AB\neq BA`$ (for a similar $`A`$). Here: $`AB=\begin{pmatrix}5&1\\3&1\end{pmatrix}`$, $`BA=\begin{pmatrix}2&2\\3&4\end{pmatrix}`$, not equal. ✔
- **Sanity check:** $`B=I`$ ($`a=1,b=0`$) and $`B=A`$ ($`a=1,b=1`$) must commute with $`A`$, and both have the required form. ✔
