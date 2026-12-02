# Exercise 2. Addition and Scalar Multiplication

## 1. Problem Statement

For

```math
A=\begin{pmatrix}1&2\\-1&3\end{pmatrix},\qquad
B=\begin{pmatrix}4&-2\\0&5\end{pmatrix}
```

compute

```math
A+B,\qquad A-B,\qquad 3A-2B.
```

Explain why matrix addition is possible only for matrices of the same size.

**What we are looking for:** three new $`2\times2`$ matrices and a short explanation of the size condition for addition.

## 2. Theoretical Background and Concepts

- **Matrix addition/subtraction** is done entry by entry: if $`A=(a_{ij})`$ and $`B=(b_{ij})`$ have the same size, then
  $`\displaystyle (A\pm B)_{ij}=a_{ij}\pm b_{ij}.`$
- **Scalar multiplication** multiplies every entry by the same number $`k`$:
  $`\displaystyle (kA)_{ij}=k\,a_{ij}.`$
- An expression like $`3A-2B`$ is a **linear combination** of matrices: first we multiply each matrix by its scalar, then we subtract entry by entry.

## 3. Detailed Step-by-Step Solution

### Step 1 – Computing $`A+B`$

```math
A+B=\begin{pmatrix}1+4&2+(-2)\\-1+0&3+5\end{pmatrix}
=\begin{pmatrix}5&0\\-1&8\end{pmatrix}.
```

<sub>Explanation: I add the numbers that stand in the same position. For example, the top-left entries are 1 and 4, so the top-left entry of the sum is 5.</sub>

### Step 2 – Computing $`A-B`$

```math
A-B=\begin{pmatrix}1-4&2-(-2)\\-1-0&3-5\end{pmatrix}
=\begin{pmatrix}-3&4\\-1&-2\end{pmatrix}.
```

<sub>Explanation: subtraction also works position by position. I have to be careful with signs: 2 minus (−2) becomes 2 + 2 = 4.</sub>

### Step 3 – Computing $`3A`$ and $`2B`$

```math
3A=\begin{pmatrix}3&6\\-3&9\end{pmatrix},\qquad
2B=\begin{pmatrix}8&-4\\0&10\end{pmatrix}.
```

<sub>Explanation: multiplying a matrix by a number means multiplying every single entry by that number.</sub>

### Step 4 – Computing $`3A-2B`$

```math
3A-2B=\begin{pmatrix}3-8&6-(-4)\\-3-0&9-10\end{pmatrix}
=\begin{pmatrix}-5&10\\-3&-1\end{pmatrix}.
```

<sub>Explanation: now I just subtract the two matrices from Step 3 entry by entry, again watching the sign in 6 − (−4) = 10.</sub>

### Step 5 – Why addition needs matrices of the same size

Addition is defined by the rule $`(A+B)_{ij}=a_{ij}+b_{ij}`$. For this rule to make sense, **every position $`(i,j)`$ in $`A`$ must have a matching position $`(i,j)`$ in $`B`$**. If, for example, $`A`$ were $`2\times2`$ and $`B`$ were $`2\times3`$, then $`B`$ would have entries $`b_{13}`$ and $`b_{23}`$ with no partner in $`A`$, so the sum would not be defined. Therefore the matrices must have the same number of rows and the same number of columns.

<sub>Explanation: adding matrices means pairing up numbers in the same place. If the shapes are different, some numbers have no partner, so the operation simply cannot be performed.</sub>

### Final Answer

```math
A+B=\begin{pmatrix}5&0\\-1&8\end{pmatrix},\quad
A-B=\begin{pmatrix}-3&4\\-1&-2\end{pmatrix},\quad
3A-2B=\begin{pmatrix}-5&10\\-3&-1\end{pmatrix}.
```

Matrix addition requires equal sizes because it is performed entry by entry, so each entry needs a partner in the same position.

## 4. Verification and Consistency Checks

- **Check $`(A+B)-B=A`$:**
  $`\displaystyle \begin{pmatrix}5&0\\-1&8\end{pmatrix}-\begin{pmatrix}4&-2\\0&5\end{pmatrix}=\begin{pmatrix}1&2\\-1&3\end{pmatrix}=A. \ ✔`$
- **Check $`3A-2B`$ in a different way:** since $`3A-2B = 3(A-B)+B`$, we can reuse the result of Step 2:
  $`\displaystyle 3\begin{pmatrix}-3&4\\-1&-2\end{pmatrix}+\begin{pmatrix}4&-2\\0&5\end{pmatrix} =\begin{pmatrix}-9+4&12-2\\-3+0&-6+5\end{pmatrix}=\begin{pmatrix}-5&10\\-3&-1\end{pmatrix}. \ ✔`$
- **Size check:** all results are $`2\times2`$, the same size as $`A`$ and $`B`$, as expected for addition and scalar multiplication. ✔
