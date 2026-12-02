# Exercise 7. Linear Dependence Without Heavy Computation

## 1. Problem Statement

Given

```math
u=(1,2,3),\qquad v=(2,4,6),\qquad w=(0,1,1).
```

Identify a specific relation between $`u`$ and $`v`$, decide whether the three vectors can be linearly independent, and explain why no long calculation is needed.

**What we are looking for:** an explicit relation between $`u`$ and $`v`$, a decision about independence, and the reason.

## 2. Theoretical Background and Concepts

- Vectors $`u,v,w`$ are **linearly independent** if the only solution of
  $`\displaystyle \alpha u+\beta v+\gamma w=0`$
  is $`\alpha=\beta=\gamma=0`$. If there is a solution with some coefficient $`\neq0`$, they are **linearly dependent**.
- If a set of vectors contains a dependent **subset** (e.g. two parallel vectors), the whole set is dependent — we just give the remaining vectors coefficient $`0`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Relation between $`u`$ and $`v`$

```math
v=(2,4,6)=2\cdot(1,2,3)=2u.
```

<sub>Explanation: every coordinate of v is twice the corresponding coordinate of u, so v is just u stretched by 2; the two vectors are parallel.</sub>

### Step 2 – A nontrivial combination equal to zero

```math
2u-v+0\cdot w=(2,4,6)-(2,4,6)+(0,0,0)=(0,0,0).
```

The coefficients $`(2,-1,0)`$ are not all zero.

<sub>Explanation: I found a way to combine the three vectors into the zero vector without using only zeros as coefficients. That is exactly the definition of dependence.</sub>

### Step 3 – Conclusion

The vectors $`u,v,w`$ are **linearly dependent**; they **cannot** be independent, no matter what $`w`$ is.

<sub>Explanation: since u and v already depend on each other, adding w can't fix that; I just give w the coefficient zero.</sub>

### Step 4 – Why no long calculation is needed

Normally we would solve a $`3\times3`$ homogeneous system or compute a determinant. Here the structure gives the answer immediately: two of the vectors are **parallel**, so together they span only a line, and $`u,v,w`$ span at most a plane, not the whole space $`\mathbb R^3`$. The vector $`w`$ plays no role in the decision.

<sub>Explanation: spotting that v = 2u is enough; it already shows dependence, so solving a full system would be wasted effort.</sub>

### Final Answer

$`v=2u`$, so $`2u-v+0w=0`$ is a nontrivial relation. The vectors $`u,v,w`$ are linearly dependent; no long calculation is needed because a dependent pair already makes the whole set dependent.

## 4. Verification and Consistency Checks

- **Determinant check:** the matrix with rows $`u,v,w`$ has two proportional rows, so
  $`\displaystyle \det\begin{pmatrix}1&2&3\\2&4&6\\0&1&1\end{pmatrix}=0`$
  (directly: $`1(4-6)-2(2-0)+3(2-0)=-2-4+6=0`$). ✔
- **Span:** $`u`$ and $`w`$ are not parallel, so $`u,v,w`$ span exactly a plane (dimension 2), not all of $`\mathbb R^3`$. ✔
