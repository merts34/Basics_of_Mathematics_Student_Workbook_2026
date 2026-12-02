# Exercise 11. A Parameter in a System of Three Equations

## 1. Problem Statement

Analyze the number of solutions depending on $`t`$:

```math
\begin{cases}x+y+z=1,\\x+ty+z=2,\\x+y+tz=3.\end{cases}
```

Use elimination and separately analyze the parameter values for which a standard calculation step ceases to be valid.

**What we are looking for:** for every real $`t`$, the number of solutions (and the solution when it is unique), with special attention to values of $`t`$ where dividing by a pivot is not allowed.

## 2. Theoretical Background and Concepts

- Elimination with a parameter works as usual, but whenever we **divide by an expression containing $`t`$**, we must assume that this expression is nonzero. The values where it is zero must be analyzed **separately**.
- A row $`[0\ 0\ 0\mid c]`$ with $`c\neq0`$ → no solution; all variables with pivots and consistency → unique solution.

## 3. Detailed Step-by-Step Solution

### Step 1 – Augmented matrix

```math
\left[\begin{array}{ccc|c}1&1&1&1\\1&t&1&2\\1&1&t&3\end{array}\right]
```

<sub>Explanation: I write the system with the parameter t inside the matrix.</sub>

### Step 2 – $`R_2\leftarrow R_2-R_1`$, $`R_3\leftarrow R_3-R_1`$

```math
\left[\begin{array}{ccc|c}1&1&1&1\\0&t-1&0&1\\0&0&t-1&2\end{array}\right]
```

<sub>Explanation: subtracting the first row from the others clears the first column. Conveniently, the result is already triangular: row 2 contains only y and row 3 contains only z.</sub>

### Step 3 – The step that may fail

The reduced equations are

```math
(t-1)\,y=1,\qquad (t-1)\,z=2.
```

To find $`y`$ and $`z`$ we would divide by $`t-1`$. This is **valid only if $`t\neq1`$**. So we analyze two cases.

<sub>Explanation: the normal next step is dividing by t − 1, but that is forbidden when t = 1, because then I would divide by zero. So t = 1 must be handled separately.</sub>

### Step 4 – Case $`t\neq1`$: exactly one solution

```math
y=\frac{1}{t-1},\qquad z=\frac{2}{t-1},\qquad x=1-y-z=1-\frac{3}{t-1}=\frac{t-4}{t-1}.
```

All three variables have pivots ($`1,\ t-1,\ t-1`$, all nonzero), so the solution is **unique**.

<sub>Explanation: when t is not 1, I can divide safely; y and z come directly, and x follows from the first equation.</sub>

### Step 5 – Case $`t=1`$: no solution

For $`t=1`$ the reduced matrix is

```math
\left[\begin{array}{ccc|c}1&1&1&1\\0&0&0&1\\0&0&0&2\end{array}\right],
```

whose rows 2 and 3 say $`0=1`$ and $`0=2`$ — contradictions. **No solution.**

Directly from the original system: for $`t=1`$ all three equations have the same left side $`x+y+z`$, but they require it to be $`1`$, $`2`$ and $`3`$ at the same time, which is impossible (three parallel planes).

<sub>Explanation: for t = 1 the three equations all say "x + y + z equals something", but with three different numbers, so they can't all be true.</sub>

### Final Answer

| $`t`$ | Number of solutions | Solution |
|---|---|---|
| $`t\neq1`$ | exactly one | $`x=\dfrac{t-4}{t-1},\ y=\dfrac{1}{t-1},\ z=\dfrac{2}{t-1}`$ |
| $`t=1`$ | none | – |

The case "infinitely many solutions" does not occur for any $`t`$.

## 4. Verification and Consistency Checks

- **General substitution ($`t\neq1`$):**
  - $`x+y+z=\frac{t-4+1+2}{t-1}=\frac{t-1}{t-1}=1`$ ✔
  - $`x+ty+z=\frac{t-4+t+2}{t-1}=\frac{2t-2}{t-1}=2`$ ✔
  - $`x+y+tz=\frac{t-4+1+2t}{t-1}=\frac{3t-3}{t-1}=3`$ ✔
- **Concrete value $`t=2`$:** $`(x,y,z)=(-2,1,2)`$: $`-2+1+2=1`$ ✔, $`-2+2+2=2`$ ✔, $`-2+1+4=3`$ ✔.
- **Determinant:** $`\det A=(t-1)^2`$ (product of the pivots $`1,(t-1),(t-1)`$), which is zero only for $`t=1`$ — consistent with the case split. ✔
