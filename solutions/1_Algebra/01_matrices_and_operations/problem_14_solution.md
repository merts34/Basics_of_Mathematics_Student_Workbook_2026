# Exercise 14. Rotation Matrices

## 1. Problem Statement

The matrix for a rotation through an angle $`\theta`$ is

```math
R(\theta)=\begin{pmatrix}\cos\theta&-\sin\theta\\\sin\theta&\cos\theta\end{pmatrix}.
```

Compute $`R(\alpha)R(\beta)`$ and, using the angle-sum formulas for sine and cosine, show that

```math
R(\alpha)R(\beta)=R(\alpha+\beta).
```

Explain the result geometrically.

**What we are looking for:** the product of two rotation matrices, simplified with trigonometric identities, and a geometric interpretation.

## 2. Theoretical Background and Concepts

- $`R(\theta)`$ rotates every vector of the plane counterclockwise by the angle $`\theta`$ around the origin. Its columns are the images of the basis vectors: $`e_1=(1,0)^T\mapsto(\cos\theta,\sin\theta)^T`$ and $`e_2=(0,1)^T\mapsto(-\sin\theta,\cos\theta)^T`$.
- **Angle-sum formulas:**
  $`\displaystyle \cos(\alpha+\beta)=\cos\alpha\cos\beta-\sin\alpha\sin\beta,`$
  $`\displaystyle \sin(\alpha+\beta)=\sin\alpha\cos\beta+\cos\alpha\sin\beta.`$
- The product of two matrices corresponds to **composition** of transformations: $`R(\alpha)R(\beta)x`$ means "first rotate by $`\beta`$, then by $`\alpha`$".

## 3. Detailed Step-by-Step Solution

### Step 1 – Multiplying the matrices

```math
R(\alpha)R(\beta)=
\begin{pmatrix}\cos\alpha&-\sin\alpha\\\sin\alpha&\cos\alpha\end{pmatrix}
\begin{pmatrix}\cos\beta&-\sin\beta\\\sin\beta&\cos\beta\end{pmatrix}
```

```math
=\begin{pmatrix}
\cos\alpha\cos\beta-\sin\alpha\sin\beta & -\cos\alpha\sin\beta-\sin\alpha\cos\beta\\
\sin\alpha\cos\beta+\cos\alpha\sin\beta & -\sin\alpha\sin\beta+\cos\alpha\cos\beta
\end{pmatrix}.
```

<sub>Explanation: I use the normal row-by-column rule. For example, the top-left entry is (cos α)(cos β) + (−sin α)(sin β).</sub>

### Step 2 – Simplifying each entry with the angle-sum formulas

- (1,1): $`\cos\alpha\cos\beta-\sin\alpha\sin\beta=\cos(\alpha+\beta)`$.
- (1,2): $`-\cos\alpha\sin\beta-\sin\alpha\cos\beta=-(\sin\alpha\cos\beta+\cos\alpha\sin\beta)=-\sin(\alpha+\beta)`$.
- (2,1): $`\sin\alpha\cos\beta+\cos\alpha\sin\beta=\sin(\alpha+\beta)`$.
- (2,2): $`\cos\alpha\cos\beta-\sin\alpha\sin\beta=\cos(\alpha+\beta)`$.

<sub>Explanation: each entry is exactly one side of a known trigonometric formula. In the top-right entry I first take the minus sign outside the bracket, and then the bracket is the formula for sin(α+β).</sub>

### Step 3 – Conclusion

```math
R(\alpha)R(\beta)=\begin{pmatrix}\cos(\alpha+\beta)&-\sin(\alpha+\beta)\\\sin(\alpha+\beta)&\cos(\alpha+\beta)\end{pmatrix}=R(\alpha+\beta).\qquad\blacksquare
```

<sub>Explanation: the result has exactly the shape of a rotation matrix, with the angle α+β instead of θ.</sub>

### Step 4 – Geometric explanation

Rotating a vector first by $`\beta`$ and then by $`\alpha`$ (both around the origin, both counterclockwise) is the same as rotating it once by the total angle $`\alpha+\beta`$ — the angles simply add up. The matrix identity is the algebraic form of this obvious geometric fact.

Consequences:

- Since $`\alpha+\beta=\beta+\alpha`$, we get $`R(\alpha)R(\beta)=R(\beta)R(\alpha)`$: **rotations around the same point commute**, even though matrices in general do not (compare Exercise 9, where a rotation and a non-uniform scaling did not commute).
- $`R(\theta)R(-\theta)=R(0)=I`$, so rotating back by $`-\theta`$ undoes the rotation: $`R(\theta)^{-1}=R(-\theta)`$.

<sub>Explanation: turning something by β and then by α is the same as turning it once by α+β. That is why the matrix product gives the rotation by the sum of the angles, and also why the order of two rotations doesn't matter.</sub>

### Final Answer

```math
R(\alpha)R(\beta)=\begin{pmatrix}
\cos\alpha\cos\beta-\sin\alpha\sin\beta & -(\sin\alpha\cos\beta+\cos\alpha\sin\beta)\\
\sin\alpha\cos\beta+\cos\alpha\sin\beta & \cos\alpha\cos\beta-\sin\alpha\sin\beta
\end{pmatrix}=R(\alpha+\beta).
```

Geometrically: two consecutive rotations about the origin combine into one rotation by the sum of the angles.

## 4. Verification and Consistency Checks

- **Special case $`\alpha=\beta=90^\circ`$:** $`R(90^\circ)=\begin{pmatrix}0&-1\\1&0\end{pmatrix}`$ (the matrix $`R`$ from Exercise 9).
  $`\displaystyle R(90^\circ)^2=\begin{pmatrix}0&-1\\1&0\end{pmatrix}\begin{pmatrix}0&-1\\1&0\end{pmatrix}=\begin{pmatrix}-1&0\\0&-1\end{pmatrix}=R(180^\circ),`$
  since $`\cos180^\circ=-1`$, $`\sin180^\circ=0`$. ✔
- **Special case $`\beta=-\alpha`$:** $`R(\alpha)R(-\alpha)`$ should be $`I`$. Using $`\cos(-\alpha)=\cos\alpha`$, $`\sin(-\alpha)=-\sin\alpha`$, the (1,1) entry is $`\cos^2\alpha+\sin^2\alpha=1`$ and the (2,1) entry is $`\sin\alpha\cos\alpha-\cos\alpha\sin\alpha=0`$. ✔
- **Determinant:** $`\det R(\theta)=\cos^2\theta+\sin^2\theta=1`$, and $`\det(R(\alpha)R(\beta))=1\cdot1=1=\det R(\alpha+\beta)`$. ✔
