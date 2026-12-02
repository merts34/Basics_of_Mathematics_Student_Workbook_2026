# Problem 13. A Logarithm and an Asymptote

## 1. Problem Statement

Perform a complete analysis of

```math
f(x)=\frac{\ln x}{x},\qquad x>0.
```

Find the maximum and the behavior at the ends of the domain. Explain which information is necessary for a correct sketch.

**What we are looking for:** domain, zero, sign, limits at both ends, monotonicity, maximum, convexity, and the key information for a sketch.

## 2. Theoretical Background and Concepts

- Quotient rule; $`(\ln x)'=\frac1x`$.
- $`\lim_{x\to\infty}\frac{\ln x}{x}=0`$ (logarithms grow slower than any positive power).

## 3. Detailed Step-by-Step Solution

### Step 1 – Domain, zero, sign

$`D_f=(0,\infty)`$; $`f(x)=0\iff\ln x=0\iff x=1`$; $`f<0`$ on $`(0,1)`$, $`f>0`$ on $`(1,\infty)`$.

<sub>Explanation: the sign of f is the sign of ln x, because x is positive.</sub>

### Step 2 – Limits at the ends

```math
\lim_{x\to0^+}\frac{\ln x}{x}=\frac{-\infty}{0^+}=-\infty,\qquad \lim_{x\to\infty}\frac{\ln x}{x}=0.
```

Vertical asymptote $`x=0`$, horizontal asymptote $`y=0`$ (approached from above).

<sub>Explanation: near 0 a very negative number is divided by a tiny positive number, giving minus infinity; far right, x grows much faster than ln x, so the fraction goes to 0.</sub>

### Step 3 – Derivative and maximum

```math
f'(x)=\frac{\frac1x\cdot x-\ln x}{x^2}=\frac{1-\ln x}{x^2}.
```

$`f'>0`$ for $`x<e`$, $`f'<0`$ for $`x>e`$ → increasing on $`(0,e]`$, decreasing on $`[e,\infty)`$; **global maximum**

```math
f(e)=\frac1e\approx0.368.
```

<sub>Explanation: the derivative is positive until ln x = 1, i.e. x = e, and negative afterwards, so the highest point is at x = e.</sub>

### Step 4 – Convexity

```math
f''(x)=\frac{2\ln x-3}{x^3}.
```

$`f''<0`$ on $`(0,e^{3/2})`$ (concave), $`f''>0`$ on $`(e^{3/2},\infty)`$ (convex); inflection point at $`x=e^{3/2}\approx4.48`$, $`f\approx\frac{3}{2e^{3/2}}\approx0.335`$.

<sub>Explanation: the graph bends downward until about x = 4.48, then bends upward while flattening toward the axis.</sub>

### Step 5 – Information necessary for a correct sketch

1. **Domain** $`x>0`$ — no graph on the left.
2. **Left end** $`-\infty`$ — vertical asymptote at $`x=0`$.
3. **Zero** at $`x=1`$ and sign change there.
4. **Maximum** $`(e,\frac1e)`$.
5. **Right end** $`\to0^+`$ — the graph stays **above** the axis and approaches it (does not cross again).

Without item 5 one might draw the graph falling below the axis after the maximum; without item 2 one might start the graph at a finite point.

```
   y
  1/e +       .*-.  max (e, 1/e)
      |     .'    '-._ i (4.48, 0.335)
  ----+---o'-----------'''----...___ x   y -> 0+
      |   1
      | .'
      |/
      |  x = 0: y -> -inf
```

<sub>Explanation: the graph comes up from minus infinity near the y-axis, crosses at x = 1, peaks at (e, 1/e), and then slowly sinks toward the x-axis without crossing it.</sub>

### Final Answer

$`f`$ is increasing on $`(0,e]`$, decreasing on $`[e,\infty)`$, with global maximum $`f(e)=\frac1e`$; zero at $`x=1`$; $`f\to-\infty`$ as $`x\to0^+`$ and $`f\to0^+`$ as $`x\to\infty`$; inflection at $`x=e^{3/2}`$.

## 4. Verification and Consistency Checks

- $`f(e^2)=\frac{2}{e^2}\approx0.271<\frac1e`$, $`f(10)\approx0.230`$, $`f(100)\approx0.046`$ — decreasing towards $`0`$. ✔
- $`f(0.5)=\frac{-0.693}{0.5}\approx-1.386<0`$ — negative before $`1`$. ✔
