# Problem 15. Find the Error in the Monotonicity Analysis

## 1. Problem Statement

For the function

```math
f(x)=x^3-3x
```

the derivative was correctly computed as

```math
f'(x)=3(x-1)(x+1).
```

However, a student wrote the following conclusion:

> The derivative is positive between its zeros and negative outside them. Therefore, the function is decreasing on $`(-\infty,-1)\cup(1,\infty)`$, increasing on $`(-1,1)`$, has a local minimum at $`x=-1`$, and a local maximum at $`x=1`$.

1. Without differentiating again, explain why merely identifying the zeros of the derivative does not justify the stated sign chart, and find the error in the student's reasoning.
2. Construct the correct sign chart for $`f'(x)`$.
3. Give the correct intervals of monotonicity and the character of the extrema.
4. In each of the three intervals, choose one simple test point and show that the sign of the derivative confirms your classification.

**What we are looking for:** the error, the correct sign chart, correct monotonicity and extrema, and test-point checks.

## 2. Theoretical Background and Concepts

- Zeros of $`f'`$ only show **where** the sign **may** change; they say nothing about **which** sign is on which side.
- $`3(x-1)(x+1)=3x^2-3`$ is an **upward** parabola (positive leading coefficient): positive **outside** its zeros, negative **between** them.

## 3. Detailed Step-by-Step Solution

### Step 1 – The error

Knowing that $`f'(-1)=f'(1)=0`$ only splits the line into three intervals. The signs must be determined separately (by a test point or by the shape of $`f'`$). The student **guessed the signs and got them reversed**: for an upward parabola $`3(x^2-1)`$ the values between the zeros are negative (e.g. at $`0`$ it is $`-3`$), not positive. As a consequence, all conclusions — monotonicity and the type of both extrema — are swapped.

<sub>Explanation: finding where the derivative is zero is only half the work; the student never checked the sign in each interval and simply assumed the wrong one.</sub>

### Step 2 – Correct sign chart

| Interval | $`(-\infty,-1)`$ | $`(-1,1)`$ | $`(1,\infty)`$ |
|---|---|---|---|
| $`x-1`$ | $`-`$ | $`-`$ | $`+`$ |
| $`x+1`$ | $`-`$ | $`+`$ | $`+`$ |
| $`f'(x)=3(x-1)(x+1)`$ | $`+`$ | $`-`$ | $`+`$ |

<sub>Explanation: I check the sign of each factor; two negatives make a positive, one negative makes a negative.</sub>

### Step 3 – Correct monotonicity and extrema

- increasing on $`(-\infty,-1]`$ and $`[1,\infty)`$, decreasing on $`[-1,1]`$;
- $`x=-1`$: $`+\to-`$ → **local maximum** $`f(-1)=-1+3=2`$;
- $`x=1`$: $`-\to+`$ → **local minimum** $`f(1)=1-3=-2`$.

<sub>Explanation: with the correct signs, the graph rises, falls, then rises; the peak is at −1 and the valley at 1, the opposite of what the student wrote.</sub>

### Step 4 – Test points

| Interval | test point | $`f'`$ | conclusion |
|---|---|---|---|
| $`(-\infty,-1)`$ | $`x=-2`$ | $`3(-3)(-1)=9>0`$ | increasing ✔ |
| $`(-1,1)`$ | $`x=0`$ | $`3(-1)(1)=-3<0`$ | decreasing ✔ |
| $`(1,\infty)`$ | $`x=2`$ | $`3(1)(3)=9>0`$ | increasing ✔ |

<sub>Explanation: plugging one simple number into the derivative in each interval confirms the signs from the chart.</sub>

### Final Answer

The student reversed the signs of $`f'`$. Correctly: $`f'>0`$ on $`(-\infty,-1)`$ and $`(1,\infty)`$, $`f'<0`$ on $`(-1,1)`$; $`f`$ increases on $`(-\infty,-1]`$ and $`[1,\infty)`$, decreases on $`[-1,1]`$; local maximum $`f(-1)=2`$, local minimum $`f(1)=-2`$.

## 4. Verification and Consistency Checks

- **Function values:** $`f(-2)=-2<f(-1)=2>f(0)=0`$ ✔ (max at $`-1`$); $`f(0)=0>f(1)=-2<f(2)=2`$ ✔ (min at $`1`$).
- **End behavior:** $`x^3`$ dominates, so $`f\to+\infty`$ as $`x\to+\infty`$ — the function must be increasing for large $`x`$, which contradicts the student's claim and agrees with the correction. ✔
