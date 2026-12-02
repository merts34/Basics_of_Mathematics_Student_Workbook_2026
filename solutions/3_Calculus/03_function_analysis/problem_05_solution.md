# Problem 5. An Exponential Function with a Maximum

## 1. Problem Statement

Analyze the monotonicity and extrema of

```math
f(x)=xe^{-x}.
```

Also examine the behavior as $`x\to\infty`$ and explain how the limit affects the shape of the graph on the right-hand side.

**What we are looking for:** monotonicity, extrema, the limit at $`+\infty`$, and its effect on the graph.

## 2. Theoretical Background and Concepts

- Product and chain rules: $`(e^{-x})'=-e^{-x}`$.
- Exponentials dominate polynomials: $`\lim_{x\to\infty}\frac{x}{e^x}=0`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Derivative

```math
f'(x)=1\cdot e^{-x}+x\cdot(-e^{-x})=e^{-x}(1-x).
```

<sub>Explanation: product rule; the derivative of e to the −x is −e to the −x because of the inner function −x.</sub>

### Step 2 – Sign and monotonicity

$`e^{-x}>0`$, so the sign of $`f'`$ is the sign of $`1-x`$:

- $`x<1`$: $`f'>0`$ → increasing on $`(-\infty,1]`$;
- $`x>1`$: $`f'<0`$ → decreasing on $`[1,\infty)`$.

<sub>Explanation: the exponential factor is always positive, so only 1 − x decides the sign.</sub>

### Step 3 – Extremum

Global maximum at $`x=1`$:

```math
f(1)=\frac1e\approx0.368.
```

<sub>Explanation: the function rises until x = 1 and falls afterwards, so (1, 1/e) is the highest point of the graph.</sub>

### Step 4 – Behavior at the ends

```math
\lim_{x\to\infty}xe^{-x}=\lim_{x\to\infty}\frac{x}{e^x}=0,\qquad \lim_{x\to-\infty}xe^{-x}=-\infty.
```

So $`y=0`$ is a **horizontal asymptote on the right**. Since $`f(x)>0`$ for $`x>0`$, the graph approaches the $`x`$-axis **from above**: after the maximum it decreases towards $`0`$ but never reaches it. On the left, $`f`$ goes to $`-\infty`$ (because $`e^{-x}`$ grows and $`x<0`$). Zero: only $`x=0`$.

<sub>Explanation: eˣ grows much faster than x, so the fraction x/eˣ dies out. That makes the right part of the graph a long tail that sinks toward the x-axis from above.</sub>

### Sketch

```
   y
  0.37 +       * max (1, 1/e)
       |     /   '.
       |    /       '-._
  -----o---+--------------''''---___ x   y -> 0+ (asymptote y = 0)
       |0 /1
       | /
       |/
      /|    y -> -inf as x -> -inf
```

### Final Answer

$`f`$ increases on $`(-\infty,1]`$, decreases on $`[1,\infty)`$, global maximum $`f(1)=\frac1e`$. $`\lim_{x\to\infty}f(x)=0`$, so the right part of the graph approaches the asymptote $`y=0`$ from above; $`\lim_{x\to-\infty}f(x)=-\infty`$.

## 4. Verification and Consistency Checks

- $`f(0)=0`$, $`f(2)=2e^{-2}\approx0.271`$, $`f(5)\approx0.034`$, $`f(10)\approx0.00045`$ — falling towards $`0`$ after the maximum. ✔
- $`f''(x)=e^{-x}(x-2)`$; $`f''(1)=-e^{-1}<0`$ confirms the maximum (inflection at $`x=2`$). ✔
