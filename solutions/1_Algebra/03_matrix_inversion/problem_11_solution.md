# Exercise 11. Parameter and Invertibility

## 1. Problem Statement

For

```math
A(t)=\begin{pmatrix}1&t\\t&1\end{pmatrix}
```

find all $`t`$ for which the matrix is invertible, and then give a formula for $`A(t)^{-1}`$. Explain what happens to this formula at the excluded values.

**What we are looking for:** the set of $`t`$ for which $`A(t)`$ is invertible, the general inverse formula, and its behaviour at the excluded values.

## 2. Theoretical Background and Concepts

- $`A(t)`$ is invertible $`\iff\det A(t)\neq0`$.
- $`2\times2`$ inverse formula: $`\begin{pmatrix}a&b\\c&d\end{pmatrix}^{-1}=\dfrac{1}{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Determinant

```math
\det A(t)=1\cdot1-t\cdot t=1-t^2=(1-t)(1+t).
```

<sub>Explanation: I use the 2 by 2 rule and factor the result as a difference of squares.</sub>

### Step 2 – When is it invertible?

```math
1-t^2\neq0\iff t\neq1\ \text{ and }\ t\neq-1.
```

So $`A(t)`$ is invertible for all $`t\in\mathbb R\setminus\{-1,1\}`$.

<sub>Explanation: the determinant is zero only for t = 1 and t = −1, so these two values are excluded; for every other t the matrix has an inverse.</sub>

### Step 3 – Inverse formula

```math
A(t)^{-1}=\frac{1}{1-t^2}\begin{pmatrix}1&-t\\-t&1\end{pmatrix},\qquad t\neq\pm1.
```

<sub>Explanation: the diagonal entries are both 1, so swapping them changes nothing; the off-diagonal t's get a minus sign, and everything is divided by the determinant 1 − t².</sub>

### Step 4 – What happens at $`t=\pm1`$

- The factor $`\frac{1}{1-t^2}`$ requires **division by zero**, so the formula has no meaning; as $`t`$ approaches $`\pm1`$ the entries of $`A(t)^{-1}`$ grow without bound.
- The matrices themselves become singular:
  $`\displaystyle A(1)=\begin{pmatrix}1&1\\1&1\end{pmatrix}\ (\text{two equal rows}),\qquad A(-1)=\begin{pmatrix}1&-1\\-1&1\end{pmatrix}\ (R_2=-R_1).`$
  Their rows are dependent, so there is no inverse at all — not just a failure of the formula.

<sub>Explanation: at t = 1 or t = −1 the formula would divide by zero. This matches the fact that the two rows become equal or opposite, so the matrix flattens the plane onto a line and cannot be undone.</sub>

### Final Answer

$`A(t)`$ is invertible exactly for $`t\neq\pm1`$, and then

```math
A(t)^{-1}=\frac{1}{1-t^2}\begin{pmatrix}1&-t\\-t&1\end{pmatrix}.
```

At $`t=\pm1`$ the formula breaks down (division by zero) because $`A(\pm1)`$ has dependent rows and is not invertible.

## 4. Verification and Consistency Checks

- **General check:**
  $`\displaystyle A(t)\cdot\frac{1}{1-t^2}\begin{pmatrix}1&-t\\-t&1\end{pmatrix}=\frac{1}{1-t^2}\begin{pmatrix}1-t^2 & -t+t\\ t-t & -t^2+1\end{pmatrix}=I. \ ✔`$
- **Numerical example $`t=2`$:** $`A(2)=\begin{pmatrix}1&2\\2&1\end{pmatrix}`$, formula gives $`-\frac13\begin{pmatrix}1&-2\\-2&1\end{pmatrix}`$, and
  $`\begin{pmatrix}1&2\\2&1\end{pmatrix}\begin{pmatrix}-\frac13&\frac23\\\frac23&-\frac13\end{pmatrix}=\begin{pmatrix}1&0\\0&1\end{pmatrix}`$. ✔
- **Special case $`t=0`$:** $`A(0)=I`$ and the formula gives $`I^{-1}=I`$. ✔
