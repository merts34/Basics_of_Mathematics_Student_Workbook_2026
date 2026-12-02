# Exercise 15. Comparing Directions Using the Cosine of the Angle

## 1. Problem Statement

Given

```math
a=(1,2,1),\qquad b=(2,4,2),\qquad c=(2,0,3).
```

For each pair, compute

```math
\frac{u\cdot v}{\|u\|\,\|v\|}.
```

Order the pairs by increasing angle between the vectors. Explain why for $`a`$ and $`b`$ the value is $`1`$ even though the vectors have different lengths.

**What we are looking for:** the cosine for the pairs $`(a,b)`$, $`(a,c)`$, $`(b,c)`$, an ordering of the angles, and an explanation of the value $`1`$.

## 2. Theoretical Background and Concepts

- $`\cos\theta=\dfrac{u\cdot v}{\|u\|\,\|v\|}`$, $`\theta\in[0^\circ,180^\circ]`$.
- On $`[0^\circ,180^\circ]`$ the cosine is **decreasing**: a larger cosine means a smaller angle.
- Dividing by the lengths removes the effect of length: the cosine depends only on the **directions** of the vectors. $`\cos\theta=1\iff\theta=0^\circ\iff`$ the vectors point in the same direction.

## 3. Detailed Step-by-Step Solution

### Step 1 – Lengths

```math
\|a\|=\sqrt{1+4+1}=\sqrt6,\qquad \|b\|=\sqrt{4+16+4}=\sqrt{24}=2\sqrt6,\qquad \|c\|=\sqrt{4+0+9}=\sqrt{13}.
```

<sub>Explanation: I compute the three lengths once and reuse them for all pairs.</sub>

### Step 2 – Pair $`(a,b)`$

```math
a\cdot b=2+8+2=12,\qquad \cos\theta_{ab}=\frac{12}{\sqrt6\cdot2\sqrt6}=\frac{12}{12}=1\ \Rightarrow\ \theta_{ab}=0^\circ.
```

<sub>Explanation: the cosine is exactly 1, so the angle is 0°: the two vectors point the same way.</sub>

### Step 3 – Pair $`(a,c)`$

```math
a\cdot c=2+0+3=5,\qquad \cos\theta_{ac}=\frac{5}{\sqrt6\sqrt{13}}=\frac{5}{\sqrt{78}}\approx0.566\ \Rightarrow\ \theta_{ac}\approx55.5^\circ.
```

<sub>Explanation: the cosine is positive but less than 1, so the angle is acute, about 55.5°.</sub>

### Step 4 – Pair $`(b,c)`$

```math
b\cdot c=4+0+6=10,\qquad \cos\theta_{bc}=\frac{10}{2\sqrt6\sqrt{13}}=\frac{5}{\sqrt{78}}\approx0.566\ \Rightarrow\ \theta_{bc}\approx55.5^\circ.
```

<sub>Explanation: I get the same cosine as for a and c, because b points in the same direction as a.</sub>

### Step 5 – Ordering by increasing angle

```math
\theta_{ab}=0^\circ\ <\ \theta_{ac}=\theta_{bc}\approx55.5^\circ.
```

(The pairs $`(a,c)`$ and $`(b,c)`$ are tied.)

<sub>Explanation: a larger cosine means a smaller angle, so the pair (a, b) comes first, and the other two pairs have the same angle.</sub>

### Step 6 – Why the value is 1 for $`a`$ and $`b`$

$`b=2a`$: $`b`$ is just $`a`$ stretched by the positive factor $`2`$. The formula divides the dot product by both lengths, so the factor cancels:

```math
\frac{a\cdot(2a)}{\|a\|\,\|2a\|}=\frac{2\|a\|^2}{2\|a\|^2}=1.
```

The cosine measures only the **direction**, not the length; $`a`$ and $`b`$ have the same direction, so the angle is $`0^\circ`$. For the same reason, replacing $`a`$ by $`b`$ in the pair with $`c`$ does not change the angle.

<sub>Explanation: b is twice a, so it points exactly the same way. The formula divides out the lengths, so only the directions count, and the same direction means angle 0 and cosine 1.</sub>

### Final Answer

| Pair | $`\cos\theta`$ | Angle |
|---|---|---|
| $`(a,b)`$ | $`1`$ | $`0^\circ`$ |
| $`(a,c)`$ | $`\frac{5}{\sqrt{78}}\approx0.566`$ | $`\approx55.5^\circ`$ |
| $`(b,c)`$ | $`\frac{5}{\sqrt{78}}\approx0.566`$ | $`\approx55.5^\circ`$ |

Order by increasing angle: $`(a,b)`$, then $`(a,c)`$ and $`(b,c)`$ (equal). The value for $`(a,b)`$ is 1 because $`b=2a`$ has the same direction as $`a`$; the lengths cancel in the formula.

## 4. Verification and Consistency Checks

- **Cosines in range:** all values lie in $`[-1,1]`$. ✔
- **Cauchy–Schwarz equality case:** $`|a\cdot b|=\|a\|\|b\|`$ ($`12=\sqrt6\cdot2\sqrt6`$) holds exactly when the vectors are parallel — consistent with $`b=2a`$. ✔
- **Scaling check:** $`b\cdot c=2(a\cdot c)`$ and $`\|b\|=2\|a\|`$, so the factor 2 cancels and $`\cos\theta_{bc}=\cos\theta_{ac}`$. ✔
