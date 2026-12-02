# Problem 8. Number of Requests Handled by a Server

## 1. Problem Statement

The rate at which requests arrive at a server during the first 5 minutes is described by the function

```math
r(t)=100+20t\quad[\text{requests/min}],\qquad 0\le t\le5.
```

1. Compute the total number of requests that arrived during this time.
2. Compute the average rate of incoming requests over this interval.
3. Compare the average rate with the values $`r(0)`$ and $`r(5)`$.

**What we are looking for:** total number of requests, average rate, and a comparison.

## 2. Theoretical Background and Concepts

- Total amount = integral of the rate: $`\displaystyle\text{Total}=\int_0^5r(t)\,dt`$.
- Average rate: $`\displaystyle\bar r=\frac{1}{5-0}\int_0^5r(t)\,dt`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Total number of requests

```math
\int_0^5(100+20t)\,dt=\left[100t+10t^2\right]_0^5=500+250=750\ \text{requests}.
```

<sub>Explanation: in a short interval Δt about r(t)·Δt requests arrive; adding over 5 minutes is the integral, which gives 750.</sub>

### Step 2 – Average rate

```math
\bar r=\frac{750}{5}=150\ \text{requests/min}.
```

<sub>Explanation: I divide the total by the length of the time interval.</sub>

### Step 3 – Comparison

$`r(0)=100`$, $`r(5)=200`$ requests/min. The average $`150`$ lies between them — and it is **exactly their mean** $`\frac{100+200}{2}`$, because the rate grows **linearly** (the graph of $`r`$ is a straight line, so the trapezoid's average height is the average of its ends). For a nonlinear rate this would generally not hold.

<sub>Explanation: since the rate increases at a constant pace, the average over time is halfway between the starting and ending rates.</sub>

### Final Answer

Total: $`750`$ requests. Average rate: $`150`$ requests/min, which lies between $`r(0)=100`$ and $`r(5)=200`$ and equals their arithmetic mean (linear rate).

## 4. Verification and Consistency Checks

- **Trapezoid area:** $`\frac{100+200}{2}\cdot5=750`$. ✔
- **Bounds:** $`100\cdot5=500\le750\le200\cdot5=1000`$. ✔
- **Units:** requests/min × min = requests. ✔
