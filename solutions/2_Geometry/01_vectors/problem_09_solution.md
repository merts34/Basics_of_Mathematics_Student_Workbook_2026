# Exercise 9. Cross Product as a Perpendicular Direction

## 1. Problem Statement

For $`u=(1,2,0)`$ and $`v=(0,1,3)`$ compute $`u\times v`$. Use dot products to check perpendicularity to both vectors, compute $`v\times u`$, and compare the results.

**What we are looking for:** $`u\times v`$, two perpendicularity checks, and $`v\times u`$ with a comparison.

## 2. Theoretical Background and Concepts

- **Cross product** (only in $`\mathbb R^3`$):
  $`\displaystyle u\times v=\begin{vmatrix}\mathbf i&\mathbf j&\mathbf k\\u_1&u_2&u_3\\v_1&v_2&v_3\end{vmatrix}=(u_2v_3-u_3v_2,\ u_3v_1-u_1v_3,\ u_1v_2-u_2v_1).`$
- Properties: $`u\times v`$ is **perpendicular to both** $`u`$ and $`v`$; its length equals the area of the parallelogram spanned by $`u,v`$; its direction follows the **right-hand rule**.
- **Anticommutativity:** $`v\times u=-(u\times v)`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – $`u\times v`$

```math
u\times v=\big(2\cdot3-0\cdot1,\ \ 0\cdot0-1\cdot3,\ \ 1\cdot1-2\cdot0\big)=(6,\ -3,\ 1).
```

<sub>Explanation: I use the formula coordinate by coordinate. For the first coordinate I cover the first column and compute 2·3 − 0·1 = 6; the second coordinate has the opposite sign pattern, giving 0 − 3 = −3; the third is 1·1 − 2·0 = 1.</sub>

### Step 2 – Perpendicularity checks

```math
(u\times v)\cdot u=6\cdot1+(-3)\cdot2+1\cdot0=6-6+0=0,
```

```math
(u\times v)\cdot v=6\cdot0+(-3)\cdot1+1\cdot3=0-3+3=0.
```

<sub>Explanation: both dot products are zero, so the new vector is perpendicular to u and to v, as the cross product should be.</sub>

### Step 3 – $`v\times u`$

```math
v\times u=\big(1\cdot0-3\cdot2,\ \ 3\cdot1-0\cdot0,\ \ 0\cdot2-1\cdot1\big)=(-6,\ 3,\ -1).
```

<sub>Explanation: I apply the same formula with the vectors in the opposite order.</sub>

### Step 4 – Comparison

```math
v\times u=(-6,3,-1)=-(6,-3,1)=-(u\times v).
```

The two results have the **same length** and lie on the **same line** (both are perpendicular to the plane of $`u`$ and $`v`$), but they point in **opposite directions**. This agrees with the right-hand rule: swapping the order of the fingers flips the thumb.

<sub>Explanation: changing the order gives the same arrow pointing the other way; the cross product is anticommutative.</sub>

### Final Answer

```math
u\times v=(6,-3,1),\qquad (u\times v)\cdot u=(u\times v)\cdot v=0,\qquad v\times u=(-6,3,-1)=-(u\times v).
```

## 4. Verification and Consistency Checks

- **Length vs. area (Lagrange identity):** $`\|u\times v\|^2=36+9+1=46`$, and $`\|u\|^2\|v\|^2-(u\cdot v)^2=5\cdot10-2^2=46`$. ✔
- **Perpendicularity of $`v\times u`$:** $`(-6,3,-1)\cdot(1,2,0)=-6+6=0`$ ✔ and $`(-6,3,-1)\cdot(0,1,3)=3-3=0`$ ✔.
