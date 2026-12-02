# Problem 1. A Cubic Polynomial

## 1. Problem Statement

Analyze the monotonicity and extrema of

```math
f(x)=x^3-3x^2+2.
```

Sketch the graph based on the results and mark the critical points.

**What we are looking for:** intervals of increase/decrease, local extrema, and a sketch.

## 2. Theoretical Background and Concepts

- **Monotonicity test:** $`f'>0`$ on an interval → $`f`$ increasing; $`f'<0`$ → decreasing.
- **Critical points:** where $`f'(x)=0`$ (here $`f'`$ exists everywhere).
- **First-derivative test:** sign change $`+\to-`$ gives a local maximum, $`-\to+`$ a local minimum.

## 3. Detailed Step-by-Step Solution

### Step 1 – Derivative and critical points

```math
f'(x)=3x^2-6x=3x(x-2)=0\quad\Longleftrightarrow\quad x=0\ \text{or}\ x=2.
```

<sub>Explanation: I differentiate with the power rule and factor out 3x; the derivative is zero at 0 and 2.</sub>

### Step 2 – Sign chart of $`f'`$

| Interval | $`(-\infty,0)`$ | $`(0,2)`$ | $`(2,\infty)`$ |
|---|---|---|---|
| test point | $`-1`$: $`3(-1)(-3)=9`$ | $`1`$: $`3(1)(-1)=-3`$ | $`3`$: $`3(3)(1)=9`$ |
| sign of $`f'`$ | $`+`$ | $`-`$ | $`+`$ |
| $`f`$ | increasing | decreasing | increasing |

<sub>Explanation: I check one point in each interval; the sign tells whether the graph goes up or down there.</sub>

### Step 3 – Extrema

- $`x=0`$: $`+\to-`$ → **local maximum** $`f(0)=2`$.
- $`x=2`$: $`-\to+`$ → **local minimum** $`f(2)=8-12+2=-2`$.

<sub>Explanation: at 0 the graph stops rising and starts falling (a peak); at 2 it stops falling and starts rising (a valley).</sub>

### Step 4 – Additional points for the sketch

- Zeros: $`f(1)=0`$, so $`f(x)=(x-1)(x^2-2x-2)`$, zeros $`x=1`$ and $`x=1\pm\sqrt3\approx-0.73,\ 2.73`$.
- $`\lim_{x\to\pm\infty}f(x)=\pm\infty`$.
- Inflection point (extra): $`f''(x)=6x-6=0`$ at $`x=1`$, point $`(1,0)`$.

```
        y
     2  +      * max (0,2)
        |    /   \
        |   /     \
  ------+--o-------o---------o------ x      zeros: 1-√3, 1, 1+√3
        | /  -0.73  1 \     / 2.73
        |/             \   /
    -2  +               * min (2,-2)
       /|
```

<sub>Explanation: the graph comes from minus infinity, rises to the peak (0, 2), falls through (1, 0) to the valley (2, −2), and then rises to plus infinity.</sub>

### Final Answer

$`f`$ is increasing on $`(-\infty,0]`$ and $`[2,\infty)`$, decreasing on $`[0,2]`$; local maximum $`f(0)=2`$, local minimum $`f(2)=-2`$.

## 4. Verification and Consistency Checks

- $`f(-1)=-1-3+2=-2<f(0)=2`$ and $`f(1)=0<2`$: consistent with a maximum at $`0`$. ✔
- $`f(3)=27-27+2=2>f(2)=-2`$: consistent with a minimum at $`2`$. ✔
- Second derivative test: $`f''(0)=-6<0`$ (max), $`f''(2)=6>0`$ (min). ✔
