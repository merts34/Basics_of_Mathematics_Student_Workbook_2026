# Exercise 15. Associativity of Multiplication and Different Calculation Paths

## 1. Problem Statement

Given

```math
A=\begin{pmatrix}1&2&0\\0&1&1\end{pmatrix},\quad
B=\begin{pmatrix}1&0\\2&1\\-1&3\end{pmatrix},\quad
C=\begin{pmatrix}2&1\\0&-1\end{pmatrix}.
```

Compute $`(AB)C`$ and $`A(BC)`$. Compare the results and the number of intermediate operations. Explain what associativity of matrix multiplication means in this example.

**What we are looking for:** the product $`ABC`$ computed in two orders, a count of the arithmetic operations in each order, and an explanation of associativity.

## 2. Theoretical Background and Concepts

- **Sizes:** $`A`$ is $`2\times3`$, $`B`$ is $`3\times2`$, $`C`$ is $`2\times2`$. Then $`AB`$ is $`2\times2`$, $`BC`$ is $`3\times2`$, and $`ABC`$ is $`2\times2`$.
- **Associativity:** for all matrices of compatible sizes,
  $`\displaystyle (AB)C=A(BC).`$
  So the product $`ABC`$ has one well-defined value, and brackets are not needed. (The order of the matrices must not change — only the grouping.)
- **Cost of a product:** multiplying an $`m\times n`$ matrix by an $`n\times p`$ matrix needs $`m\cdot p`$ entries, each computed with $`n`$ multiplications and $`n-1`$ additions, i.e. $`mnp`$ multiplications and $`mp(n-1)`$ additions in total.

## 3. Detailed Step-by-Step Solution

### Step 1 – Path 1: first $`AB`$

```math
AB=\begin{pmatrix}1&2&0\\0&1&1\end{pmatrix}\begin{pmatrix}1&0\\2&1\\-1&3\end{pmatrix}
=\begin{pmatrix}1+4+0 & 0+2+0\\ 0+2-1 & 0+1+3\end{pmatrix}
=\begin{pmatrix}5&2\\1&4\end{pmatrix}.
```

<sub>Explanation: A is 2 by 3 and B is 3 by 2, so the product is 2 by 2. For example, the top-left entry is 1·1 + 2·2 + 0·(−1) = 5.</sub>

### Step 2 – Path 1: then $`(AB)C`$

```math
(AB)C=\begin{pmatrix}5&2\\1&4\end{pmatrix}\begin{pmatrix}2&1\\0&-1\end{pmatrix}
=\begin{pmatrix}10+0 & 5-2\\ 2+0 & 1-4\end{pmatrix}
=\begin{pmatrix}10&3\\2&-3\end{pmatrix}.
```

<sub>Explanation: now I multiply the small 2 by 2 result by C. The top-right entry is 5·1 + 2·(−1) = 3.</sub>

### Step 3 – Path 2: first $`BC`$

```math
BC=\begin{pmatrix}1&0\\2&1\\-1&3\end{pmatrix}\begin{pmatrix}2&1\\0&-1\end{pmatrix}
=\begin{pmatrix}2+0 & 1+0\\ 4+0 & 2-1\\ -2+0 & -1-3\end{pmatrix}
=\begin{pmatrix}2&1\\4&1\\-2&-4\end{pmatrix}.
```

<sub>Explanation: B is 3 by 2 and C is 2 by 2, so BC is 3 by 2. The bottom-right entry is (−1)·1 + 3·(−1) = −4.</sub>

### Step 4 – Path 2: then $`A(BC)`$

```math
A(BC)=\begin{pmatrix}1&2&0\\0&1&1\end{pmatrix}\begin{pmatrix}2&1\\4&1\\-2&-4\end{pmatrix}
=\begin{pmatrix}2+8+0 & 1+2+0\\ 0+4-2 & 0+1-4\end{pmatrix}
=\begin{pmatrix}10&3\\2&-3\end{pmatrix}.
```

<sub>Explanation: I multiply A by the 3 by 2 matrix from Step 3 and get exactly the same 2 by 2 matrix as in Path 1.</sub>

### Step 5 – Comparing the results

```math
(AB)C=\begin{pmatrix}10&3\\2&-3\end{pmatrix}=A(BC).
```

<sub>Explanation: both groupings give the same matrix, which is what associativity promises.</sub>

### Step 6 – Comparing the number of operations

| Path | Product | Sizes | Multiplications | Additions |
|---|---|---|---|---|
| 1 | $`AB`$ | $`(2\times3)(3\times2)`$ | $`2\cdot3\cdot2=12`$ | $`4\cdot2=8`$ |
| 1 | $`(AB)C`$ | $`(2\times2)(2\times2)`$ | $`2\cdot2\cdot2=8`$ | $`4\cdot1=4`$ |
| | **Total path 1** | | **20** | **12** |
| 2 | $`BC`$ | $`(3\times2)(2\times2)`$ | $`3\cdot2\cdot2=12`$ | $`6\cdot1=6`$ |
| 2 | $`A(BC)`$ | $`(2\times3)(3\times2)`$ | $`2\cdot3\cdot2=12`$ | $`4\cdot2=8`$ |
| | **Total path 2** | | **24** | **14** |

Path 1 is cheaper (20 multiplications and 12 additions instead of 24 and 14), because its intermediate result $`AB`$ is a small $`2\times2`$ matrix, while path 2 produces a larger $`3\times2`$ intermediate matrix $`BC`$.

<sub>Explanation: the final answer is the same, but the amount of work is not. Multiplying A and B first makes a smaller matrix in the middle, so fewer calculations are needed afterwards.</sub>

### Step 7 – What associativity means here

Associativity says that we may **choose where to put the brackets** in $`ABC`$ without changing the result, as long as the order $`A,B,C`$ stays the same. In this example both groupings give the same $`2\times2`$ matrix, but they require different amounts of work. In practice (e.g. in computer programs with very large matrices) one chooses the grouping that needs the fewest operations.

Associativity also has a transformation meaning: applying $`C`$, then $`B`$, then $`A`$ to a vector is one composite transformation, no matter whether we first combine $`B`$ with $`C`$ or $`A`$ with $`B`$.

<sub>Explanation: associativity means the brackets can move but the order of the matrices cannot. Both ways describe the same combined transformation, so they must give the same result, and we can pick the faster way.</sub>

### Final Answer

```math
AB=\begin{pmatrix}5&2\\1&4\end{pmatrix},\quad
BC=\begin{pmatrix}2&1\\4&1\\-2&-4\end{pmatrix},\quad
(AB)C=A(BC)=\begin{pmatrix}10&3\\2&-3\end{pmatrix}.
```

Path $`(AB)C`$: 20 multiplications, 12 additions; path $`A(BC)`$: 24 multiplications, 14 additions. The results are equal (associativity), but the first path is cheaper.

## 4. Verification and Consistency Checks

- **Two independent paths, same result:** Steps 2 and 4 give the same matrix, which is itself a strong check of all intermediate calculations. ✔
- **Single entry computed directly:** $`(ABC)_{11}=\sum_{k,l}a_{1k}b_{kl}c_{l1}`$. Since $`c_{21}=0`$, only $`l=1`$ contributes: $`a_{11}b_{11}c_{11}+a_{12}b_{21}c_{11}+a_{13}b_{31}c_{11}=(1\cdot1+2\cdot2+0\cdot(-1))\cdot2=10`$. ✔
- **Determinant check:** $`\det(AB)=5\cdot4-2\cdot1=18`$, $`\det C=-2`$, so $`\det((AB)C)=18\cdot(-2)=-36`$. Directly: $`10\cdot(-3)-3\cdot2=-36`$. ✔
- **Size checks:** $`(2\times3)(3\times2)(2\times2)\to2\times2`$ in both groupings. ✔
