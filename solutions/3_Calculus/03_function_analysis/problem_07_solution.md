# Problem 7. A Trigonometric Function

## 1. Problem Statement

On $`[0,2\pi]`$, find the intervals of monotonicity and the extrema of

```math
f(x)=\sin x+\cos x.
```

Include the endpoints of the interval and compare the function values at the critical points and at the endpoints.

**What we are looking for:** monotonicity on $`[0,2\pi]`$, local and global extrema, including endpoints.

## 2. Theoretical Background and Concepts

- On a closed interval, the global extrema are among: critical points inside, and the endpoints (closed interval method).
- $`(\sin x)'=\cos x`$, $`(\cos x)'=-\sin x`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Critical points

```math
f'(x)=\cos x-\sin x=0\ \Longleftrightarrow\ \tan x=1\ \Longleftrightarrow\ x=\frac\pi4,\ \frac{5\pi}4\quad(x\in[0,2\pi]).
```

<sub>Explanation: the derivative is zero where sine equals cosine; on one full turn this happens at 45° and 225°.</sub>

### Step 2 – Sign chart

| Interval | $`[0,\frac\pi4)`$ | $`(\frac\pi4,\frac{5\pi}4)`$ | $`(\frac{5\pi}4,2\pi]`$ |
|---|---|---|---|
| test point | $`0`$: $`1-0=1`$ | $`\pi`$: $`-1-0=-1`$ | $`\frac{3\pi}2`$: $`0+1=1`$ |
| $`f'`$ | $`+`$ | $`-`$ | $`+`$ |
| $`f`$ | increasing | decreasing | increasing |

<sub>Explanation: I test one convenient angle in each interval to see the sign of cos x − sin x.</sub>

### Step 3 – Values at critical points and endpoints

| $`x`$ | $`0`$ | $`\frac\pi4`$ | $`\frac{5\pi}4`$ | $`2\pi`$ |
|---|---|---|---|---|
| $`f(x)`$ | $`1`$ | $`\sqrt2\approx1.414`$ | $`-\sqrt2\approx-1.414`$ | $`1`$ |

<sub>Explanation: at π/4 both sine and cosine equal √2/2, giving √2; at 5π/4 both equal −√2/2, giving −√2.</sub>

### Step 4 – Classification

- $`x=\frac\pi4`$: local and **global maximum** $`\sqrt2`$.
- $`x=\frac{5\pi}4`$: local and **global minimum** $`-\sqrt2`$.
- Endpoints: $`f(0)=1`$ is a local (endpoint) minimum (the function increases right after $`0`$); $`f(2\pi)=1`$ is a local (endpoint) maximum (the function increases up to $`2\pi`$). Neither endpoint is a global extremum, since $`-\sqrt2<1<\sqrt2`$.

<sub>Explanation: comparing all four values, √2 is the largest and −√2 the smallest; the endpoints have the middle value 1.</sub>

### Final Answer

On $`[0,2\pi]`$: increasing on $`[0,\frac\pi4]`$ and $`[\frac{5\pi}4,2\pi]`$, decreasing on $`[\frac\pi4,\frac{5\pi}4]`$. Global maximum $`f(\frac\pi4)=\sqrt2`$, global minimum $`f(\frac{5\pi}4)=-\sqrt2`$; endpoint values $`f(0)=f(2\pi)=1`$.

## 4. Verification and Consistency Checks

- **Amplitude form:** $`\sin x+\cos x=\sqrt2\sin\left(x+\frac\pi4\right)`$, whose maximum $`\sqrt2`$ occurs at $`x+\frac\pi4=\frac\pi2`$ ($`x=\frac\pi4`$) and minimum $`-\sqrt2`$ at $`x=\frac{5\pi}4`$. ✔
- $`f(\pi)=-1`$, between the extremes, on the decreasing part. ✔
