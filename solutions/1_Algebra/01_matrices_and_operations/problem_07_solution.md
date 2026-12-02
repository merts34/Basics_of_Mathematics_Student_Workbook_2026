# Exercise 7. Identity Matrix, Zero Matrix, and Powers

## 1. Problem Statement

For

```math
A=\begin{pmatrix}2&1\\0&2\end{pmatrix}
```

compute

```math
AI,\qquad IA,\qquad A+0,\qquad A^2,\qquad A^3.
```

Explain the roles of the matrices $`I`$ and $`0`$, and describe the pattern you observe in successive powers of $`A`$.

**What we are looking for:** five matrices, the meaning of $`I`$ and $`0`$, and a general pattern for $`A^n`$.

## 2. Theoretical Background and Concepts

- The **identity matrix** $`I=\begin{pmatrix}1&0\\0&1\end{pmatrix}`$ is the neutral element of multiplication: $`AI=IA=A`$ for every $`2\times2`$ matrix $`A`$ (like the number 1).
- The **zero matrix** $`0=\begin{pmatrix}0&0\\0&0\end{pmatrix}`$ is the neutral element of addition: $`A+0=A`$ (like the number 0).
- **Powers:** $`A^2=AA`$, $`A^3=A^2A`$, and so on. Powers are only defined for square matrices.

## 3. Detailed Step-by-Step Solution

### Step 1 – $`AI`$ and $`IA`$

```math
AI=\begin{pmatrix}2&1\\0&2\end{pmatrix}\begin{pmatrix}1&0\\0&1\end{pmatrix}
=\begin{pmatrix}2\cdot1+1\cdot0 & 2\cdot0+1\cdot1\\ 0\cdot1+2\cdot0 & 0\cdot0+2\cdot1\end{pmatrix}
=\begin{pmatrix}2&1\\0&2\end{pmatrix}=A,
```

```math
IA=\begin{pmatrix}1&0\\0&1\end{pmatrix}\begin{pmatrix}2&1\\0&2\end{pmatrix}
=\begin{pmatrix}2&1\\0&2\end{pmatrix}=A.
```

<sub>Explanation: multiplying by I keeps every row and every column unchanged, because I has ones only on the diagonal. So I behaves like the number 1.</sub>

### Step 2 – $`A+0`$

```math
A+0=\begin{pmatrix}2+0&1+0\\0+0&2+0\end{pmatrix}=\begin{pmatrix}2&1\\0&2\end{pmatrix}=A.
```

<sub>Explanation: adding zero to each entry changes nothing, so the zero matrix behaves like the number 0 in addition.</sub>

### Step 3 – $`A^2`$

```math
A^2=\begin{pmatrix}2&1\\0&2\end{pmatrix}\begin{pmatrix}2&1\\0&2\end{pmatrix}
=\begin{pmatrix}4+0 & 2+2\\ 0+0 & 0+4\end{pmatrix}
=\begin{pmatrix}4&4\\0&4\end{pmatrix}.
```

<sub>Explanation: I multiply A by itself with the row-by-column rule. The top-right entry is 2·1 + 1·2 = 4.</sub>

### Step 4 – $`A^3`$

```math
A^3=A^2A=\begin{pmatrix}4&4\\0&4\end{pmatrix}\begin{pmatrix}2&1\\0&2\end{pmatrix}
=\begin{pmatrix}8+0 & 4+8\\ 0+0 & 0+8\end{pmatrix}
=\begin{pmatrix}8&12\\0&8\end{pmatrix}.
```

<sub>Explanation: I reuse A² from the previous step and multiply by A once more. The top-right entry is 4·1 + 4·2 = 12.</sub>

### Step 5 – The pattern in the powers

| $`n`$ | $`A^n`$ | diagonal | top-right |
|---|---|---|---|
| 1 | $`\begin{pmatrix}2&1\\0&2\end{pmatrix}`$ | $`2=2^1`$ | $`1=1\cdot2^0`$ |
| 2 | $`\begin{pmatrix}4&4\\0&4\end{pmatrix}`$ | $`4=2^2`$ | $`4=2\cdot2^1`$ |
| 3 | $`\begin{pmatrix}8&12\\0&8\end{pmatrix}`$ | $`8=2^3`$ | $`12=3\cdot2^2`$ |

Observed pattern:

- the matrix stays **upper triangular** (the bottom-left entry is always 0),
- the diagonal entries are powers of 2: $`2^n`$,
- the top-right entry is $`n\cdot2^{n-1}`$.

Conjecture:

```math
A^n=\begin{pmatrix}2^n & n\,2^{n-1}\\ 0 & 2^n\end{pmatrix}.
```

**Why it works (induction step):** if the formula holds for $`n`$, then

```math
A^{n+1}=A^nA=\begin{pmatrix}2^n & n2^{n-1}\\0&2^n\end{pmatrix}\begin{pmatrix}2&1\\0&2\end{pmatrix}
=\begin{pmatrix}2^{n+1} & 2^n+n2^n\\ 0 & 2^{n+1}\end{pmatrix}
=\begin{pmatrix}2^{n+1} & (n+1)2^{n}\\ 0 & 2^{n+1}\end{pmatrix},
```

which is exactly the formula for $`n+1`$.

<sub>Explanation: the diagonal simply doubles each time, and the top-right entry grows like n times a power of 2. Multiplying the general formula by A once more gives the same formula with n+1, so the pattern continues forever.</sub>

### Final Answer

```math
AI=IA=A,\quad A+0=A,\quad
A^2=\begin{pmatrix}4&4\\0&4\end{pmatrix},\quad
A^3=\begin{pmatrix}8&12\\0&8\end{pmatrix}.
```

$`I`$ is the neutral element of multiplication, $`0`$ is the neutral element of addition, and in general $`A^n=\begin{pmatrix}2^n&n2^{n-1}\\0&2^n\end{pmatrix}`$.

## 4. Verification and Consistency Checks

- **Formula vs. computed powers:** for $`n=2`$: $`\begin{pmatrix}4&2\cdot2\\0&4\end{pmatrix}=\begin{pmatrix}4&4\\0&4\end{pmatrix}`$ ✔; for $`n=3`$: $`\begin{pmatrix}8&3\cdot4\\0&8\end{pmatrix}=\begin{pmatrix}8&12\\0&8\end{pmatrix}`$ ✔.
- **Alternative order:** $`A^3`$ can also be computed as $`AA^2=\begin{pmatrix}2&1\\0&2\end{pmatrix}\begin{pmatrix}4&4\\0&4\end{pmatrix}=\begin{pmatrix}8&8+4\\0&8\end{pmatrix}=\begin{pmatrix}8&12\\0&8\end{pmatrix}`$, the same result. ✔
- **Determinant:** $`\det A=4`$, so $`\det A^3`$ must be $`4^3=64`$; indeed $`8\cdot8-12\cdot0=64`$. ✔
