# Exercise 5. Hyperbola and Asymptotes

## 1. Problem Statement

For

```math
\frac{x^2}{16}-\frac{y^2}{9}=1,
```

find the intercepts with the $`x`$-axis, the asymptotes, and make a sketch. Explain why the asymptotes describe the behavior of the curve far from the center.

**What we are looking for:** $`x`$-intercepts, asymptotes, a sketch, and an explanation of asymptotic behavior.

## 2. Theoretical Background and Concepts

- Canonical hyperbola $`\dfrac{x^2}{a^2}-\dfrac{y^2}{b^2}=1`$: center $`(0,0)`$, vertices $`(\pm a,0)`$, asymptotes $`y=\pm\dfrac bax`$, foci $`(\pm c,0)`$ with $`c^2=a^2+b^2`$.
- A line is an **asymptote** of a curve if the distance between them tends to $`0`$ as we move far away along the curve.

## 3. Detailed Step-by-Step Solution

### Step 1 – Parameters

```math
a^2=16\Rightarrow a=4,\qquad b^2=9\Rightarrow b=3.
```

<sub>Explanation: the denominators are a² and b², so a = 4 and b = 3.</sub>

### Step 2 – Intercepts with the $`x`$-axis

$`y=0`$: $`\frac{x^2}{16}=1\Rightarrow x=\pm4`$: vertices $`(\pm4,0)`$.
With the $`y`$-axis ($`x=0`$): $`-\frac{y^2}{9}=1`$ has no real solution — **no** $`y`$-intercepts.

<sub>Explanation: on the x-axis I get x = ±4. On the y-axis I'd need a negative square, which is impossible, so the curve never crosses the y-axis.</sub>

### Step 3 – Asymptotes

```math
y=\pm\frac34x.
```

<sub>Explanation: the asymptote slopes are b/a = 3/4 with both signs.</sub>

### Step 4 – Why asymptotes describe the far behavior

Solve for $`y`$ (upper right branch): $`y=\frac34\sqrt{x^2-16}`$. For large $`x`$:

```math
\frac34x-\frac34\sqrt{x^2-16}=\frac34\cdot\frac{x^2-(x^2-16)}{x+\sqrt{x^2-16}}=\frac34\cdot\frac{16}{x+\sqrt{x^2-16}}\ \xrightarrow[x\to\infty]{}\ 0.
```

So far from the center, the constant $`1`$ on the right side becomes negligible compared with $`\frac{x^2}{16}`$ and $`\frac{y^2}{9}`$, and the equation behaves like $`\frac{x^2}{16}-\frac{y^2}{9}=0`$, i.e. $`y=\pm\frac34x`$. The branches get closer and closer to these lines but never touch them.

<sub>Explanation: when x is huge, the "1" in the equation hardly matters, so the curve almost satisfies x²/16 = y²/9, which are exactly the two lines. The gap between the curve and the line shrinks to zero.</sub>

### Step 5 – Sketch

```
      \             y             /      asymptotes y = ±(3/4)x
        \           |           /
     .    \         |         /    .
        '.  \       |       /  .'
           '.\      |      /.'
  -------------o----+----o-------------  x     vertices (±4, 0)
           .'/      |      \'.
        .'  /       |       \  '.
     '    /         |         \    '
        /           |           \
```

### Final Answer

$`x`$-intercepts (vertices) $`(\pm4,0)`$; no $`y`$-intercepts; asymptotes $`y=\pm\frac34x`$. Far from the center the constant term becomes negligible, so the branches approach the asymptotes.

## 4. Verification and Consistency Checks

- **Vertex:** $`(4,0)`$: $`1-0=1`$ ✔.
- **Far point:** $`x=20`$: $`y=\frac34\sqrt{384}\approx14.70`$, while the asymptote gives $`15`$ — difference $`\approx0.30`$; at $`x=100`$: $`y\approx74.94`$ vs $`75`$ — difference $`\approx0.06`$, shrinking ✔.
- **Foci:** $`c=\sqrt{16+9}=5`$, so the foci are $`(\pm5,0)`$. For the vertex $`(4,0)`$ the distances to $`(-5,0)`$ and $`(5,0)`$ are $`9`$ and $`1`$, and their difference is $`8=2a`$ ✔ (the defining property of a hyperbola).
