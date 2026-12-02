# Exercise 3. When Can Matrices Be Multiplied?

## 1. Problem Statement

The matrix sizes are

```math
A_{2\times3},\qquad B_{3\times4},\qquad C_{4\times2},\qquad D_{2\times2}.
```

For the products

```math
AB,\ BA,\ BC,\ CB,\ AC,\ CA,\ AD,\ DA
```

determine whether they are defined. If so, state the size of the result. Justify each decision using the dimension compatibility condition.

**What we are looking for:** for each of the 8 products, a decision "defined / not defined" and, when defined, the size of the result.

## 2. Theoretical Background and Concepts

- **Dimension compatibility condition:** the product $`XY`$ of an $`m\times n`$ matrix $`X`$ and a $`p\times q`$ matrix $`Y`$ is defined **only when $`n=p`$**, i.e. the number of columns of the left factor equals the number of rows of the right factor.
- **Size of the result:** if $`X`$ is $`m\times n`$ and $`Y`$ is $`n\times q`$, then $`XY`$ is $`m\times q`$ (the "outer" numbers).
- **Why:** the entry $`(XY)_{ij}`$ is computed as row $`i`$ of $`X`$ times column $`j`$ of $`Y`$:
  $`\displaystyle (XY)_{ij}=\sum_{k=1}^{n}x_{ik}\,y_{kj}.`$
  A row of $`X`$ has $`n`$ entries and a column of $`Y`$ has $`p`$ entries; they can be paired up only if $`n=p`$.
- A practical way to check: write the sizes next to each other, $`(m\times \underline{n})(\underline{p}\times q)`$. The **inner** numbers must match; the **outer** numbers give the size of the result.

## 3. Detailed Step-by-Step Solution

### Step 1 – $`AB`$: $`(2\times\underline{3})(\underline{3}\times4)`$

Inner numbers: $`3=3`$ → **defined**. Outer numbers give the size: $`AB`$ is $`2\times4`$.

<sub>Explanation: A has 3 columns and B has 3 rows, so every row of A can be multiplied with every column of B. The result has as many rows as A (2) and as many columns as B (4).</sub>

### Step 2 – $`BA`$: $`(3\times\underline{4})(\underline{2}\times3)`$

Inner numbers: $`4\neq2`$ → **not defined**.

<sub>Explanation: a row of B has 4 numbers, but a column of A has only 2 numbers, so they cannot be paired up. This already shows that AB existing does not mean BA exists.</sub>

### Step 3 – $`BC`$: $`(3\times\underline{4})(\underline{4}\times2)`$

Inner numbers: $`4=4`$ → **defined**. $`BC`$ is $`3\times2`$.

<sub>Explanation: B has 4 columns and C has 4 rows, so the product works, and the result takes the 3 rows of B and the 2 columns of C.</sub>

### Step 4 – $`CB`$: $`(4\times\underline{2})(\underline{3}\times4)`$

Inner numbers: $`2\neq3`$ → **not defined**.

<sub>Explanation: a row of C has only 2 entries while a column of B has 3 entries, so the dot products cannot be formed.</sub>

### Step 5 – $`AC`$: $`(2\times\underline{3})(\underline{4}\times2)`$

Inner numbers: $`3\neq4`$ → **not defined**.

<sub>Explanation: A has 3 columns but C has 4 rows; the inner sizes do not match, so this product does not exist.</sub>

### Step 6 – $`CA`$: $`(4\times\underline{2})(\underline{2}\times3)`$

Inner numbers: $`2=2`$ → **defined**. $`CA`$ is $`4\times3`$.

<sub>Explanation: C has 2 columns and A has 2 rows, so the product is defined, and the result has 4 rows (from C) and 3 columns (from A).</sub>

### Step 7 – $`AD`$: $`(2\times\underline{3})(\underline{2}\times2)`$

Inner numbers: $`3\neq2`$ → **not defined**.

<sub>Explanation: a row of A has 3 entries but a column of D has only 2 entries, so they cannot be multiplied together.</sub>

### Step 8 – $`DA`$: $`(2\times\underline{2})(\underline{2}\times3)`$

Inner numbers: $`2=2`$ → **defined**. $`DA`$ is $`2\times3`$.

<sub>Explanation: D has 2 columns and A has 2 rows, so DA works. Multiplying by the square matrix D from the left keeps the size of A, 2 by 3.</sub>

### Final Answer (summary table)

| Product | Sizes | Inner numbers | Defined? | Size of result |
|---|---|---|---|---|
| $`AB`$ | $`(2\times3)(3\times4)`$ | $`3=3`$ | yes | $`2\times4`$ |
| $`BA`$ | $`(3\times4)(2\times3)`$ | $`4\neq2`$ | no | – |
| $`BC`$ | $`(3\times4)(4\times2)`$ | $`4=4`$ | yes | $`3\times2`$ |
| $`CB`$ | $`(4\times2)(3\times4)`$ | $`2\neq3`$ | no | – |
| $`AC`$ | $`(2\times3)(4\times2)`$ | $`3\neq4`$ | no | – |
| $`CA`$ | $`(4\times2)(2\times3)`$ | $`2=2`$ | yes | $`4\times3`$ |
| $`AD`$ | $`(2\times3)(2\times2)`$ | $`3\neq2`$ | no | – |
| $`DA`$ | $`(2\times2)(2\times3)`$ | $`2=2`$ | yes | $`2\times3`$ |

## 4. Verification and Consistency Checks

- **Each decision uses the rule "columns of the left = rows of the right"**, and each result size is "rows of the left × columns of the right". All 8 rows of the table follow this rule. ✔
- **Order matters:** the pairs $`(AB, BA)`$, $`(BC, CB)`$, $`(AC, CA)`$, $`(AD, DA)`$ show that in each pair exactly one product exists. So for non-square matrices, swapping the order can make a product undefined — a first sign that matrix multiplication is not commutative.
- **Consistency with longer products:** since $`AB`$ is $`2\times4`$ and $`C`$ is $`4\times2`$, the product $`ABC`$ is defined and is $`2\times2`$ — the same size as $`D`$, so $`ABC+D`$ would also make sense. This agrees with the chain rule for sizes: $`(2\times3)(3\times4)(4\times2)\to 2\times2`$. ✔
