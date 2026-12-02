# Exercise 2. Distance as the Length of a Vector

## 1. Problem Statement

The points are $`A=(1,2,3)`$ and $`B=(4,-2,6)`$.

1. Construct $`\overrightarrow{AB}`$.
2. Compute its length.
3. Compute the distance between the points using the coordinate formula.
4. Explain why both calculations give the same result.

**What we are looking for:** the vector $`\overrightarrow{AB}`$, its length, the distance $`|AB|`$, and an explanation of why they agree.

## 2. Theoretical Background and Concepts

- The vector from $`A`$ to $`B`$ is "end minus start": $`\overrightarrow{AB}=B-A`$.
- The **length (norm)** of $`w=(w_1,w_2,w_3)`$ is $`\|w\|=\sqrt{w_1^2+w_2^2+w_3^2}`$ (Pythagoras in 3D).
- The **distance formula**: $`d(A,B)=\sqrt{(b_1-a_1)^2+(b_2-a_2)^2+(b_3-a_3)^2}`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – The vector $`\overrightarrow{AB}`$

```math
\overrightarrow{AB}=B-A=(4-1,\ -2-2,\ 6-3)=(3,\ -4,\ 3).
```

<sub>Explanation: the arrow goes from A to B, so I subtract the coordinates of A from those of B.</sub>

### Step 2 – Its length

```math
\|\overrightarrow{AB}\|=\sqrt{3^2+(-4)^2+3^2}=\sqrt{9+16+9}=\sqrt{34}\approx5.83.
```

<sub>Explanation: the length is the square root of the sum of the squared coordinates; the negative coordinate becomes positive when squared.</sub>

### Step 3 – Distance by the coordinate formula

```math
d(A,B)=\sqrt{(4-1)^2+(-2-2)^2+(6-3)^2}=\sqrt{9+16+9}=\sqrt{34}.
```

<sub>Explanation: I apply the distance formula directly to the coordinates of the two points and get the same number.</sub>

### Step 4 – Why they are the same

The expressions under the square root in the distance formula, $`b_i-a_i`$, are **exactly the coordinates of $`\overrightarrow{AB}=B-A`$**. So the distance formula is nothing else than "the length of the difference vector":

```math
d(A,B)=\|B-A\|.
```

Both come from the Pythagorean theorem applied to the box whose edges are the coordinate differences $`3,\ 4,\ 3`$.

<sub>Explanation: the numbers inside the distance formula are the coordinates of the arrow from A to B. So measuring the distance between the points is the same as measuring the length of that arrow.</sub>

### Final Answer

```math
\overrightarrow{AB}=(3,-4,3),\qquad \|\overrightarrow{AB}\|=d(A,B)=\sqrt{34}\approx5.83.
```

Both are equal because the distance formula is the length of the vector $`B-A`$.

## 4. Verification and Consistency Checks

- **Reverse direction:** $`\overrightarrow{BA}=A-B=(-3,4,-3)`$ has the same length $`\sqrt{34}`$ — distance does not depend on the order of points. ✔
- **Reconstruction:** $`A+\overrightarrow{AB}=(1+3,\ 2-4,\ 3+3)=(4,-2,6)=B`$. ✔
