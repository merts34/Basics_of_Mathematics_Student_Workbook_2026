# Problem 3. A Rational Function

## 1. Problem Statement

Analyze the domain, zeros, asymptotes, and monotonicity of

```math
f(x)=\frac{x+1}{x-2}.
```

Finally, sketch a graph consistent with all the information obtained.

**What we are looking for:** domain, zeros, asymptotes, monotonicity, and a sketch.

## 2. Theoretical Background and Concepts

- Vertical asymptote where the denominator is $`0`$ and the numerator is not.
- Horizontal asymptote from $`\lim_{x\to\pm\infty}f(x)`$.
- Monotonicity from the sign of $`f'`$, studied **separately** on each interval of the domain.

## 3. Detailed Step-by-Step Solution

### Step 1 – Domain

$`D_f=\mathbb R\setminus\{2\}`$.

<sub>Explanation: the denominator x − 2 cannot be zero.</sub>

### Step 2 – Zeros and $`y`$-intercept

$`f(x)=0\iff x+1=0\iff x=-1`$. Also $`f(0)=-\frac12`$.

<sub>Explanation: a fraction is zero when its numerator is zero.</sub>

### Step 3 – Asymptotes

- **Vertical $`x=2`$:** $`\lim_{x\to2^-}f(x)=\frac{3}{0^-}=-\infty`$, $`\lim_{x\to2^+}f(x)=+\infty`$.
- **Horizontal $`y=1`$:** $`\lim_{x\to\pm\infty}\frac{x+1}{x-2}=\lim\frac{1+\frac1x}{1-\frac2x}=1`$.

<sub>Explanation: near x = 2 the numerator is about 3 while the denominator is a tiny number, so the function blows up; far away it behaves like x/x = 1.</sub>

### Step 4 – Monotonicity

```math
f'(x)=\frac{1\cdot(x-2)-(x+1)\cdot1}{(x-2)^2}=\frac{-3}{(x-2)^2}<0.
```

$`f`$ is **decreasing on $`(-\infty,2)`$ and on $`(2,\infty)`$** separately; no extrema. (It is not decreasing on the whole domain: $`f(1)=-2<f(3)=4`$.)

<sub>Explanation: the derivative is always negative, so on each piece the graph goes down. The jump at the asymptote means I can't say it decreases across x = 2.</sub>

### Step 5 – Sketch

```
                y        x = 2
                |          :  \
                |          :   \         right branch: from +inf down to y = 1
                |          :    '._
   y = 1 - - - -|- - - - - : - - - '''---------
   ------------'''---.     :
   left branch   '.  |     :
  ------------------o+-----:---------------- x
                  -1 |'.   :
                     |  \  (0, -1/2)
                     |   \ :
                     |    \:  left branch: down to -inf as x -> 2-
```

The left branch decreases from just below $`y=1`$ (as $`x\to-\infty`$) through $`(-1,0)`$ and $`(0,-\tfrac12)`$ down to $`-\infty`$; the right branch decreases from $`+\infty`$ towards $`y=1`$ from above.

<sub>Explanation: the graph is a hyperbola with centre (2, 1): one branch lower-left, one branch upper-right, both falling.</sub>

### Final Answer

$`D_f=\mathbb R\setminus\{2\}`$; zero at $`x=-1`$; vertical asymptote $`x=2`$, horizontal asymptote $`y=1`$; $`f'(x)=-\frac{3}{(x-2)^2}<0`$, so $`f`$ is decreasing on $`(-\infty,2)`$ and on $`(2,\infty)`$, with no extrema.

## 4. Verification and Consistency Checks

- **Rewriting:** $`f(x)=1+\frac{3}{x-2}`$ — a shifted hyperbola $`\frac3x`$, confirming both asymptotes and the decreasing branches. ✔
- **Values:** $`f(-4)=\frac{-3}{-6}=\frac12<1`$, $`f(5)=2>1`$ — below the asymptote on the left, above on the right. ✔
