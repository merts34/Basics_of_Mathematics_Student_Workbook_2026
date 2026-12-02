# Problem 3. Recognizing Basic Antiderivatives

## 1. Problem Statement

Compute

```math
\int\left(2e^x+3\cos x-4\sin x\right)\,dx.
```

Match each term with a known derivative and verify the entire result with one differentiation.

**What we are looking for:** the antiderivative, with each term matched to a known derivative.

## 2. Theoretical Background and Concepts

Reading derivative rules backwards:

| Known derivative | Antiderivative |
|---|---|
| $`(e^x)'=e^x`$ | $`\int e^x\,dx=e^x+C`$ |
| $`(\sin x)'=\cos x`$ | $`\int\cos x\,dx=\sin x+C`$ |
| $`(\cos x)'=-\sin x`$ | $`\int\sin x\,dx=-\cos x+C`$ |

## 3. Detailed Step-by-Step Solution

### Step 1 – Term $`2e^x`$

$`\int2e^x\,dx=2e^x`$, since $`(e^x)'=e^x`$.

<sub>Explanation: eˣ is its own derivative, so it is also its own antiderivative.</sub>

### Step 2 – Term $`3\cos x`$

$`\int3\cos x\,dx=3\sin x`$, since $`(\sin x)'=\cos x`$.

<sub>Explanation: the function whose derivative is cos x is sin x.</sub>

### Step 3 – Term $`-4\sin x`$

$`\int(-4\sin x)\,dx=-4(-\cos x)=4\cos x`$, since $`(\cos x)'=-\sin x`$.

<sub>Explanation: the derivative of cos x is −sin x, so the antiderivative of sin x is −cos x; with the −4 in front the two minus signs cancel.</sub>

### Step 4 – Result

```math
\int\left(2e^x+3\cos x-4\sin x\right)dx=2e^x+3\sin x+4\cos x+C.
```

<sub>Explanation: I add the three pieces and one constant C.</sub>

### Step 5 – Verification (one differentiation)

```math
\left(2e^x+3\sin x+4\cos x+C\right)'=2e^x+3\cos x-4\sin x. \ ✔
```

<sub>Explanation: differentiating the result gives back the integrand, including the minus sign in front of 4 sin x.</sub>

### Final Answer

```math
\int\left(2e^x+3\cos x-4\sin x\right)dx=2e^x+3\sin x+4\cos x+C.
```

## 4. Verification and Consistency Checks

- Step 5 confirms the result. ✔
- **Common sign mistake avoided:** writing $`-4\cos x`$ would differentiate to $`+4\sin x`$, the wrong sign. ✔
- **Definite check:** $`\int_0^{\pi/2}(\dots)\,dx=\left[2e^x+3\sin x+4\cos x\right]_0^{\pi/2}=(2e^{\pi/2}+3)-(2+4)\approx6.621`$. ✔ (positive, plausible since $`2e^x`$ dominates).
