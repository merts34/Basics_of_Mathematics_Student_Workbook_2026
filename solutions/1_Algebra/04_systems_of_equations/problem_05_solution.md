# Exercise 5. Row Echelon Form and Number of Solutions

## 1. Problem Statement

For the augmented matrix

```math
\left[\begin{array}{ccc|c}1&2&-1&3\\0&1&2&1\\0&0&0&0\end{array}\right]
```

determine the number of solutions and write them in parametric form. Explain how you know how many variables may be chosen freely.

**What we are looking for:** the number of solutions, the parametric form of all solutions, and the rule for counting free variables.

## 2. Theoretical Background and Concepts

Reading a row echelon form $`[U\mid c]`$:

1. If there is a row $`[0\ \cdots\ 0\mid c]`$ with $`c\neq0`$, the system is **inconsistent**.
2. Otherwise the system is consistent, and
   $`\displaystyle \#\text{free variables}=\#\text{unknowns}-\#\text{pivots}.`$
   - 0 free variables → exactly one solution;
   - at least 1 free variable → infinitely many solutions.

Let the unknowns be $`x_1,x_2,x_3`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Consistency

The last row is $`[0\ 0\ 0\mid 0]`$, i.e. $`0=0`$, which is always true. There is no row of the form $`[0\ 0\ 0\mid c\neq0]`$, so the system is **consistent**.

<sub>Explanation: a zero row with zero on the right is harmless; only a zero row with a nonzero number on the right would make the system impossible.</sub>

### Step 2 – Counting pivots and free variables

Pivots (first nonzero entries of the nonzero rows) are in **column 1** (entry $`1`$) and **column 2** (entry $`1`$). Column 3 has no pivot.

```math
\#\text{free}=3\text{ unknowns}-2\text{ pivots}=1.
```

So $`x_3`$ is free: $`x_3=s`$, $`s\in\mathbb R`$. The system has **infinitely many** solutions.

<sub>Explanation: each pivot fixes one variable; there are 3 unknowns but only 2 pivots, so one variable, x₃, is left free.</sub>

### Step 3 – Back substitution

- Row 2: $`x_2+2x_3=1\Rightarrow x_2=1-2s`$.
- Row 1: $`x_1+2x_2-x_3=3\Rightarrow x_1=3-2(1-2s)+s=3-2+4s+s=1+5s`$.

<sub>Explanation: I solve the second row for x₂ in terms of s, then substitute into the first row; careful with signs: −2·(1 − 2s) = −2 + 4s.</sub>

### Step 4 – Parametric form

```math
\begin{pmatrix}x_1\\x_2\\x_3\end{pmatrix}=\begin{pmatrix}1+5s\\1-2s\\s\end{pmatrix}=\begin{pmatrix}1\\1\\0\end{pmatrix}+s\begin{pmatrix}5\\-2\\1\end{pmatrix},\qquad s\in\mathbb R.
```

<sub>Explanation: every solution is the fixed point (1, 1, 0) plus some multiple of the direction (5, −2, 1), so the solutions form a line in space.</sub>

### Final Answer

Infinitely many solutions (one free variable):

```math
x_1=1+5s,\qquad x_2=1-2s,\qquad x_3=s,\qquad s\in\mathbb R.
```

The number of free variables equals the number of unknowns ($`3`$) minus the number of pivots ($`2`$), i.e. $`1`$.

## 4. Verification and Consistency Checks

- **General substitution:**
  - Row 1: $`(1+5s)+2(1-2s)-s=1+5s+2-4s-s=3`$ ✔
  - Row 2: $`(1-2s)+2s=1`$ ✔
- **Concrete value $`s=1`$:** $`(x_1,x_2,x_3)=(6,-1,1)`$: $`6-2-1=3`$ ✔ and $`-1+2=1`$ ✔.
