# Problem 11. Volume of a Solid of Revolution

## 1. Problem Statement

The region under the graph

```math
y=\sqrt{x},\qquad x\in[0,4],
```

is rotated about the $`x`$-axis.

1. Construct the integral describing the volume using the disk method.
2. Compute the volume.
3. Explain where the factor $`\pi y^2`$ in the integral comes from.

**What we are looking for:** the volume integral, its value, and the origin of $`\pi y^2`$.

## 2. Theoretical Background and Concepts

- **Disk method:** rotating the region under $`y=f(x)\ge0`$ on $`[a,b]`$ about the $`x`$-axis gives
  $`\displaystyle V=\int_a^b\pi\,f(x)^2\,dx.`$
- Each cross-section perpendicular to the $`x`$-axis is a **disk** of radius $`f(x)`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – The integral

```math
V=\int_0^4\pi\left(\sqrt x\right)^2dx=\pi\int_0^4x\,dx.
```

<sub>Explanation: at each x the cross-section is a circle with radius √x, so its area is π times x.</sub>

### Step 2 – Computation

```math
V=\pi\left[\frac{x^2}{2}\right]_0^4=\pi\cdot8=8\pi\approx25.13.
```

<sub>Explanation: the integral of x from 0 to 4 is 8, so the volume is 8π.</sub>

### Step 3 – Origin of $`\pi y^2`$

Cut the solid into thin slices perpendicular to the $`x`$-axis, of thickness $`\Delta x`$. Each slice is approximately a **thin disk (coin)** whose radius is the height of the graph, $`y=\sqrt x`$. Its volume is

```math
\Delta V\approx(\text{area of disk})\cdot(\text{thickness})=\pi y^2\,\Delta x.
```

Adding all slices and letting $`\Delta x\to0`$ gives $`\int\pi y^2\,dx`$. So $`\pi y^2`$ is the **area of the circular cross-section**.

<sub>Explanation: rotating a vertical segment of length y around the axis creates a disk of radius y, whose area is πy²; stacking very thin disks builds the whole solid.</sub>

### Final Answer

```math
V=\pi\int_0^4x\,dx=8\pi\approx25.13.
```

The factor $`\pi y^2`$ is the area of the disk obtained by rotating a segment of height $`y`$ about the axis.

## 4. Verification and Consistency Checks

- **Comparison with a cylinder:** the solid fits inside a cylinder of radius $`2`$ and length $`4`$, volume $`\pi\cdot4\cdot4=16\pi`$. The paraboloid volume $`8\pi`$ is exactly half of it (a known property of paraboloids). ✔
- **Units:** (length)² × length = volume. ✔
