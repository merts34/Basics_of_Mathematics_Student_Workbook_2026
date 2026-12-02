# Exercise 4. Dot Product and Perpendicularity

## 1. Problem Statement

For $`u=(1,2,-1)`$ and $`v=(2,-1,3)`$ compute $`u\cdot v`$ and determine whether the vectors are perpendicular. Then find $`a`$ so that $`w=(2,-1,a)`$ is perpendicular to $`u`$, and check the result.

**What we are looking for:** the dot product $`u\cdot v`$, a perpendicularity decision, and the value of $`a`$.

## 2. Theoretical Background and Concepts

- **Dot product:** $`u\cdot v=u_1v_1+u_2v_2+u_3v_3`$.
- Geometric form: $`u\cdot v=\|u\|\,\|v\|\cos\theta`$, where $`\theta`$ is the angle between the vectors.
- **Perpendicularity test:** two nonzero vectors are perpendicular $`\iff u\cdot v=0`$ (because $`\cos90^\circ=0`$).
- Setting $`u\cdot w=0`$ with an unknown coordinate gives an equation for that coordinate.

## 3. Detailed Step-by-Step Solution

### Step 1 – $`u\cdot v`$

```math
u\cdot v=1\cdot2+2\cdot(-1)+(-1)\cdot3=2-2-3=-3.
```

<sub>Explanation: I multiply matching coordinates and add the three products.</sub>

### Step 2 – Are $`u`$ and $`v`$ perpendicular?

$`u\cdot v=-3\neq0`$, so $`u`$ and $`v`$ are **not** perpendicular. The negative sign even tells us that the angle between them is **obtuse** (greater than $`90^\circ`$).

<sub>Explanation: perpendicular vectors must have dot product zero. Here it is −3, so they are not perpendicular; the minus sign means the angle is bigger than 90°.</sub>

### Step 3 – Condition for $`w\perp u`$

```math
u\cdot w=1\cdot2+2\cdot(-1)+(-1)\cdot a=2-2-a=-a.
```

Perpendicularity requires $`u\cdot w=0`$:

```math
-a=0\quad\Longrightarrow\quad a=0.
```

<sub>Explanation: I compute the dot product with the unknown a and set it equal to zero; this gives a simple equation whose solution is a = 0.</sub>

### Step 4 – Check

```math
w=(2,-1,0),\qquad u\cdot w=1\cdot2+2\cdot(-1)+(-1)\cdot0=0. \ ✔
```

<sub>Explanation: with a = 0 the dot product is zero, so w is indeed perpendicular to u.</sub>

### Final Answer

```math
u\cdot v=-3\ (\text{not perpendicular, obtuse angle}),\qquad a=0,\ w=(2,-1,0)\perp u.
```

## 4. Verification and Consistency Checks

- **Angle between $`u`$ and $`v`$:** $`\|u\|=\sqrt6`$, $`\|v\|=\sqrt{14}`$, $`\cos\theta=\frac{-3}{\sqrt{84}}\approx-0.327`$, so $`\theta\approx109.1^\circ>90^\circ`$ — consistent with "obtuse". ✔
- **Uniqueness of $`a`$:** the equation $`-a=0`$ is linear with exactly one solution, so no other value of $`a`$ works. ✔
