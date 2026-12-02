# Exercise 7. Choosing a Method Deliberately

## 1. Problem Statement

Do not solve all of the following systems completely. For each situation, choose the method that best uses its structure and justify your choice:

1. one system with a triangular coefficient matrix
   $`\displaystyle \begin{cases}2x-y=3,\\4y=8;\end{cases}`$
2. three systems $`Ax=b_i`$ with the same invertible matrix $`A`$, when $`A^{-1}`$ is already known;
3. one $`3\times3`$ system for which the inverse matrix is not given and the goal is only to find one solution vector.

For case 1, carry out the chosen method completely. For cases 2 and 3, describe the plan and indicate which part of the computation would be reusable or unnecessary. Do not judge a method by its name alone — refer to the number of right-hand sides and the structure of the matrix.

**What we are looking for:** a justified choice of method for each case, a full solution of case 1, and a plan for cases 2 and 3.

## 2. Theoretical Background and Concepts

Available methods and their costs:

- **Back substitution:** for a triangular matrix, solve the last equation first and substitute upward — no elimination needed.
- **Multiplication by a known inverse:** $`x=A^{-1}b`$ costs only one matrix–vector product per right-hand side.
- **Gaussian elimination:** reduces $`[A\mid b]`$ to echelon form, then back substitution. For one right-hand side it is cheaper than computing $`A^{-1}`$ (computing $`A^{-1}`$ by Gauss–Jordan is like solving $`n`$ systems at once).

## 3. Detailed Step-by-Step Solution

### Case 1 – Triangular system: back substitution

**Choice:** the coefficient matrix $`\begin{pmatrix}2&-1\\0&4\end{pmatrix}`$ is already upper triangular, so elimination is already "done". We use **back substitution** directly. Computing an inverse would be unnecessary work.

```math
4y=8\ \Rightarrow\ y=2,\qquad 2x-y=3\ \Rightarrow\ 2x=3+2=5\ \Rightarrow\ x=\frac52.
```

<sub>Explanation: the second equation contains only y, so I solve it immediately, then put y into the first equation. The triangular shape means no elimination is needed.</sub>

**Result:** $`x=\frac52,\ y=2`$.

### Case 2 – Three right-hand sides, $`A^{-1}`$ known: multiply by the inverse

**Choice:** since $`A^{-1}`$ is **already given**, each solution is simply

```math
x_i=A^{-1}b_i,\qquad i=1,2,3.
```

**Plan:** perform three matrix–vector products. The **reusable** part is $`A^{-1}`$ itself — it is the same for all three systems, and the expensive work of finding it has already been done. Doing Gaussian elimination three times would repeat the same row operations on $`A`$ three times, which is **unnecessary**. (Equivalently, one could put all three vectors into one matrix $`B=[b_1\ b_2\ b_3]`$ and compute $`X=A^{-1}B`$ in a single product.)

<sub>Explanation: the hard part, finding the inverse, is already done and works for every right-hand side, so each solution is just one multiplication.</sub>

### Case 3 – One $`3\times3`$ system, no inverse given: Gaussian elimination

**Choice:** **Gaussian elimination** on $`[A\mid b]`$ followed by back substitution.

**Plan:** reduce the $`3\times4`$ augmented matrix to echelon form, then solve from the bottom up. Computing $`A^{-1}`$ first would be **unnecessary**: Gauss–Jordan for the inverse works on $`[A\mid I]`$ with three right-hand-side columns instead of one, and afterwards we would still need the product $`A^{-1}b`$. Since there is only **one** right-hand side and only **one** solution vector is needed, the inverse would never be reused. Elimination also detects automatically if the system has no solution or infinitely many.

<sub>Explanation: with only one right-hand side, finding the whole inverse is like solving three systems to answer one question. Elimination solves just the one system we need.</sub>

### Final Answer

| Case | Method | Reason |
|---|---|---|
| 1 | back substitution: $`x=\tfrac52,\ y=2`$ | the matrix is already triangular |
| 2 | $`x_i=A^{-1}b_i`$ (three matrix–vector products) | $`A^{-1}`$ is known and reusable for all right-hand sides |
| 3 | Gaussian elimination + back substitution | one right-hand side; the inverse would be extra work that is never reused |

## 4. Verification and Consistency Checks

- **Case 1 substitution:** $`2\cdot\frac52-2=5-2=3`$ ✔ and $`4\cdot2=8`$ ✔.
- **Consistency of the choices:** in every case the method chosen avoids repeating work: no elimination where the matrix is already triangular (1), no repeated elimination when the inverse is known (2), no inverse when it would be used only once (3). ✔
