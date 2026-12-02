# Exercise 3. Ellipse

## 1. Problem Statement

For

```math
\frac{x^2}{25}+\frac{y^2}{9}=1,
```

find the semiaxis lengths, the intercepts with the coordinate axes, and make a sketch. Explain along which axis the ellipse is more stretched and how this is visible in the equation.

**What we are looking for:** semiaxes, intercepts, a sketch, and the direction of greater stretching.

## 2. Theoretical Background and Concepts

- Canonical ellipse: $`\dfrac{x^2}{a^2}+\dfrac{y^2}{b^2}=1`$, center $`(0,0)`$, semiaxes $`a`$ (along $`x`$) and $`b`$ (along $`y`$).
- Intercepts: setting $`y=0`$ gives $`x=\pm a`$; setting $`x=0`$ gives $`y=\pm b`$.
- The larger of $`a,b`$ is the **major** semiaxis.

## 3. Detailed Step-by-Step Solution

### Step 1 – Semiaxes

```math
a^2=25\Rightarrow a=5,\qquad b^2=9\Rightarrow b=3.
```

<sub>Explanation: the denominators are the squares of the semiaxes, so I take their square roots.</sub>

### Step 2 – Intercepts

- With the $`x`$-axis ($`y=0`$): $`\frac{x^2}{25}=1\Rightarrow x=\pm5`$: points $`(\pm5,0)`$.
- With the $`y`$-axis ($`x=0`$): $`\frac{y^2}{9}=1\Rightarrow y=\pm3`$: points $`(0,\pm3)`$.

<sub>Explanation: on the x-axis y is zero, so x² must be 25; on the y-axis x is zero, so y² must be 9.</sub>

### Step 3 – Which axis is more stretched

Since $`a=5>b=3`$, the ellipse is more stretched along the **$`x`$-axis** (major axis horizontal, length $`2a=10`$; minor axis vertical, length $`2b=6`$). In the equation this is visible from the **larger denominator under $`x^2`$**: $`x`$ can grow up to $`5`$ before the left side reaches $`1`$, but $`y`$ only up to $`3`$.

Foci (extra): $`c=\sqrt{25-9}=4`$, so $`(\pm4,0)`$ — also on the $`x`$-axis, the long axis.

<sub>Explanation: the bigger number is under x², which lets x go further from the center, so the ellipse is wider than it is tall.</sub>

### Step 4 – Sketch

```
                 y
              3  +
          .------+------.
        /        |        \
  -5  +----------+----------+  5   x
        \   F1   |   F2   /        foci F1,F2 = (±4, 0)
          '------+------'
             -3  +
```

### Final Answer

Semiaxes $`a=5`$ (along $`x`$), $`b=3`$ (along $`y`$); intercepts $`(\pm5,0)`$ and $`(0,\pm3)`$. The ellipse is more stretched along the $`x`$-axis, because the larger denominator ($`25`$) is under $`x^2`$.

## 4. Verification and Consistency Checks

- **Intercepts:** $`(5,0)`$: $`1+0=1`$ ✔; $`(0,-3)`$: $`0+1=1`$ ✔.
- **Another point:** $`x=4`$: $`\frac{16}{25}+\frac{y^2}{9}=1\Rightarrow y=\pm\frac95`$; check $`\frac{16}{25}+\frac{81/25}{9}=\frac{16}{25}+\frac{9}{25}=1`$ ✔.
- **Focal property:** for $`(0,3)`$, distances to the foci are $`\sqrt{16+9}=5`$ each, total $`10=2a`$ ✔.
