# Exercise 13. Undoing a Composite Transformation

## 1. Problem Statement

The matrices

```math
S=\begin{pmatrix}2&0\\0&1\end{pmatrix},\qquad H=\begin{pmatrix}1&1\\0&1\end{pmatrix}
```

describe nonuniform scaling and shear. For $`T=HS`$, find $`T^{-1}`$ in two ways:

1. first compute $`T`$, then its inverse,
2. use $`(HS)^{-1}=S^{-1}H^{-1}`$.

Compare the results. Additionally compute $`H^{-1}S^{-1}`$ and verify that the incorrect order gives a different matrix. Explain the rule: "when undoing a composition of operations, we undo them from the end."

**What we are looking for:** $`T^{-1}`$ computed in two ways, the wrong-order product $`H^{-1}S^{-1}`$, and an explanation of the rule.

## 2. Theoretical Background and Concepts

- $`S`$: stretches the $`x`$-direction by 2. $`H`$: horizontal shear $`(x,y)\mapsto(x+y,\,y)`$.
- $`T=HS`$ acting on a vector $`v`$: $`Tv=H(Sv)`$ — **first** $`S`$, **then** $`H`$.
- Inverse of a product: $`(HS)^{-1}=S^{-1}H^{-1}`$.
- $`2\times2`$ inverse formula: $`\begin{pmatrix}a&b\\c&d\end{pmatrix}^{-1}=\frac{1}{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Way 1: compute $`T`$, then invert

```math
T=HS=\begin{pmatrix}1&1\\0&1\end{pmatrix}\begin{pmatrix}2&0\\0&1\end{pmatrix}=\begin{pmatrix}2&1\\0&1\end{pmatrix}.
```

```math
\det T=2,\qquad T^{-1}=\frac12\begin{pmatrix}1&-1\\0&2\end{pmatrix}=\begin{pmatrix}\frac12&-\frac12\\0&1\end{pmatrix}.
```

<sub>Explanation: I multiply H by S to get one matrix T, then use the 2 by 2 inverse formula with determinant 2.</sub>

### Step 2 – Way 2: $`S^{-1}H^{-1}`$

```math
S^{-1}=\begin{pmatrix}\frac12&0\\0&1\end{pmatrix},\qquad H^{-1}=\begin{pmatrix}1&-1\\0&1\end{pmatrix},
```

```math
S^{-1}H^{-1}=\begin{pmatrix}\frac12&0\\0&1\end{pmatrix}\begin{pmatrix}1&-1\\0&1\end{pmatrix}=\begin{pmatrix}\frac12&-\frac12\\0&1\end{pmatrix}.
```

<sub>Explanation: S⁻¹ halves the x-direction and H⁻¹ is the shear in the opposite direction. Multiplying them in the order S⁻¹H⁻¹ gives the same matrix as in Way 1.</sub>

### Step 3 – Comparison

```math
T^{-1}=\begin{pmatrix}\frac12&-\frac12\\0&1\end{pmatrix}=S^{-1}H^{-1}. \ ✔
```

<sub>Explanation: both methods give exactly the same inverse, confirming the rule for the inverse of a product.</sub>

### Step 4 – The incorrect order

```math
H^{-1}S^{-1}=\begin{pmatrix}1&-1\\0&1\end{pmatrix}\begin{pmatrix}\frac12&0\\0&1\end{pmatrix}=\begin{pmatrix}\frac12&-1\\0&1\end{pmatrix}\neq T^{-1}.
```

Indeed, $`T\cdot H^{-1}S^{-1}=\begin{pmatrix}2&1\\0&1\end{pmatrix}\begin{pmatrix}\frac12&-1\\0&1\end{pmatrix}=\begin{pmatrix}1&-1\\0&1\end{pmatrix}\neq I`$.

<sub>Explanation: with the wrong order the top-right entry is −1 instead of −½, and multiplying it by T does not give the identity, so it is not the inverse.</sub>

### Step 5 – The rule "undo from the end"

$`T=HS`$ means: **first scale** ($`S`$), **then shear** ($`H`$). To get back, we must:

1. first undo the **last** operation, the shear: apply $`H^{-1}`$;
2. then undo the **first** operation, the scaling: apply $`S^{-1}`$.

Applying $`H^{-1}`$ first and then $`S^{-1}`$ to a vector $`w`$ is written $`S^{-1}(H^{-1}w)=S^{-1}H^{-1}w`$. That is why the factors appear in the reversed order.

Example: $`v=(1,1)^T`$. Then $`Sv=(2,1)^T`$, $`H(2,1)^T=(3,1)^T=Tv`$. Undoing: $`H^{-1}(3,1)^T=(2,1)^T`$, then $`S^{-1}(2,1)^T=(1,1)^T=v`$. ✔

<sub>Explanation: the operation done last is on the outside, so it must be removed first, like unpacking a box that was wrapped twice. That's why the inverse is S⁻¹H⁻¹ and not H⁻¹S⁻¹.</sub>

### Final Answer

```math
T=\begin{pmatrix}2&1\\0&1\end{pmatrix},\qquad T^{-1}=S^{-1}H^{-1}=\begin{pmatrix}\frac12&-\frac12\\0&1\end{pmatrix},\qquad H^{-1}S^{-1}=\begin{pmatrix}\frac12&-1\\0&1\end{pmatrix}\neq T^{-1}.
```

To undo a composition, the operations are undone starting from the last one, which reverses the order of the factors.

## 4. Verification and Consistency Checks

- **Definition check:** $`TT^{-1}=\begin{pmatrix}2&1\\0&1\end{pmatrix}\begin{pmatrix}\frac12&-\frac12\\0&1\end{pmatrix}=\begin{pmatrix}1&-1+1\\0&1\end{pmatrix}=I`$. ✔
- **Vector check** done in Step 5. ✔
- **Determinants:** $`\det T^{-1}=\frac12\cdot1=\frac12=\frac{1}{\det T}`$. Note that $`H^{-1}S^{-1}`$ also has determinant $`\frac12`$ — the determinant alone cannot detect the wrong order, only multiplication can. ✔
