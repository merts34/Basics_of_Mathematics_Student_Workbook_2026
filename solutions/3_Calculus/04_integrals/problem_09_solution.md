# Problem 9. Definite Integral and Geometric Area

## 1. Problem Statement

Compute

```math
\int_{-1}^{2}x\,dx.
```

Then separately compute the areas of the parts of the graph below and above the $`x`$-axis and explain the difference between the definite integral and geometric area.

**What we are looking for:** the definite integral, the two geometric areas, and the difference between signed integral and area.

## 2. Theoretical Background and Concepts

- **Fundamental theorem:** $`\int_a^bf(x)\,dx=F(b)-F(a)`$.
- The definite integral is a **signed** quantity: regions below the $`x`$-axis count negatively.
- Geometric area is always $`\ge0`$: $`\text{Area}=\int_a^b\lvert f(x)\rvert\,dx`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – The definite integral

```math
\int_{-1}^{2}x\,dx=\left[\frac{x^2}{2}\right]_{-1}^{2}=\frac42-\frac12=\frac32.
```

<sub>Explanation: the antiderivative of x is x²/2; I subtract its value at −1 from its value at 2.</sub>

### Step 2 – Part below the axis ($`-1\le x\le0`$)

Triangle with vertices $`(-1,0),(0,0),(-1,-1)`$:

```math
A_-=\tfrac12\cdot1\cdot1=\tfrac12,\qquad \int_{-1}^0x\,dx=-\tfrac12.
```

<sub>Explanation: between −1 and 0 the line y = x is below the axis, forming a small triangle with area ½; the integral counts it as −½.</sub>

### Step 3 – Part above the axis ($`0\le x\le2`$)

Triangle with vertices $`(0,0),(2,0),(2,2)`$:

```math
A_+=\tfrac12\cdot2\cdot2=2,\qquad \int_0^2x\,dx=2.
```

<sub>Explanation: between 0 and 2 the line is above the axis, forming a triangle with area 2.</sub>

### Step 4 – Comparison

```math
\int_{-1}^2x\,dx=2-\tfrac12=\tfrac32,\qquad \text{total geometric area}=2+\tfrac12=\tfrac52.
```

The integral **subtracts** the area below the axis (signed accumulation), while the geometric area **adds** both parts. They coincide only when the function does not change sign.

<sub>Explanation: the integral treats the part below the axis as negative, so it partly cancels the part above. The real area counts both triangles as positive.</sub>

### Final Answer

```math
\int_{-1}^2x\,dx=\frac32,\qquad A_-=\frac12,\qquad A_+=2,\qquad \text{area}=\frac52.
```

## 4. Verification and Consistency Checks

- $`A_+-A_-=2-\tfrac12=\tfrac32`$ equals the integral. ✔
- $`\int_{-1}^2\lvert x\rvert\,dx=\int_{-1}^0(-x)dx+\int_0^2x\,dx=\tfrac12+2=\tfrac52`$ equals the area. ✔
