# Exercise 10. Paraboloids

## 1. Problem Statement

Compare

```math
z=x^2+y^2\qquad\text{and}\qquad z=x^2-y^2.
```

For each surface, describe the cross-sections $`x=0`$, $`y=0`$, and $`z=c`$, then make a qualitative sketch.

**What we are looking for:** the three families of cross-sections for each surface, sketches, and the resulting difference in shape.

## 2. Theoretical Background and Concepts

- $`z=x^2+y^2`$: **elliptic (here circular) paraboloid** — a "bowl".
- $`z=x^2-y^2`$: **hyperbolic paraboloid** — a "saddle".
- Cross-sections are obtained by fixing one variable and reading the curve in the remaining two.

## 3. Detailed Step-by-Step Solution

### Surface A: $`z=x^2+y^2`$

| Section | Equation | Curve |
|---|---|---|
| $`x=0`$ | $`z=y^2`$ | parabola opening **up** |
| $`y=0`$ | $`z=x^2`$ | parabola opening **up** |
| $`z=c`$ | $`x^2+y^2=c`$ | circle of radius $`\sqrt c`$ for $`c>0`$; point $`(0,0,0)`$ for $`c=0`$; **empty** for $`c<0`$ |

<sub>Explanation: both vertical sections are upward parabolas, and horizontal sections are circles that grow with height. Nothing exists below z = 0, so the surface is a bowl with its lowest point at the origin.</sub>

### Surface B: $`z=x^2-y^2`$

| Section | Equation | Curve |
|---|---|---|
| $`x=0`$ | $`z=-y^2`$ | parabola opening **down** |
| $`y=0`$ | $`z=x^2`$ | parabola opening **up** |
| $`z=c`$ | $`x^2-y^2=c`$ | hyperbola for $`c\neq0`$ (branches along $`x`$ if $`c>0`$, along $`y`$ if $`c<0`$); two lines $`y=\pm x`$ for $`c=0`$ |

<sub>Explanation: along the x-direction the surface goes up, along the y-direction it goes down. The origin is a saddle point: a minimum in one direction and a maximum in the other. Horizontal sections are hyperbolas, and at height 0 they degenerate into two crossing lines.</sub>

### Sketches (qualitative)

```
  A: z = x² + y²  (bowl)              B: z = x² - y²  (saddle)

        \           /                    up along x      down along y
         \         /                      \      z      /
          \  ___  /   <- circles z=c       \     |     /    ___
           \/   \/                          \    |    /   /     \
            \___/                        ----\---o---/---- (y)   \
              o  (0,0,0) lowest point         \  |  /       \_____/
                                               \ | /    seen along y:
                                                \|/     z = -y²
```

### Comparison

| | $`z=x^2+y^2`$ | $`z=x^2-y^2`$ |
|---|---|---|
| $`x=0`$ | $`z=y^2`$ (up) | $`z=-y^2`$ (down) |
| $`y=0`$ | $`z=x^2`$ (up) | $`z=x^2`$ (up) |
| $`z=c`$ | circles ($`c>0`$) | hyperbolas ($`c\neq0`$), lines ($`c=0`$) |
| Shape | bowl, minimum at origin | saddle, origin is a saddle point |

### Final Answer

$`z=x^2+y^2`$ is a bowl-shaped (circular) paraboloid: both vertical sections are upward parabolas, horizontal sections are circles. $`z=x^2-y^2`$ is a saddle (hyperbolic paraboloid): one vertical section opens up, the other down, and horizontal sections are hyperbolas (two crossing lines at $`z=0`$).

## 4. Verification and Consistency Checks

- **A:** $`(1,1,2)`$: $`1+1=2`$ ✔ lies on the circle $`x^2+y^2=2`$ at height 2.
- **B:** $`(2,1,3)`$: $`4-1=3`$ ✔ lies on the hyperbola $`x^2-y^2=3`$; $`(1,2,-3)`$: $`1-4=-3`$ ✔ lies on a hyperbola with branches along $`y`$.
- **B, saddle point:** along $`y=0`$ the origin is a minimum ($`z=x^2\ge0`$), along $`x=0`$ a maximum ($`z=-y^2\le0`$) ✔.
