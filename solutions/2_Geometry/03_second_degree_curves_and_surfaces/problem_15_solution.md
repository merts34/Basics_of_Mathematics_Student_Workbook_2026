# Exercise 15. Recognition and Sketch Without a Given Name

## 1. Problem Statement

Consider the two equations:

```math
4x^2+9y^2-8x+36y+4=0,
```

```math
4x^2+y^2=z^2.
```

For the first equation, reduce it to canonical form, recognize the curve, give its most important features, and make a sketch.

For the second equation, do not begin by using a ready-made name for the surface. First describe the cross-sections $`z=c`$ and the cross-sections by the planes $`x=0`$ and $`y=0`$, paying attention to the different scales along the axes. Only then identify the surface and make a sketch.

**What we are looking for:** (1) the canonical form, type and features of the curve, with a sketch; (2) the cross-sections of the surface, its identification, and a sketch.

## 2. Theoretical Background and Concepts

- **Completing the square** turns a general second-degree equation (without $`xy`$) into a shifted canonical form.
- **Cross-sections** reveal the shape of a surface: fix one variable and read the curve in the other two.

## 3. Detailed Step-by-Step Solution

### Part 1 – The curve $`4x^2+9y^2-8x+36y+4=0`$

**Step 1.1 – Grouping and factoring:**

```math
4(x^2-2x)+9(y^2+4y)=-4.
```

<sub>Explanation: I group x- and y-terms, take out the leading coefficients, and move the constant to the right.</sub>

**Step 1.2 – Completing the squares:**

```math
4\big[(x-1)^2-1\big]+9\big[(y+2)^2-4\big]=-4
```

```math
4(x-1)^2+9(y+2)^2=-4+4+36=36.
```

<sub>Explanation: completing the squares creates −4 and −36, which move to the right side: −4 + 4 + 36 = 36.</sub>

**Step 1.3 – Canonical form:**

```math
\frac{(x-1)^2}{9}+\frac{(y+2)^2}{4}=1.
```

<sub>Explanation: dividing by 36 gives the standard ellipse form.</sub>

**Step 1.4 – Features:**

- type: **ellipse**;
- center $`(1,-2)`$;
- semiaxes $`a=3`$ (horizontal), $`b=2`$ (vertical);
- vertices $`(4,-2)`$, $`(-2,-2)`$, $`(1,0)`$, $`(1,-4)`$;
- foci: $`c=\sqrt{9-4}=\sqrt5`$, at $`(1\pm\sqrt5,\ -2)`$.

<sub>Explanation: it is the ellipse x²/9 + y²/4 = 1 shifted so that its center is at (1, −2); it is wider than tall.</sub>

**Step 1.5 – Sketch:**

```
        y
        |
   -----+--------(1,0)--------------- x     the top vertex (1,0) touches the x-axis
        |      .---+---.
        |     /    |    \
        | (-2,-2)--o--(4,-2)                center o = (1,-2), a = 3 horizontally
        |     \    |    /
        |      '---+---'
        |        (1,-4)                     b = 2 vertically
```

### Part 2 – The surface $`4x^2+y^2=z^2`$

**Step 2.1 – Cross-sections $`z=c`$:**

```math
4x^2+y^2=c^2.
```

- $`c=0`$: only the point $`(0,0,0)`$.
- $`c\neq0`$: divide by $`c^2`$: $`\dfrac{x^2}{(c/2)^2}+\dfrac{y^2}{c^2}=1`$ — an **ellipse** with semiaxes $`\frac{|c|}{2}`$ along $`x`$ and $`|c|`$ along $`y`$. These ellipses grow **linearly** with $`|c|`$ and always keep the ratio $`1:2`$ (twice as long in the $`y`$-direction).

<sub>Explanation: horizontal slices are ellipses that get bigger in proportion to the height. Because x is multiplied by 4, the ellipse is half as wide in x as it is long in y.</sub>

**Step 2.2 – Cross-section $`x=0`$:**

```math
y^2=z^2\ \Rightarrow\ y=\pm z:
```

two lines through the origin with slopes $`\pm1`$ (at $`45^\circ`$).

<sub>Explanation: in the yz-plane I get two crossing lines with slope 1 and −1.</sub>

**Step 2.3 – Cross-section $`y=0`$:**

```math
4x^2=z^2\ \Rightarrow\ z=\pm2x:
```

two lines through the origin with slopes $`\pm2`$ (steeper).

<sub>Explanation: in the xz-plane the lines are steeper, slope ±2, because of the factor 4 in front of x². This is the different scale along the axes.</sub>

**Step 2.4 – Identification:**

Horizontal sections are ellipses growing linearly with $`|z|`$ from a single point, and vertical sections through the $`z`$-axis are pairs of lines through the vertex. This is an **elliptic cone** with vertex at the origin and axis $`Oz`$ (two nappes, for $`z>0`$ and $`z<0`$). It is "flattened": narrower in the $`x`$-direction ($`|x|=\frac{|z|}{2}`$) than in the $`y`$-direction ($`|y|=|z|`$).

<sub>Explanation: growing ellipses plus straight-line profiles through one point mean a cone. Since the slices are ellipses and not circles, it is an elliptic cone, squeezed in the x-direction.</sub>

**Step 2.5 – Sketch:**

```
   Section y=0 (xz-plane):        Section x=0 (yz-plane):      Section z=c:
        z                             z                           y
   \    |    /  z = ±2x          \    |    /   z = ±y          c  +
    \   |   /   (steep)           \   |   /    (45°)        .---+---.
     \  |  /                       \  |  /                 /    |    \
  ----\-|-/---- x               ----\-|-/----- y      ----+-----+-----+--- x
       \|/                           \|/              -c/2 \    |    / c/2
       /|\                           /|\                    '---+---'
                                                            -c  +
```

### Final Answer

1. $`\dfrac{(x-1)^2}{9}+\dfrac{(y+2)^2}{4}=1`$: an **ellipse** with center $`(1,-2)`$, semiaxes $`3`$ (horizontal) and $`2`$ (vertical), vertices $`(4,-2),(-2,-2),(1,0),(1,-4)`$, foci $`(1\pm\sqrt5,-2)`$.
2. $`4x^2+y^2=z^2`$: sections $`z=c`$ are ellipses with semiaxes $`\frac{|c|}{2}`$ and $`|c|`$; sections $`x=0`$ and $`y=0`$ are line pairs $`y=\pm z`$ and $`z=\pm2x`$. The surface is an **elliptic cone** with vertex at the origin and axis $`Oz`$, narrower along $`x`$.

## 4. Verification and Consistency Checks

- **Ellipse, vertex $`(4,-2)`$ in the original equation:** $`64+36-32-72+4=0`$ ✔. Vertex $`(1,0)`$: $`4+0-8+0+4=0`$ ✔.
- **Center check:** $`4+36-8-72+4=-36`$, consistent with the left side $`=4(x-1)^2+9(y+2)^2-36`$ ✔.
- **Cone:** $`(1,0,2)`$: $`4=4`$ ✔; $`(0,3,3)`$: $`9=9`$ ✔; $`(\frac12,1,\sqrt2)`$: $`1+1=2`$ ✔.
