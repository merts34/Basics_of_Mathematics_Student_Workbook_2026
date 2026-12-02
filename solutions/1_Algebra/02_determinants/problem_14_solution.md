# Exercise 14. A System of Equations and the Determinant

## 1. Problem Statement

Consider the system $`Ax=b`$, where

```math
A=\begin{pmatrix}1&2\\k&4\end{pmatrix}.
```

For which values of $`k`$ does the system have exactly one solution for every $`b`$? For the remaining value, give an example of a right-hand side $`b`$ for which the system has infinitely many solutions, and an example for which it has no solution.

**What we are looking for:** the values of $`k`$ giving a unique solution for all $`b`$, and for the exceptional $`k`$ two example vectors $`b`$ (one with infinitely many solutions, one with none).

## 2. Theoretical Background and Concepts

- For a square system $`Ax=b`$:
  - if $`\det A\neq0`$, then $`A`$ is invertible and the system has **exactly one solution** $`x=A^{-1}b`$ for **every** $`b`$;
  - if $`\det A=0`$, then for each $`b`$ the system has either **no solution** or **infinitely many** solutions — never exactly one.
- Which case occurs when $`\det A=0`$ depends on whether the equations are consistent (whether $`b`$ fits the dependence between the rows).

## 3. Detailed Step-by-Step Solution

### Step 1 – Determinant

```math
\det A=1\cdot4-2\cdot k=4-2k.
```

<sub>Explanation: I use the 2 by 2 rule: 1 times 4 minus 2 times k.</sub>

### Step 2 – Values of $`k`$ with a unique solution

```math
4-2k\neq0\iff k\neq2.
```

So for **every $`k\neq2`$** the system has exactly one solution for every $`b`$.

<sub>Explanation: when the determinant is not zero, the matrix can be inverted, and the inverse gives exactly one solution no matter what b is.</sub>

### Step 3 – The exceptional value $`k=2`$

```math
A=\begin{pmatrix}1&2\\2&4\end{pmatrix},\qquad \text{row}_2=2\cdot\text{row}_1.
```

With $`b=(b_1,b_2)^T`$ the system is

```math
\begin{cases}x+2y=b_1\\2x+4y=b_2\end{cases}
```

The left side of the second equation is twice the left side of the first, so the system is consistent **only if $`b_2=2b_1`$**.

<sub>Explanation: for k = 2 the second equation is just the first equation doubled on the left side. So everything depends on whether the right side is also doubled.</sub>

### Step 4 – Example with infinitely many solutions

Take $`b=\begin{pmatrix}1\\2\end{pmatrix}`$ (here $`b_2=2b_1`$). Both equations reduce to $`x+2y=1`$, which is one line of solutions:

```math
x=1-2s,\quad y=s,\qquad s\in\mathbb R.
```

<sub>Explanation: the second equation is exactly twice the first one, so it gives no new information. One equation with two unknowns has a whole line of solutions.</sub>

### Step 5 – Example with no solution

Take $`b=\begin{pmatrix}1\\0\end{pmatrix}`$. Then

```math
x+2y=1\quad\text{and}\quad 2x+4y=0\ \Rightarrow\ x+2y=0,
```

which contradicts $`x+2y=1`$. There is **no solution**.

<sub>Explanation: the two equations say that the same expression x + 2y equals both 1 and 0, which is impossible. Geometrically these are two parallel lines that never meet.</sub>

### Final Answer

- For every $`k\neq2`$: $`\det A=4-2k\neq0`$, so the system has exactly one solution for every $`b`$.
- For $`k=2`$:
  - $`b=\begin{pmatrix}1\\2\end{pmatrix}`$ gives infinitely many solutions ($`x=1-2s,\ y=s`$);
  - $`b=\begin{pmatrix}1\\0\end{pmatrix}`$ gives no solution.

## 4. Verification and Consistency Checks

- **Infinitely many solutions check:** for $`s=0`$: $`(x,y)=(1,0)`$ gives $`1+0=1`$ and $`2+0=2`$ ✔; for $`s=1`$: $`(x,y)=(-1,1)`$ gives $`-1+2=1`$ and $`-2+4=2`$ ✔.
- **Unique solution example ($`k=0`$):** $`A=\begin{pmatrix}1&2\\0&4\end{pmatrix}`$, $`b=\begin{pmatrix}1\\0\end{pmatrix}`$ gives $`y=0,\ x=1`$, a single solution, consistent with $`k\neq2`$. ✔
- **General rule:** for $`k=2`$ the system is solvable exactly when $`b`$ lies on the line $`b_2=2b_1`$ (the column space of $`A`$), matching both examples. ✔
