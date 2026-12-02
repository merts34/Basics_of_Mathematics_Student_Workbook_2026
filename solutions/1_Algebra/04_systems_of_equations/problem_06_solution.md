# Exercise 6. A System with a Parameter — Which Cases Actually Occur?

## 1. Problem Statement

Analyze, depending on the parameter $`a`$, the system

```math
\begin{cases}x+y=2,\\ax+ay=4.\end{cases}
```

Among the three possibilities — exactly one solution, infinitely many solutions, no solution — determine which actually occur and for which values of $`a`$. If one type cannot occur, explain why.

**What we are looking for:** for each real $`a`$, the type of the system, and an explanation of any case that never happens.

## 2. Theoretical Background and Concepts

- For a square system: if $`\det A\neq0`$ → exactly one solution; if $`\det A=0`$ → either no solution or infinitely many.
- Elimination decides between the last two cases: a row $`[0\ 0\mid c]`$ with $`c\neq0`$ means no solution, a row $`[0\ 0\mid 0]`$ means a free variable and infinitely many solutions.

## 3. Detailed Step-by-Step Solution

### Step 1 – Determinant of the coefficient matrix

```math
A=\begin{pmatrix}1&1\\a&a\end{pmatrix},\qquad \det A=1\cdot a-1\cdot a=0\quad\text{for every } a.
```

<sub>Explanation: the determinant is zero no matter what a is, so this system can never have exactly one solution.</sub>

### Step 2 – Elimination: $`R_2\leftarrow R_2-aR_1`$

```math
\left[\begin{array}{cc|c}1&1&2\\a&a&4\end{array}\right]\longrightarrow\left[\begin{array}{cc|c}1&1&2\\0&0&4-2a\end{array}\right]
```

<sub>Explanation: subtracting a times the first row removes both coefficients in the second row; only the right-hand side 4 − 2a remains.</sub>

### Step 3 – Case $`a=2`$

The last row becomes $`[0\ 0\mid 0]`$, i.e. $`0=0`$. The second equation $`2x+2y=4`$ is just twice the first. Only $`x+y=2`$ remains:

```math
x=2-s,\quad y=s,\qquad s\in\mathbb R.
```

**Infinitely many solutions.**

<sub>Explanation: for a = 2 the second equation is a copy of the first multiplied by 2, so there is really only one equation with two unknowns, which gives a whole line of solutions.</sub>

### Step 4 – Case $`a\neq2`$

The last row is $`[0\ 0\mid 4-2a]`$ with $`4-2a\neq0`$, which means $`0=4-2a\neq0`$ — a contradiction. **No solution.**

Interpretation:

- for $`a=0`$ the second equation reads $`0=4`$, which is false;
- for $`a\neq0`$ it is equivalent to $`x+y=\frac4a\neq2`$, which contradicts $`x+y=2`$ (parallel, distinct lines).

<sub>Explanation: for any other a, the second equation says that x + y must equal 4/a, but the first says x + y = 2; these can't both be true, so there's no solution.</sub>

### Step 5 – Why "exactly one solution" never occurs

Both left-hand sides are multiples of the same expression $`x+y`$ (the second row of $`A`$ is $`a`$ times the first), so the determinant is always $`0`$. The two equations can never describe two **intersecting** lines — they always describe either the same line or two parallel lines. Therefore a unique solution is impossible for every $`a`$.

<sub>Explanation: whatever a is, both equations only talk about x + y, so the lines always have the same slope. Lines with the same slope never cross in exactly one point.</sub>

### Final Answer

| Value of $`a`$ | Type | Solutions |
|---|---|---|
| $`a=2`$ | infinitely many | $`x=2-s,\ y=s,\ s\in\mathbb R`$ |
| $`a\neq2`$ | no solution | – |
| any $`a`$ | exactly one solution | **never occurs** ($`\det A=0`$ for all $`a`$) |

## 4. Verification and Consistency Checks

- **$`a=2`$, $`s=0.5`$:** $`(x,y)=(1.5,0.5)`$: $`1.5+0.5=2`$ ✔, $`2\cdot1.5+2\cdot0.5=4`$ ✔.
- **$`a=1`$:** the equations $`x+y=2`$ and $`x+y=4`$ obviously contradict each other ✔.
- **$`a=0`$:** the second equation becomes $`0=4`$, impossible ✔.
