# Problem 8. The Second Derivative

## 1. Problem Statement

For

```math
f(x)=x^4-4x^2
```

find the local extrema, intervals of convexity and concavity, and inflection points. Sketch the graph and mark all the identified features on it.

**What we are looking for:** extrema, convexity/concavity, inflection points, and a sketch.

## 2. Theoretical Background and Concepts

- Extrema from the sign of $`f'`$.
- $`f''>0`$ → **convex** (graph bends upward, like a cup); $`f''<0`$ → **concave** (bends downward).
- **Inflection point:** where $`f''`$ changes sign.

## 3. Detailed Step-by-Step Solution

### Step 1 – First derivative and critical points

```math
f'(x)=4x^3-8x=4x(x^2-2)=0\ \Longleftrightarrow\ x=0,\ \pm\sqrt2.
```

<sub>Explanation: I factor out 4x; the remaining factor x² − 2 vanishes at ±√2.</sub>

### Step 2 – Sign of $`f'`$ and extrema

| Interval | $`(-\infty,-\sqrt2)`$ | $`(-\sqrt2,0)`$ | $`(0,\sqrt2)`$ | $`(\sqrt2,\infty)`$ |
|---|---|---|---|---|
| $`f'`$ | $`-`$ | $`+`$ | $`-`$ | $`+`$ |
| $`f`$ | decreasing | increasing | decreasing | increasing |

- Local minima at $`x=\pm\sqrt2`$: $`f(\pm\sqrt2)=4-8=-4`$.
- Local maximum at $`x=0`$: $`f(0)=0`$.

<sub>Explanation: the function goes down, up, down, up, which gives two valleys at ±√2 (height −4) and a peak at 0 (height 0).</sub>

### Step 3 – Second derivative

```math
f''(x)=12x^2-8=0\ \Longleftrightarrow\ x^2=\tfrac23\ \Longleftrightarrow\ x=\pm\sqrt{\tfrac23}\approx\pm0.816.
```

<sub>Explanation: differentiating again gives 12x² − 8, which is zero at plus or minus the square root of 2/3.</sub>

### Step 4 – Convexity and inflection points

| Interval | $`(-\infty,-\sqrt{2/3})`$ | $`(-\sqrt{2/3},\sqrt{2/3})`$ | $`(\sqrt{2/3},\infty)`$ |
|---|---|---|---|
| $`f''`$ | $`+`$ | $`-`$ | $`+`$ |
| shape | convex | concave | convex |

Inflection points at $`x=\pm\sqrt{2/3}`$ with

```math
f\left(\pm\sqrt{\tfrac23}\right)=\tfrac49-\tfrac83=-\tfrac{20}{9}\approx-2.22.
```

<sub>Explanation: the graph bends upward on the outside parts and downward in the middle; the bending changes direction at ±0.816, where the height is −20/9.</sub>

### Step 5 – Sketch

```
          y
          |
  \       |       /
   \      0 max  /         zeros: x = 0, x = ±2
 --o\-----*-----/o-- x     (-2,0)   (0,0)   (2,0)
 -2  \   / \   /  2
      i /   \ i            i = inflection points (±0.816, -2.22)
       *     *             * = minima (±√2, -4)
```

<sub>Explanation: the graph is a "W": two valleys at (±√2, −4), a peak at the origin, inflection points between them, and it crosses the x-axis at −2, 0, 2.</sub>

### Final Answer

- Local minima $`f(\pm\sqrt2)=-4`$, local maximum $`f(0)=0`$.
- Convex on $`(-\infty,-\sqrt{2/3})`$ and $`(\sqrt{2/3},\infty)`$, concave on $`(-\sqrt{2/3},\sqrt{2/3})`$.
- Inflection points $`\left(\pm\sqrt{2/3},\,-\frac{20}{9}\right)`$.

## 4. Verification and Consistency Checks

- **Zeros:** $`x^4-4x^2=x^2(x^2-4)=0\Rightarrow x=0,\pm2`$; consistent with the minima lying between them. ✔
- **Second derivative test:** $`f''(0)=-8<0`$ (max), $`f''(\pm\sqrt2)=24-8=16>0`$ (min). ✔
- **Even function:** $`f(-x)=f(x)`$, so all features appear symmetrically. ✔
