# Exercise 4. Infinitely Many Solutions

## 1. Problem Statement

Solve

```math
\begin{cases}x+y+z=2,\\2x+2y+2z=4,\\x-y+z=0.\end{cases}
```

Give the solution in parametric form, identify a free variable, and for one chosen parameter value check that the resulting point really satisfies the system.

**What we are looking for:** all solutions written with a parameter, the free variable, and a check with one concrete point.

## 2. Theoretical Background and Concepts

- After elimination, variables in columns **with a pivot** are **basic variables**; variables in columns **without a pivot** are **free variables** and can take any value (a parameter).
- If the system is consistent and has at least one free variable, it has **infinitely many** solutions.
- A row $`[0\ 0\ 0\mid 0]`$ means $`0=0`$: that equation gave no new information.

## 3. Detailed Step-by-Step Solution

### Step 1 – Augmented matrix

```math
\left[\begin{array}{ccc|c}1&1&1&2\\2&2&2&4\\1&-1&1&0\end{array}\right]
```

<sub>Explanation: I write the three equations as rows of the augmented matrix.</sub>

### Step 2 – $`R_2\leftarrow R_2-2R_1`$ and $`R_3\leftarrow R_3-R_1`$

```math
\left[\begin{array}{ccc|c}1&1&1&2\\0&0&0&0\\0&-2&0&-2\end{array}\right]
```

<sub>Explanation: the second equation is exactly twice the first, so it becomes a row of zeros (0 = 0). For row 3: (1, −1, 1 | 0) − (1, 1, 1 | 2) = (0, −2, 0 | −2).</sub>

### Step 3 – Swap $`R_2\leftrightarrow R_3`$ (echelon form)

```math
\left[\begin{array}{ccc|c}1&1&1&2\\0&-2&0&-2\\0&0&0&0\end{array}\right]
```

<sub>Explanation: I move the zero row to the bottom. Now there are pivots in columns 1 and 2, but no pivot in column 3.</sub>

### Step 4 – Identifying the free variable

Pivots are in the columns of $`x`$ and $`y`$; the column of $`z`$ has no pivot. So **$`z`$ is a free variable**; let $`z=s`$, $`s\in\mathbb R`$.

<sub>Explanation: there are only two real equations for three unknowns, so one unknown can be chosen freely. It is z, because its column has no pivot.</sub>

### Step 5 – Back substitution

- Row 2: $`-2y=-2\Rightarrow y=1`$.
- Row 1: $`x+y+z=2\Rightarrow x=2-1-s=1-s`$.

```math
\begin{pmatrix}x\\y\\z\end{pmatrix}=\begin{pmatrix}1-s\\1\\s\end{pmatrix}=\begin{pmatrix}1\\1\\0\end{pmatrix}+s\begin{pmatrix}-1\\0\\1\end{pmatrix},\qquad s\in\mathbb R.
```

<sub>Explanation: y is always 1, and x depends on the chosen z. Writing it as a point plus s times a direction shows that the solutions form a line in space.</sub>

### Step 6 – Checking one parameter value: $`s=2`$

$`(x,y,z)=(1-2,\,1,\,2)=(-1,1,2)`$:

- $`x+y+z=-1+1+2=2`$ ✔
- $`2x+2y+2z=-2+2+4=4`$ ✔
- $`x-y+z=-1-1+2=0`$ ✔

<sub>Explanation: I pick s = 2, compute the point and substitute it into all three equations; all of them are true.</sub>

### Final Answer

The system has **infinitely many solutions**:

```math
x=1-s,\quad y=1,\quad z=s,\qquad s\in\mathbb R,
```

with $`z`$ as the free variable. Geometrically, the solution set is a line through $`(1,1,0)`$ with direction $`(-1,0,1)`$.

## 4. Verification and Consistency Checks

- **General check:** for any $`s`$: $`(1-s)+1+s=2`$ ✔, $`2(1-s)+2+2s=4`$ ✔, $`(1-s)-1+s=0`$ ✔.
- **Why infinitely many:** the second equation is $`2\times`$ the first, so effectively only **two** independent equations constrain **three** unknowns, leaving $`3-2=1`$ free parameter. ✔
