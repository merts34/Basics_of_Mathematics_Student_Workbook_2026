# Exercise 9. Composing Transformations

## 1. Problem Statement

Let

```math
S=\begin{pmatrix}2&0\\0&1\end{pmatrix},\qquad
R=\begin{pmatrix}0&-1\\1&0\end{pmatrix}.
```

The matrix $`S`$ describes nonuniform scaling, while $`R`$ describes a $`90^\circ`$ counterclockwise rotation. For

```math
x=\begin{pmatrix}1\\2\end{pmatrix}
```

compute $`RSx`$ and $`SRx`$. Compare the results and explain geometrically why the order of these transformations matters.

**What we are looking for:** two image vectors and a geometric explanation of the difference.

## 2. Theoretical Background and Concepts

- A $`2\times2`$ matrix acts on a vector of the plane as a **linear transformation**.
  - $`S`$ stretches the $`x`$-coordinate by 2 and keeps the $`y`$-coordinate: $`S(x_1,x_2)=(2x_1,x_2)`$.
  - $`R`$ rotates by $`90^\circ`$ counterclockwise: $`R(x_1,x_2)=(-x_2,x_1)`$.
- **Composition is read from right to left:** in $`RSx`$ the matrix closest to $`x`$ acts first. So $`RSx=R(Sx)`$ means "first scale, then rotate", and $`SRx=S(Rx)`$ means "first rotate, then scale".
- The matrix of the composition is the product: "first $`S`$, then $`R`$" has matrix $`RS`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – $`RSx`$: first scale, then rotate

```math
Sx=\begin{pmatrix}2&0\\0&1\end{pmatrix}\begin{pmatrix}1\\2\end{pmatrix}=\begin{pmatrix}2\\2\end{pmatrix},
\qquad
R(Sx)=\begin{pmatrix}0&-1\\1&0\end{pmatrix}\begin{pmatrix}2\\2\end{pmatrix}=\begin{pmatrix}-2\\2\end{pmatrix}.
```

So $`RSx=\begin{pmatrix}-2\\2\end{pmatrix}`$.

<sub>Explanation: S doubles the x-coordinate, so (1, 2) becomes (2, 2). Then R turns it 90° to the left, which sends (a, b) to (−b, a), giving (−2, 2).</sub>

### Step 2 – $`SRx`$: first rotate, then scale

```math
Rx=\begin{pmatrix}0&-1\\1&0\end{pmatrix}\begin{pmatrix}1\\2\end{pmatrix}=\begin{pmatrix}-2\\1\end{pmatrix},
\qquad
S(Rx)=\begin{pmatrix}2&0\\0&1\end{pmatrix}\begin{pmatrix}-2\\1\end{pmatrix}=\begin{pmatrix}-4\\1\end{pmatrix}.
```

So $`SRx=\begin{pmatrix}-4\\1\end{pmatrix}`$.

<sub>Explanation: now I rotate first, so (1, 2) becomes (−2, 1). Then S doubles the x-coordinate, giving (−4, 1).</sub>

### Step 3 – Comparison

```math
RSx=\begin{pmatrix}-2\\2\end{pmatrix}\neq\begin{pmatrix}-4\\1\end{pmatrix}=SRx.
```

The matrices of the two compositions are also different:

```math
RS=\begin{pmatrix}0&-1\\2&0\end{pmatrix},\qquad SR=\begin{pmatrix}0&-2\\1&0\end{pmatrix}.
```

<sub>Explanation: the same two transformations applied in a different order send the point to different places, so the order really matters.</sub>

### Step 4 – Geometric explanation

The scaling $`S`$ is **not the same in all directions**: it stretches only along the horizontal axis.

- In $`RSx`$ we stretch first. The original vector $`(1,2)`$ has horizontal part 1, which gets doubled. After that the rotation just turns the result.
- In $`SRx`$ we rotate first. The rotation moves the vertical part of $`x`$ (which is 2) into the horizontal direction, and *then* this part gets doubled to $`-4`$.

So in each order a **different component of the original vector** gets stretched. If the scaling were uniform (e.g. $`2I`$, stretching everything by 2), the order would not matter, because a uniform scaling looks the same in every direction.

<sub>Explanation: S only stretches horizontally. Depending on whether I rotate before or after, a different part of the vector is lying horizontally at the moment of stretching, so the final result is different.</sub>

### Final Answer

```math
RSx=\begin{pmatrix}-2\\2\end{pmatrix},\qquad SRx=\begin{pmatrix}-4\\1\end{pmatrix}.
```

The results differ because the nonuniform scaling stretches only the horizontal direction, and rotating before or after the scaling changes which part of the vector is horizontal when it is stretched.

## 4. Verification and Consistency Checks

- **Using the product matrices:** $`RS\,x=\begin{pmatrix}0&-1\\2&0\end{pmatrix}\begin{pmatrix}1\\2\end{pmatrix}=\begin{pmatrix}-2\\2\end{pmatrix}`$ ✔ and $`SR\,x=\begin{pmatrix}0&-2\\1&0\end{pmatrix}\begin{pmatrix}1\\2\end{pmatrix}=\begin{pmatrix}-4\\1\end{pmatrix}`$ ✔.
- **Length check for the rotation:** a rotation preserves length. $`|Sx|=|(2,2)|=\sqrt8`$ and $`|RSx|=|(-2,2)|=\sqrt8`$ ✔; $`|x|=\sqrt5`$ and $`|Rx|=|(-2,1)|=\sqrt5`$ ✔.
- **Area factor:** $`\det R=1`$, $`\det S=2`$, so both $`RS`$ and $`SR`$ have determinant 2 — both compositions double areas, even though they are different transformations. Indeed $`\det(RS)=0\cdot0-(-1)\cdot2=2`$ and $`\det(SR)=0\cdot0-(-2)\cdot1=2`$. ✔
