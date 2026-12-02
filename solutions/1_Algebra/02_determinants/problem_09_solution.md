# Exercise 9. Area and the Determinant

## 1. Problem Statement

The vectors

```math
u=\begin{pmatrix}3\\1\end{pmatrix},\qquad v=\begin{pmatrix}1\\4\end{pmatrix}
```

span a parallelogram. Compute its area using a determinant. Then reverse the order of the vectors and explain what changes in the determinant and what does not change in the area.

**What we are looking for:** the area of the parallelogram, and a comparison of $`\det[u\ v]`$ with $`\det[v\ u]`$.

## 2. Theoretical Background and Concepts

- If $`u`$ and $`v`$ are placed as the columns of a $`2\times2`$ matrix, then
  $`\displaystyle \text{Area of the parallelogram spanned by } u,v=\big|\det\begin{pmatrix}u&v\end{pmatrix}\big|.`$
- The **sign** of the determinant describes the **orientation**: it is positive if turning from $`u`$ to $`v`$ (through the smaller angle) is counterclockwise, and negative if it is clockwise.
- Swapping two columns changes the sign of the determinant.

## 3. Detailed Step-by-Step Solution

### Step 1 – Determinant with columns $`u,v`$

```math
\det\begin{pmatrix}u&v\end{pmatrix}=\det\begin{pmatrix}3&1\\1&4\end{pmatrix}=3\cdot4-1\cdot1=11.
```

<sub>Explanation: I put u as the first column and v as the second column and use the 2 by 2 formula.</sub>

### Step 2 – Area

```math
\text{Area}=|11|=11.
```

<sub>Explanation: the area is the absolute value of the determinant, so the parallelogram has area 11 square units.</sub>

### Step 3 – Reversing the order of the vectors

```math
\det\begin{pmatrix}v&u\end{pmatrix}=\det\begin{pmatrix}1&3\\4&1\end{pmatrix}=1\cdot1-3\cdot4=-11.
```

<sub>Explanation: now v is the first column and u the second. The same numbers appear, but the result has the opposite sign.</sub>

### Step 4 – What changes and what does not

- **The determinant changes sign** ($`11\to-11`$), because swapping two columns multiplies the determinant by $`-1`$. The positive value means that going from $`u`$ to $`v`$ is a counterclockwise turn; the negative value means that going from $`v`$ to $`u`$ is a clockwise turn.
- **The area does not change** ($`|11|=|-11|=11`$), because it is the same parallelogram — only the order in which we list its sides is different.

<sub>Explanation: the absolute value of the determinant measures the size of the shape, and the sign only tells the direction of rotation from the first vector to the second. Swapping the vectors reverses the direction, but the shape is the same.</sub>

### Final Answer

```math
\text{Area}=|\det(u\ v)|=11,\qquad \det(u\ v)=11,\qquad \det(v\ u)=-11.
```

Reversing the order changes the sign of the determinant (orientation), but not the area.

## 4. Verification and Consistency Checks

- **Geometric check (box method):** the parallelogram with vertices $`0,\ u=(3,1),\ v=(1,4),\ u+v=(4,5)`$ fits in the rectangle $`[0,4]\times[0,5]`$ of area $`20`$. The four corner triangles have areas $`\tfrac12\cdot3\cdot1`$, $`\tfrac12\cdot1\cdot4`$, $`\tfrac12\cdot3\cdot1`$, $`\tfrac12\cdot1\cdot4`$, and the two small corner rectangles have area $`1\cdot1`$ each:
  $`\displaystyle 20-(1.5+2+1.5+2)-(1+1)=20-7-2=11. \ ✔`$
- **Orientation check:** $`u`$ points at angle $`\arctan(1/3)\approx18.4^\circ`$ and $`v`$ at $`\arctan4\approx76^\circ`$, so turning from $`u`$ to $`v`$ is counterclockwise, consistent with the positive sign. ✔
