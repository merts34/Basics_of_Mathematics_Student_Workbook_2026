# Exercise 5. Angle Between Vectors

## 1. Problem Statement

Given $`u=(1,1,0)`$ and $`v=(1,0,1)`$:

1. Use the sign of $`u\cdot v`$ to predict the type of angle.
2. Compute the angle.
3. Compare the result with the prediction.

**What we are looking for:** a qualitative prediction (acute / right / obtuse), the exact angle, and a comparison.

## 2. Theoretical Background and Concepts

- $`u\cdot v=\|u\|\,\|v\|\cos\theta`$, and since lengths are positive, the **sign of $`u\cdot v`$ equals the sign of $`\cos\theta`$**:
  - $`u\cdot v>0\Rightarrow`$ acute angle ($`0^\circ\le\theta<90^\circ`$),
  - $`u\cdot v=0\Rightarrow`$ right angle,
  - $`u\cdot v<0\Rightarrow`$ obtuse angle.
- Exact angle: $`\cos\theta=\dfrac{u\cdot v}{\|u\|\,\|v\|}`$, $`\theta\in[0^\circ,180^\circ]`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Prediction from the sign

```math
u\cdot v=1\cdot1+1\cdot0+0\cdot1=1>0.
```

The dot product is positive, so we predict an **acute** angle.

<sub>Explanation: the dot product is positive, and its sign is the same as the sign of the cosine, so the angle must be less than 90°.</sub>

### Step 2 – Lengths

```math
\|u\|=\sqrt{1+1+0}=\sqrt2,\qquad \|v\|=\sqrt{1+0+1}=\sqrt2.
```

<sub>Explanation: both vectors have two coordinates equal to 1 and one equal to 0, so both have length √2.</sub>

### Step 3 – Exact angle

```math
\cos\theta=\frac{1}{\sqrt2\cdot\sqrt2}=\frac12\quad\Longrightarrow\quad\theta=60^\circ=\frac{\pi}{3}.
```

<sub>Explanation: I divide the dot product by the product of the lengths and get ½, which is the cosine of 60°.</sub>

### Step 4 – Comparison

The computed angle $`60^\circ`$ is indeed less than $`90^\circ`$, so it is **acute**, exactly as predicted from the sign of $`u\cdot v`$.

<sub>Explanation: the exact calculation agrees with the quick prediction; the sign gave the type of angle and the formula gave its size.</sub>

### Final Answer

$`u\cdot v=1>0`$ predicts an acute angle; the exact angle is $`\theta=60^\circ`$ ($`\pi/3`$), which confirms the prediction.

## 4. Verification and Consistency Checks

- **Geometric check:** $`u`$, $`v`$ and $`u-v=(0,1,-1)`$ all have length $`\sqrt2`$, so the triangle with sides $`u`$, $`v`$, $`u-v`$ is **equilateral**, and all its angles are $`60^\circ`$. ✔
- **Law of cosines:** $`\|u-v\|^2=\|u\|^2+\|v\|^2-2\|u\|\|v\|\cos\theta`$ gives $`2=2+2-4\cos\theta`$, so $`\cos\theta=\tfrac12`$. ✔
