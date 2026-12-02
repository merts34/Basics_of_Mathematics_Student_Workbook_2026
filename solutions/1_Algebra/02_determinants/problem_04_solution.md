# Exercise 4. Triangular Matrix

## 1. Problem Statement

Without expanding the determinant, compute

```math
\det\begin{pmatrix}2&4&1\\0&-3&5\\0&0&7\end{pmatrix}.
```

State the rule for an arbitrary triangular matrix and explain it using this example.

**What we are looking for:** the determinant obtained directly from the structure of the matrix, and the general rule behind it.

## 2. Theoretical Background and Concepts

- A matrix is **upper triangular** if all entries below the main diagonal are zero, and **lower triangular** if all entries above the main diagonal are zero.
- **Rule:** the determinant of any triangular (upper or lower) matrix equals the **product of its diagonal entries**:
  $`\displaystyle \det T=t_{11}\,t_{22}\cdots t_{nn}.`$

## 3. Detailed Step-by-Step Solution

### Step 1 – Recognizing the structure

All entries below the main diagonal ($`a_{21},a_{31},a_{32}`$) are $`0`$, so the matrix is upper triangular with diagonal entries $`2,\,-3,\,7`$.

<sub>Explanation: below the diagonal there are only zeros, so I can use the special rule for triangular matrices.</sub>

### Step 2 – Applying the rule

```math
\det\begin{pmatrix}2&4&1\\0&-3&5\\0&0&7\end{pmatrix}=2\cdot(-3)\cdot7=-42.
```

<sub>Explanation: I simply multiply the three numbers on the diagonal; the numbers above the diagonal (4, 1, 5) do not matter.</sub>

### Step 3 – Explaining why the rule works (using this example)

Expand along the **first column**. It has only one nonzero entry, $`2`$, so

```math
\det=2\cdot\det\begin{pmatrix}-3&5\\0&7\end{pmatrix}.
```

The remaining $`2\times2`$ matrix is again triangular, and its determinant is $`(-3)\cdot7-5\cdot0=-21`$. Hence $`\det=2\cdot(-21)=-42`$.

In general, each expansion along the first column picks out only the diagonal entry (all others in that column are zero) and leaves a smaller triangular matrix. Repeating this until the end leaves exactly the product of the diagonal entries.

From the Sarrus/permutation point of view: every product in the determinant takes one entry from each row and each column. In a triangular matrix every such product except the diagonal one contains at least one zero from below the diagonal, so only $`t_{11}t_{22}\cdots t_{nn}`$ survives.

<sub>Explanation: when I expand along the first column, only the top number survives, because everything below it is zero. Doing this again and again leaves just the diagonal numbers multiplied together.</sub>

### Final Answer

```math
\det\begin{pmatrix}2&4&1\\0&-3&5\\0&0&7\end{pmatrix}=-42.
```

Rule: the determinant of a triangular matrix is the product of its diagonal entries.

## 4. Verification and Consistency Checks

- **Sarrus check:** downward products $`2\cdot(-3)\cdot7=-42`$, $`4\cdot5\cdot0=0`$, $`1\cdot0\cdot0=0`$; upward products $`1\cdot(-3)\cdot0=0`$, $`2\cdot5\cdot0=0`$, $`4\cdot0\cdot7=0`$. So $`\det=-42-0=-42`$. ✔
- **Consequence:** a triangular matrix is invertible exactly when none of its diagonal entries is zero. Here all are nonzero, so the matrix is invertible. ✔
