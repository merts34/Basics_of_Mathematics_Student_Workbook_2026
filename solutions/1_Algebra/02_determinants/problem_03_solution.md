# Exercise 3. Swapping Two Rows

## 1. Problem Statement

For

```math
A=\begin{pmatrix}1&2&0\\0&3&1\\2&1&1\end{pmatrix}
```

compute $`\det A`$. Then form a matrix $`B`$ by swapping the first and second rows of $`A`$.

First predict $`\det B`$ using a determinant property, and then verify your prediction by calculation.

**What we are looking for:** $`\det A`$, a prediction of $`\det B`$ from a property, and a direct calculation of $`\det B`$.

## 2. Theoretical Background and Concepts

- **Cofactor expansion** along the first row:
  $`\displaystyle \det A=a_{11}M_{11}-a_{12}M_{12}+a_{13}M_{13},`$
  where $`M_{1j}`$ is the $`2\times2`$ determinant obtained by deleting row 1 and column $`j`$.
- **Row-swap property:** interchanging two rows of a square matrix multiplies its determinant by $`-1`$ (the absolute value stays the same, the sign changes).

## 3. Detailed Step-by-Step Solution

### Step 1 – Computing $`\det A`$ (expansion along row 1)

```math
\det A=1\cdot\det\begin{pmatrix}3&1\\1&1\end{pmatrix}-2\cdot\det\begin{pmatrix}0&1\\2&1\end{pmatrix}+0\cdot\det\begin{pmatrix}0&3\\2&1\end{pmatrix}
```

```math
=1\cdot(3-1)-2\cdot(0-2)+0=2+4=6.
```

<sub>Explanation: I go along the first row with signs plus, minus, plus. Each number is multiplied by the small 2 by 2 determinant left after crossing out its row and column. The last term is zero because the entry is 0.</sub>

### Step 2 – Forming $`B`$

```math
B=\begin{pmatrix}0&3&1\\1&2&0\\2&1&1\end{pmatrix}.
```

<sub>Explanation: the first and second rows of A change places; the third row stays where it was.</sub>

### Step 3 – Prediction

One row swap changes the sign of the determinant, so

```math
\det B=-\det A=-6.
```

<sub>Explanation: I don't need to calculate anything new: swapping two rows only flips the sign, so 6 becomes −6.</sub>

### Step 4 – Verification by direct calculation (Sarrus)

Downward products: $`0\cdot2\cdot1=0`$, $`3\cdot0\cdot2=0`$, $`1\cdot1\cdot1=1`$; sum $`=1`$.

Upward products: $`1\cdot2\cdot2=4`$, $`0\cdot0\cdot1=0`$, $`3\cdot1\cdot1=3`$; sum $`=7`$.

```math
\det B=1-7=-6. \ ✔
```

<sub>Explanation: I compute det B independently with Sarrus' rule and get −6, exactly as predicted.</sub>

### Final Answer

```math
\det A=6,\qquad \det B=-6.
```

Swapping two rows changed only the sign of the determinant, as the row-swap property says.

## 4. Verification and Consistency Checks

- **Sarrus for $`A`$** (second method for $`\det A`$): downward $`1\cdot3\cdot1+2\cdot1\cdot2+0\cdot0\cdot1=3+4+0=7`$, upward $`0\cdot3\cdot2+1\cdot1\cdot1+2\cdot0\cdot1=0+1+0=1`$, so $`\det A=7-1=6`$. ✔
- **Consistency:** $`|\det B|=|\det A|=6`$ — the swap does not change the "volume" spanned by the rows, only the orientation (sign). ✔
- **Two swaps:** swapping the same rows back would multiply by $`-1`$ again and return $`\det A=6`$, which agrees with $`B`$ turning back into $`A`$. ✔
