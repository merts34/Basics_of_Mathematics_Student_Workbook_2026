# Exercise 3. Vector Normalization

## 1. Problem Statement

For $`v=(3,4)`$ find a unit vector $`e`$ with the same direction and orientation. Check that $`\|e\|=1`$, reconstruct $`v`$ in the form $`v=\|v\|e`$, and explain what changes during normalization and what remains unchanged.

**What we are looking for:** the unit vector $`e`$, two checks, and an explanation of normalization.

## 2. Theoretical Background and Concepts

- A **unit vector** has length $`1`$.
- **Normalization:** for $`v\neq0`$,
  $`\displaystyle e=\frac{v}{\|v\|}.`$
  Dividing by a **positive** number keeps the direction and orientation (the arrow points the same way) and makes the length equal to $`1`$.
- Every nonzero vector can be written as "length × direction": $`v=\|v\|\,e`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Length of $`v`$

```math
\|v\|=\sqrt{3^2+4^2}=\sqrt{25}=5.
```

<sub>Explanation: by Pythagoras, the length of (3, 4) is the square root of 9 + 16, which is 5.</sub>

### Step 2 – The unit vector

```math
e=\frac{v}{\|v\|}=\frac15(3,4)=\left(\frac35,\ \frac45\right)=(0.6,\ 0.8).
```

<sub>Explanation: I divide each coordinate by the length 5. Since 5 is positive, the arrow still points in the same direction.</sub>

### Step 3 – Checking $`\|e\|=1`$

```math
\|e\|=\sqrt{\left(\tfrac35\right)^2+\left(\tfrac45\right)^2}=\sqrt{\tfrac{9}{25}+\tfrac{16}{25}}=\sqrt{1}=1. \ ✔
```

<sub>Explanation: the new vector really has length 1.</sub>

### Step 4 – Reconstructing $`v`$

```math
\|v\|\,e=5\left(\tfrac35,\tfrac45\right)=(3,4)=v. \ ✔
```

<sub>Explanation: multiplying the unit vector by the original length gives back the original vector.</sub>

### Step 5 – What changes and what does not

- **Changes:** only the **length** (from $`5`$ to $`1`$).
- **Unchanged:** the **direction** (the line the arrow lies on) and the **orientation** (which way it points along that line). The ratio of the coordinates $`4:3`$, and hence the angle with the $`x`$-axis ($`\tan\alpha=\frac43`$, $`\alpha\approx53.13^\circ`$), stays the same.

<sub>Explanation: normalization shrinks the arrow to length 1 but doesn't turn it; it still points the same way. So v is split into "how long" (5) and "which way" (e).</sub>

### Final Answer

```math
e=\left(\tfrac35,\tfrac45\right),\qquad \|e\|=1,\qquad v=5e.
```

Normalization changes only the length; direction and orientation stay the same.

## 4. Verification and Consistency Checks

- **Same direction:** $`e`$ is a positive multiple of $`v`$ ($`e=\tfrac15v`$, with $`\tfrac15>0`$). ✔
- **Angle check:** $`\cos\alpha=e_1=0.6`$ and $`\sin\alpha=e_2=0.8`$, and $`0.6^2+0.8^2=1`$, as for any unit vector. ✔
- **Opposite unit vector:** $`-e=(-\tfrac35,-\tfrac45)`$ also has length 1 but the opposite orientation — this is why the problem asks for the same orientation. ✔
