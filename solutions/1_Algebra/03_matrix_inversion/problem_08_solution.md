# Exercise 8. Inverse of a Transformation

## 1. Problem Statement

The matrix

```math
S=\begin{pmatrix}2&0\\0&\frac12\end{pmatrix}
```

describes a scaling of the plane. Find $`S^{-1}`$ and explain geometrically what the inverse transformation does. Check the action of the pair $`S,S^{-1}`$ on one simple vector.

**What we are looking for:** the inverse matrix, its geometric meaning, and a numerical check on a vector.

## 2. Theoretical Background and Concepts

- $`S`$ acts on a vector $`(x,y)`$ as $`S(x,y)=(2x,\ \tfrac12y)`$: it **stretches horizontally by 2** and **compresses vertically by 2**.
- The inverse transformation $`S^{-1}`$ must bring every vector back: $`S^{-1}(Sv)=v`$ and $`S(S^{-1}v)=v`$.
- For a diagonal matrix with nonzero diagonal entries, the inverse is obtained by taking the reciprocal of each diagonal entry:
  $`\displaystyle \begin{pmatrix}a&0\\0&d\end{pmatrix}^{-1}=\begin{pmatrix}\frac1a&0\\0&\frac1d\end{pmatrix}.`$

## 3. Detailed Step-by-Step Solution

### Step 1 – Finding $`S^{-1}`$

```math
S^{-1}=\begin{pmatrix}\frac12&0\\0&2\end{pmatrix}.
```

<sub>Explanation: S is diagonal, so I simply replace each diagonal number by its reciprocal: 2 becomes ½ and ½ becomes 2.</sub>

### Step 2 – Geometric meaning

- $`S`$ stretches the $`x`$-direction by factor $`2`$ and squeezes the $`y`$-direction by factor $`\tfrac12`$.
- $`S^{-1}`$ does the opposite: it **squeezes the $`x`$-direction by factor $`\tfrac12`$** and **stretches the $`y`$-direction by factor $`2`$**.

So $`S^{-1}`$ returns every point to where it was before $`S`$ was applied. A unit square becomes a $`2\times\tfrac12`$ rectangle under $`S`$, and $`S^{-1}`$ turns it back into the unit square. (Both transformations keep areas unchanged, because $`\det S=2\cdot\tfrac12=1`$.)

<sub>Explanation: S makes things twice as wide and half as tall; the inverse makes them half as wide and twice as tall, so it exactly cancels the effect of S.</sub>

### Step 3 – Checking on a vector

Take $`v=\begin{pmatrix}1\\1\end{pmatrix}`$:

```math
Sv=\begin{pmatrix}2&0\\0&\frac12\end{pmatrix}\begin{pmatrix}1\\1\end{pmatrix}=\begin{pmatrix}2\\\frac12\end{pmatrix},\qquad
S^{-1}(Sv)=\begin{pmatrix}\frac12&0\\0&2\end{pmatrix}\begin{pmatrix}2\\\frac12\end{pmatrix}=\begin{pmatrix}1\\1\end{pmatrix}=v.
```

<sub>Explanation: S moves the point (1, 1) to (2, ½), and the inverse moves it back to (1, 1).</sub>

### Final Answer

```math
S^{-1}=\begin{pmatrix}\frac12&0\\0&2\end{pmatrix}.
```

$`S^{-1}`$ halves the horizontal coordinate and doubles the vertical coordinate, undoing the scaling $`S`$.

## 4. Verification and Consistency Checks

- **Matrix check:** $`SS^{-1}=\begin{pmatrix}2\cdot\frac12&0\\0&\frac12\cdot2\end{pmatrix}=I`$ and $`S^{-1}S=I`$. ✔
- **Other order on the vector:** $`S^{-1}v=(\tfrac12,2)^T`$ and $`S(\tfrac12,2)^T=(1,1)^T=v`$. ✔
- **Determinants:** $`\det S=1`$ and $`\det S^{-1}=1`$, consistent with $`\det S^{-1}=1/\det S`$. ✔
