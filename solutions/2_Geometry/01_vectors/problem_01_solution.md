# Exercise 1. Vector Operations and Their Meaning

## 1. Problem Statement

For $`u=(2,-1,3)`$ and $`v=(-1,4,2)`$ compute

```math
u+v,\qquad u-v,\qquad 3u-2v.
```

Then verify that $`(u+v)-v=u`$, and explain geometrically what adding two vectors means.

**What we are looking for:** three new vectors, one algebraic check, and a geometric explanation of vector addition.

## 2. Theoretical Background and Concepts

- Vectors in $`\mathbb R^3`$ are added, subtracted and multiplied by numbers **coordinate by coordinate**:
  $`\displaystyle u\pm v=(u_1\pm v_1,\ u_2\pm v_2,\ u_3\pm v_3),\qquad cu=(cu_1,\ cu_2,\ cu_3).`$
- Geometrically, a vector is an arrow (a displacement). Adding vectors means doing one displacement after the other (the **triangle rule**), or equivalently taking the diagonal of the parallelogram built on the two arrows (the **parallelogram rule**).

## 3. Detailed Step-by-Step Solution

### Step 1 – $`u+v`$

```math
u+v=(2+(-1),\ -1+4,\ 3+2)=(1,\ 3,\ 5).
```

<sub>Explanation: I add the first coordinates together, then the second ones, then the third ones.</sub>

### Step 2 – $`u-v`$

```math
u-v=(2-(-1),\ -1-4,\ 3-2)=(3,\ -5,\ 1).
```

<sub>Explanation: same idea with subtraction; careful with 2 − (−1) = 3.</sub>

### Step 3 – $`3u-2v`$

```math
3u=(6,-3,9),\qquad 2v=(-2,8,4),
```

```math
3u-2v=(6-(-2),\ -3-8,\ 9-4)=(8,\ -11,\ 5).
```

<sub>Explanation: first I multiply each vector by its number, then subtract coordinate by coordinate.</sub>

### Step 4 – Checking $`(u+v)-v=u`$

```math
(u+v)-v=(1,3,5)-(-1,4,2)=(1+1,\ 3-4,\ 5-2)=(2,-1,3)=u. \ ✔
```

<sub>Explanation: if I add v and then take it away again, I must return to u. The calculation confirms this.</sub>

### Step 5 – Geometric meaning of addition

Place the arrow $`v`$ so that it starts where the arrow $`u`$ ends. Then $`u+v`$ is the arrow from the start of $`u`$ to the end of $`v`$: "first move by $`u`$, then move by $`v`$". Equivalently, if $`u`$ and $`v`$ start at the same point, $`u+v`$ is the **diagonal of the parallelogram** spanned by $`u`$ and $`v`$. The check in Step 4 says: moving by $`v`$ and then by $`-v`$ cancels out.

<sub>Explanation: adding vectors means doing two movements one after the other; the sum is the total movement. In a picture, it's the diagonal of the parallelogram made by the two arrows.</sub>

### Final Answer

```math
u+v=(1,3,5),\qquad u-v=(3,-5,1),\qquad 3u-2v=(8,-11,5),
```

and $`(u+v)-v=(2,-1,3)=u`$. Adding vectors means combining two displacements (triangle/parallelogram rule).

## 4. Verification and Consistency Checks

- **Another relation:** $`(u+v)+(u-v)=2u`$: $`(1,3,5)+(3,-5,1)=(4,-2,6)=2(2,-1,3)`$. ✔
- **Linear combination check:** $`3u-2v=\tfrac12(u+v)+\tfrac52(u-v)`$: $`\tfrac12(1,3,5)+\tfrac52(3,-5,1)=(0.5+7.5,\ 1.5-12.5,\ 2.5+2.5)=(8,-11,5)`$. ✔
