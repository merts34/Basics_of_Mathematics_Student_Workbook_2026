# Exercise 9. One-Sided Limits and an Asymptote

## 1. Problem Statement

Analyze the left-hand and right-hand limits of

```math
f(x)=\frac1{x-2}
```

as $`x\to2`$. Does the two-sided limit exist? Interpret the result on a sketch of the graph and identify the vertical asymptote.

**What we are looking for:** both one-sided limits, a decision on the two-sided limit, a sketch, and the vertical asymptote.

## 2. Theoretical Background and Concepts

- $`\lim_{x\to a^-}`$ uses $`x<a`$, $`\lim_{x\to a^+}`$ uses $`x>a`$.
- The two-sided limit exists (as a number) **only if** both one-sided limits exist and are equal.
- If a one-sided limit is $`\pm\infty`$, the line $`x=a`$ is a **vertical asymptote**.

## 3. Detailed Step-by-Step Solution

### Step 1 – Left-hand limit ($`x\to2^-`$)

For $`x<2`$, $`x-2`$ is a small **negative** number, so $`\frac{1}{x-2}`$ is a large negative number:

```math
\lim_{x\to2^-}\frac1{x-2}=-\infty.
```

<sub>Explanation: just left of 2, the denominator is a tiny negative number, and 1 divided by a tiny negative number is a huge negative number.</sub>

### Step 2 – Right-hand limit ($`x\to2^+`$)

For $`x>2`$, $`x-2`$ is a small **positive** number:

```math
\lim_{x\to2^+}\frac1{x-2}=+\infty.
```

<sub>Explanation: just right of 2, the denominator is tiny and positive, so the fraction is huge and positive.</sub>

### Step 3 – Two-sided limit

The one-sided limits are different ($`-\infty\neq+\infty`$), so **the two-sided limit does not exist** (not even as $`\infty`$).

<sub>Explanation: from the left the graph goes down, from the right it goes up, so there is no single value it approaches.</sub>

### Step 4 – Asymptotes and sketch

- **Vertical asymptote:** $`x=2`$.
- Also $`\lim_{x\to\pm\infty}\frac1{x-2}=0`$, so $`y=0`$ is a **horizontal asymptote**.
- The graph is the hyperbola $`y=\frac1x`$ shifted 2 units to the right.

```
        y            :
        |            :\        right branch: y -> +inf as x -> 2+
        |            : \
        |            :  '.
        |            :    '-._          y -> 0+ as x -> +inf
  ------+------------:--------'''----- x
  ._                 :2
    '-._  (y -> 0-)  :
        '.           :
          \          :         left branch: y -> -inf as x -> 2-
           \         :
                     :  x = 2 (vertical asymptote)
```

<sub>Explanation: the graph has two separate branches; near x = 2 the left branch dives down and the right branch shoots up, both hugging the line x = 2.</sub>

### Final Answer

```math
\lim_{x\to2^-}\frac1{x-2}=-\infty,\qquad \lim_{x\to2^+}\frac1{x-2}=+\infty.
```

The two-sided limit does not exist; $`x=2`$ is a vertical asymptote (and $`y=0`$ a horizontal one).

## 4. Verification and Consistency Checks

- $`f(1.99)=\frac{1}{-0.01}=-100`$, $`f(1.999)=-1000`$; $`f(2.01)=100`$, $`f(2.001)=1000`$. ✔
- $`f(102)=0.01`$, $`f(-98)=-0.01`$ — consistent with $`y=0`$ as a horizontal asymptote. ✔
