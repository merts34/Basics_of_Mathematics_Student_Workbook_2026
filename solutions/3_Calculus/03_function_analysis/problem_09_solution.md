# Problem 9. An Oblique Asymptote

## 1. Problem Statement

Analyze the asymptotes of

```math
f(x)=\frac{x^2+1}{x-1}.
```

Perform polynomial division and explain why the remainder term vanishes for large $`\lvert x\rvert`$.

**What we are looking for:** the vertical and oblique asymptotes, via polynomial division.

## 2. Theoretical Background and Concepts

- Vertical asymptote: zero of the denominator where the numerator is nonzero.
- If $`f(x)=ax+b+r(x)`$ with $`r(x)\to0`$ as $`x\to\pm\infty`$, then $`y=ax+b`$ is an **oblique asymptote**. This happens when the degree of the numerator is exactly one more than that of the denominator.

## 3. Detailed Step-by-Step Solution

### Step 1 – Vertical asymptote

$`x=1`$: numerator $`2\neq0`$.
$`\lim_{x\to1^-}f(x)=-\infty`$, $`\lim_{x\to1^+}f(x)=+\infty`$.

<sub>Explanation: at x = 1 the denominator vanishes while the top equals 2, so the function blows up, with opposite signs on the two sides.</sub>

### Step 2 – Polynomial division

```math
x^2+1=(x-1)(x+1)+2\quad\Longrightarrow\quad f(x)=x+1+\frac{2}{x-1}.
```

<sub>Explanation: (x − 1)(x + 1) = x² − 1, which is 2 less than x² + 1; so the quotient is x + 1 and the remainder is 2.</sub>

### Step 3 – Oblique asymptote

```math
f(x)-(x+1)=\frac{2}{x-1}\ \xrightarrow[x\to\pm\infty]{}\ 0,
```

so $`y=x+1`$ is the oblique asymptote at both $`+\infty`$ and $`-\infty`$.

<sub>Explanation: the difference between f and the line x + 1 is 2/(x − 1), which becomes tiny when x is large, so the graph hugs the line.</sub>

### Step 4 – Why the remainder vanishes

The remainder term $`\frac{2}{x-1}`$ has a **constant numerator** and a denominator that grows without bound. For $`\lvert x\rvert`$ large it is as small as we like (e.g. $`0.002`$ at $`x=1001`$). Its sign also tells the position: for $`x\to+\infty`$ it is positive (graph **above** the asymptote), for $`x\to-\infty`$ negative (graph **below**).

<sub>Explanation: 2 divided by a huge number is almost zero; that's why only the linear part x + 1 matters far away.</sub>

### Final Answer

Vertical asymptote $`x=1`$; oblique asymptote $`y=x+1`$ (both directions), since $`f(x)=x+1+\frac{2}{x-1}`$ and $`\frac{2}{x-1}\to0`$. No horizontal asymptote.

## 4. Verification and Consistency Checks

- **Limits formula:** $`a=\lim\frac{f(x)}{x}=\lim\frac{x^2+1}{x^2-x}=1`$, $`b=\lim(f(x)-x)=\lim\frac{x+1}{x-1}=1`$. ✔
- **Numerics:** $`f(101)=\frac{10202}{100}=102.02`$ vs. line $`102`$ (difference $`0.02=\frac{2}{100}`$). ✔
