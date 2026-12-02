# Exercise 10. Inverse of a Diagonal Matrix

## 1. Problem Statement

Given

```math
D=\begin{pmatrix}2&0&0\\0&-3&0\\0&0&5\end{pmatrix},\qquad E=\begin{pmatrix}2&0&0\\0&0&0\\0&0&5\end{pmatrix}.
```

Without using Gauss–Jordan elimination, decide which matrix is invertible. For the invertible matrix, give the inverse and check the result by multiplication.

**What we are looking for:** a decision about invertibility based on the structure of the matrices, the inverse of the invertible one, and a check.

## 2. Theoretical Background and Concepts

- A **diagonal matrix** has nonzero entries only on the main diagonal. Its determinant is the product of the diagonal entries.
- A diagonal matrix is invertible **if and only if all diagonal entries are nonzero**, and then
  $`\displaystyle \mathrm{diag}(d_1,\dots,d_n)^{-1}=\mathrm{diag}\!\left(\frac{1}{d_1},\dots,\frac{1}{d_n}\right).`$
- Reason: multiplying diagonal matrices multiplies corresponding diagonal entries, so $`d_i\cdot\frac1{d_i}=1`$ on each place.

## 3. Detailed Step-by-Step Solution

### Step 1 – Matrix $`D`$

All diagonal entries $`2,-3,5`$ are nonzero, and $`\det D=2\cdot(-3)\cdot5=-30\neq0`$. So $`D`$ **is invertible**.

<sub>Explanation: D is diagonal and none of its diagonal numbers is zero, so its determinant is not zero and it has an inverse.</sub>

### Step 2 – Matrix $`E`$

The middle diagonal entry is $`0`$, so $`\det E=2\cdot0\cdot5=0`$. So $`E`$ is **not invertible**. Geometrically, $`E`$ sends every vector $`(x,y,z)`$ to $`(2x,0,5z)`$: it destroys the $`y`$-coordinate completely, and this information cannot be recovered. For example $`E(0,1,0)^T=(0,0,0)^T`$.

<sub>Explanation: E has a zero on the diagonal, which wipes out the second coordinate of every vector. You can't undo that, because you don't know what the second coordinate was.</sub>

### Step 3 – Inverse of $`D`$

```math
D^{-1}=\begin{pmatrix}\frac12&0&0\\0&-\frac13&0\\0&0&\frac15\end{pmatrix}.
```

<sub>Explanation: for a diagonal matrix I just replace each diagonal number by its reciprocal; the minus sign of −3 stays.</sub>

### Final Answer

- $`D`$ is invertible, $`D^{-1}=\mathrm{diag}\!\left(\tfrac12,\ -\tfrac13,\ \tfrac15\right)`$.
- $`E`$ is not invertible, because it has a $`0`$ on the diagonal ($`\det E=0`$).

## 4. Verification and Consistency Checks

**Multiplication check:**

```math
DD^{-1}=\begin{pmatrix}2\cdot\frac12&0&0\\0&(-3)\cdot(-\frac13)&0\\0&0&5\cdot\frac15\end{pmatrix}=\begin{pmatrix}1&0&0\\0&1&0\\0&0&1\end{pmatrix}=I. \ ✔
```

Similarly $`D^{-1}D=I`$, since diagonal matrices commute.

**Why no inverse for $`E`$ can exist:** for any matrix $`F`$, the product $`EF`$ has second row $`=`$ (second row of $`E`$)$`\cdot F=(0,0,0)\cdot F=(0,0,0)`$, so $`EF`$ can never equal $`I`$, whose second row is $`(0,1,0)`$. ✔
