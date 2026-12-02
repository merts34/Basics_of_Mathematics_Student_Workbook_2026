# Exercise 1. Recognizing Curves from Canonical Form

## 1. Problem Statement

Recognize the curves

```math
x^2+y^2=9,\qquad \frac{x^2}{16}+\frac{y^2}{9}=1,\qquad y^2=8x,\qquad \frac{x^2}{9}-\frac{y^2}{4}=1.
```

For each one, identify the most important features and make a sketch. Explain which parts of the equation let you recognize the type of curve.

**What we are looking for:** the type of each curve, its key features (center/vertex, axes, intercepts, foci, asymptotes), a sketch, and the "signals" in the equation that reveal the type.

## 2. Theoretical Background and Concepts

Canonical forms of the basic conics (centered at the origin):

| Equation | Curve | Recognition signal |
|---|---|---|
| $`x^2+y^2=r^2`$ | circle, radius $`r`$ | both squares, **same** positive coefficients |
| $`\frac{x^2}{a^2}+\frac{y^2}{b^2}=1`$ | ellipse, semiaxes $`a,b`$ | both squares, **plus** sign, different denominators |
| $`y^2=2px`$ (or $`4cx`$) | parabola | **only one** variable squared, the other linear |
| $`\frac{x^2}{a^2}-\frac{y^2}{b^2}=1`$ | hyperbola | both squares with **opposite** signs |

Useful formulas: ellipse foci at $`(\pm c,0)`$ with $`c^2=a^2-b^2`$; hyperbola foci at $`(\pm c,0)`$ with $`c^2=a^2+b^2`$ and asymptotes $`y=\pm\frac bax`$; parabola $`y^2=4cx`$ has focus $`(c,0)`$ and directrix $`x=-c`$.

## 3. Detailed Step-by-Step Solution

### Curve 1: $`x^2+y^2=9`$ — circle

- Center $`(0,0)`$, radius $`r=\sqrt9=3`$.
- Intercepts: $`(\pm3,0)`$, $`(0,\pm3)`$.
- Signal: $`x^2`$ and $`y^2`$ with the same coefficient, added, equal to a positive constant.

<sub>Explanation: every point is at distance 3 from the origin, because x² + y² is the squared distance. Equal coefficients mean the same stretch in all directions, so it is a circle.</sub>

### Curve 2: $`\frac{x^2}{16}+\frac{y^2}{9}=1`$ — ellipse

- Center $`(0,0)`$; semiaxes $`a=4`$ (along $`x`$), $`b=3`$ (along $`y`$).
- Intercepts: $`(\pm4,0)`$, $`(0,\pm3)`$.
- Foci: $`c=\sqrt{16-9}=\sqrt7\approx2.65`$, so $`(\pm\sqrt7,0)`$.
- Signal: sum of two squares with **different** denominators → a circle stretched more along $`x`$.

<sub>Explanation: it looks like a circle equation, but x is divided by 16 and y by 9, so it reaches 4 in the x-direction and only 3 in the y-direction; it is an oval.</sub>

### Curve 3: $`y^2=8x`$ — parabola

- Vertex $`(0,0)`$; axis of symmetry: the $`x`$-axis; opens to the **right** (since $`x=\frac{y^2}{8}\ge0`$).
- $`4c=8\Rightarrow c=2`$: focus $`(2,0)`$, directrix $`x=-2`$.
- Points: $`x=2\Rightarrow y=\pm4`$.
- Signal: only $`y`$ is squared, $`x`$ appears linearly.

<sub>Explanation: only y is squared, so the curve is a parabola lying on its side. Because x must be non-negative, it opens to the right.</sub>

### Curve 4: $`\frac{x^2}{9}-\frac{y^2}{4}=1`$ — hyperbola

- Center $`(0,0)`$; $`a=3`$, $`b=2`$; vertices $`(\pm3,0)`$; no $`y`$-intercepts ($`-\frac{y^2}{4}=1`$ is impossible).
- Asymptotes: $`y=\pm\frac23x`$.
- Foci: $`c=\sqrt{9+4}=\sqrt{13}\approx3.61`$, so $`(\pm\sqrt{13},0)`$.
- Signal: two squares with **opposite signs**; the positive term ($`x^2`$) tells that the branches open left and right.

<sub>Explanation: the minus sign between the squares makes a hyperbola. Because the x² term is positive, x can't be between −3 and 3, so there are two branches, one left and one right.</sub>

### Sketches

```
   Circle x²+y²=9            Ellipse x²/16+y²/9=1
          y                            y
        3 +                          3 +
       .--+--.                    .----+----.
      /   |   \                  /     |     \
  -3 +----+----+ 3 x        -4  +------+------+ 4  x
      \   |   /                  \     |     /
       '--+--'                    '----+----'
       -3 +                         -3 +

   Parabola y²=8x             Hyperbola x²/9-y²/4=1
          y                     \     y     /   asymptotes
          |    .  (2,4)          \.   |   ./    y = ±(2/3)x
          | .                     |\  |  /|
  --------+--------- x        ----+-o-+-o-+---- x
          | '                     |/  |  \|   vertices (±3,0)
          |    '  (2,-4)         /'   |   '\
          |                     /     |     \
```

### Final Answer

| Equation | Type | Key features |
|---|---|---|
| $`x^2+y^2=9`$ | circle | center $`(0,0)`$, $`r=3`$ |
| $`\frac{x^2}{16}+\frac{y^2}{9}=1`$ | ellipse | $`a=4`$, $`b=3`$, foci $`(\pm\sqrt7,0)`$ |
| $`y^2=8x`$ | parabola | vertex $`(0,0)`$, opens right, focus $`(2,0)`$, directrix $`x=-2`$ |
| $`\frac{x^2}{9}-\frac{y^2}{4}=1`$ | hyperbola | vertices $`(\pm3,0)`$, asymptotes $`y=\pm\frac23x`$, foci $`(\pm\sqrt{13},0)`$ |

The type is recognized from which variables are squared and from the signs of the squared terms.

## 4. Verification and Consistency Checks

- Circle: $`(3,0)`$: $`9+0=9`$ ✔. Ellipse: $`(4,0)`$: $`1+0=1`$ ✔, $`(0,3)`$: $`0+1=1`$ ✔.
- Parabola: $`(2,4)`$: $`16=8\cdot2`$ ✔. Hyperbola: $`(3,0)`$: $`1-0=1`$ ✔.
- Hyperbola point far away: $`x=30`$ gives $`y=\pm2\sqrt{99}\approx\pm19.90`$, close to the asymptote value $`\frac23\cdot30=20`$ ✔.
