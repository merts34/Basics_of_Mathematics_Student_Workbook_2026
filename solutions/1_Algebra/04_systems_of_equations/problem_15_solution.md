# Exercise 15. Classifying Three Systems

## 1. Problem Statement

For each of the following systems, perform only as much elimination as necessary to recognize its type:

1. $`\begin{cases}x+y=2,\\x-y=0,\end{cases}`$
2. $`\begin{cases}x+y=2,\\2x+2y=4,\end{cases}`$
3. $`\begin{cases}x+y=2,\\2x+2y=5.\end{cases}`$

For each, justify the classification: one solution, infinitely many solutions, or no solution.

**What we are looking for:** the type of each system, recognized from the form after a single elimination step.

## 2. Theoretical Background and Concepts

After elimination, look at the last row of the augmented matrix:

| Last row after elimination | Type |
|---|---|
| $`[0\ \ c\mid d]`$ with $`c\neq0`$ (a pivot for every variable) | exactly one solution |
| $`[0\ \ 0\mid 0]`$ (a free variable, no contradiction) | infinitely many solutions |
| $`[0\ \ 0\mid d]`$ with $`d\neq0`$ | no solution |

## 3. Detailed Step-by-Step Solution

### System 1 – $`R_2\leftarrow R_2-R_1`$

```math
\left[\begin{array}{cc|c}1&1&2\\1&-1&0\end{array}\right]\longrightarrow\left[\begin{array}{cc|c}1&1&2\\0&-2&-2\end{array}\right]
```

Both columns have a pivot ($`1`$ and $`-2`$) and there is no contradiction → **exactly one solution**. (Completing it: $`y=1`$, $`x=1`$.)

<sub>Explanation: after one subtraction both x and y have a pivot, so each is determined uniquely; the two lines cross at one point.</sub>

### System 2 – $`R_2\leftarrow R_2-2R_1`$

```math
\left[\begin{array}{cc|c}1&1&2\\2&2&4\end{array}\right]\longrightarrow\left[\begin{array}{cc|c}1&1&2\\0&0&0\end{array}\right]
```

The last row is $`0=0`$; only one real equation for two unknowns → $`y`$ is free → **infinitely many solutions**: $`x=2-s,\ y=s`$, $`s\in\mathbb R`$.

<sub>Explanation: the second equation is just the first one doubled, so it disappears completely. One equation with two unknowns has infinitely many solutions: the two lines are the same line.</sub>

### System 3 – $`R_2\leftarrow R_2-2R_1`$

```math
\left[\begin{array}{cc|c}1&1&2\\2&2&5\end{array}\right]\longrightarrow\left[\begin{array}{cc|c}1&1&2\\0&0&1\end{array}\right]
```

The last row means $`0=1`$, a contradiction → **no solution**.

<sub>Explanation: the left side is doubled but the right side is not (5 instead of 4), so I get 0 = 1, which is impossible. The two lines are parallel and never meet.</sub>

### Final Answer

| System | After one elimination step | Type | Geometric picture |
|---|---|---|---|
| 1 | pivots in both columns | exactly one solution, $`(1,1)`$ | two intersecting lines |
| 2 | row $`[0\ 0\mid 0]`$ | infinitely many solutions | the same line twice |
| 3 | row $`[0\ 0\mid 1]`$ | no solution | two parallel, distinct lines |

## 4. Verification and Consistency Checks

- **System 1:** $`(1,1)`$: $`1+1=2`$ ✔, $`1-1=0`$ ✔.
- **System 2:** e.g. $`s=5`$: $`(x,y)=(-3,5)`$: $`-3+5=2`$ ✔, $`-6+10=4`$ ✔.
- **System 3:** any point with $`x+y=2`$ gives $`2x+2y=4\neq5`$, so no point works. ✔
- **Determinant check:** system 1 has $`\det=-1-1=-2\neq0`$ (unique solution), while systems 2 and 3 share the matrix $`\begin{pmatrix}1&1\\2&2\end{pmatrix}`$ with $`\det=0`$ — the right-hand side then decides between infinitely many solutions (system 2) and none (system 3). ✔
