# Exercise 13. Does Every Equation Add New Information?

## 1. Problem Statement

Consider the system

```math
x_1+x_2=10,\qquad x_2+x_3=8,\qquad x_1-x_3=2.
```

Solve it and check whether all three equations are independently necessary to describe the solution set. If one follows from the others, show this by calculation.

**What we are looking for:** the full solution set, and whether one equation is redundant (a consequence of the other two).

## 2. Theoretical Background and Concepts

- An equation is **redundant** if it is a linear combination of the other equations: then every solution of the others automatically satisfies it, and removing it does not change the solution set.
- In elimination, a redundant equation turns into a row $`[0\ 0\ 0\mid 0]`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Augmented matrix

```math
\left[\begin{array}{ccc|c}1&1&0&10\\0&1&1&8\\1&0&-1&2\end{array}\right]
```

<sub>Explanation: each row is one equation; missing unknowns get coefficient 0.</sub>

### Step 2 – $`R_3\leftarrow R_3-R_1`$

```math
\left[\begin{array}{ccc|c}1&1&0&10\\0&1&1&8\\0&-1&-1&-8\end{array}\right]
```

<sub>Explanation: (1, 0, −1 | 2) − (1, 1, 0 | 10) = (0, −1, −1 | −8).</sub>

### Step 3 – $`R_3\leftarrow R_3+R_2`$

```math
\left[\begin{array}{ccc|c}1&1&0&10\\0&1&1&8\\0&0&0&0\end{array}\right]
```

<sub>Explanation: the third row becomes completely zero, including the right-hand side. This means the third equation contained no new information.</sub>

### Step 4 – Showing the redundancy explicitly

The steps $`R_3-R_1+R_2`$ produced zero, so $`R_3=R_1-R_2`$. Indeed, subtracting the second equation from the first:

```math
(x_1+x_2)-(x_2+x_3)=10-8\quad\Longrightarrow\quad x_1-x_3=2,
```

which is **exactly the third equation**. So the third equation follows from the first two and is not independently necessary. (Equally, any one of the three equations follows from the other two.)

<sub>Explanation: if I subtract the second equation from the first, x₂ cancels and I get exactly the third equation. So the third one is automatically true whenever the first two are.</sub>

### Step 5 – Solving

Two independent equations, three unknowns → one free variable. Let $`x_3=s`$:

```math
x_2=8-s,\qquad x_1=10-x_2=2+s.
```

```math
\begin{pmatrix}x_1\\x_2\\x_3\end{pmatrix}=\begin{pmatrix}2\\8\\0\end{pmatrix}+s\begin{pmatrix}1\\-1\\1\end{pmatrix},\qquad s\in\mathbb R.
```

<sub>Explanation: only two equations really constrain the three unknowns, so one unknown is free; I choose x₃ = s and express the others through it.</sub>

### Final Answer

Infinitely many solutions:

```math
x_1=2+s,\qquad x_2=8-s,\qquad x_3=s,\qquad s\in\mathbb R.
```

Not all three equations are necessary: the third equation equals the first minus the second, so it adds no new information.

## 4. Verification and Consistency Checks

- **General substitution:** $`(2+s)+(8-s)=10`$ ✔; $`(8-s)+s=8`$ ✔; $`(2+s)-s=2`$ ✔.
- **Concrete value $`s=3`$:** $`(5,5,3)`$: $`5+5=10`$ ✔, $`5+3=8`$ ✔, $`5-3=2`$ ✔.
- **Determinant:** $`\det\begin{pmatrix}1&1&0\\0&1&1\\1&0&-1\end{pmatrix}=1(-1-0)-1(0-1)+0=0`$, consistent with the dependence between the equations. ✔
