# Problem 2. Powers, Roots, and the Domain

## 1. Problem Statement

For

```math
f(x)=2\sqrt{x}-\frac{3}{x^2}+x^{3/2}
```

1. rewrite the function using powers,
2. determine the domain,
3. compute the derivative,
4. compare the domain of the function with the domain of its derivative.

**What we are looking for:** the power form, the domain of $`f`$, the derivative $`f'`$, and the domain of $`f'`$.

## 2. Theoretical Background and Concepts

- $`\sqrt x=x^{1/2}`$, $`\frac{1}{x^2}=x^{-2}`$; the power rule $`(x^r)'=rx^{r-1}`$ holds for any real $`r`$ (where the power is defined).
- Domain restrictions: square roots need $`x\ge0`$, division needs a nonzero denominator.

## 3. Detailed Step-by-Step Solution

### Step 1 – Powers

```math
f(x)=2x^{1/2}-3x^{-2}+x^{3/2}.
```

<sub>Explanation: a square root is the power ½, and 1 over x² is x to the power −2; now every term has the form constant times a power.</sub>

### Step 2 – Domain of $`f`$

- $`x^{1/2}`$ and $`x^{3/2}`$ require $`x\ge0`$;
- $`x^{-2}`$ requires $`x\neq0`$.

Together: $`D_f=(0,\infty)`$.

<sub>Explanation: the roots forbid negative numbers and the fraction forbids zero, so only positive x are allowed.</sub>

### Step 3 – Derivative

```math
f'(x)=2\cdot\tfrac12x^{-1/2}-3\cdot(-2)x^{-3}+\tfrac32x^{1/2}=x^{-1/2}+6x^{-3}+\tfrac32x^{1/2}
```

```math
f'(x)=\frac{1}{\sqrt x}+\frac{6}{x^3}+\frac32\sqrt x.
```

<sub>Explanation: I apply the power rule to each term: ½ times 2 gives 1, −2 times −3 gives +6, and 3/2 stays in front of x to the power ½.</sub>

### Step 4 – Domain of $`f'`$

- $`\frac{1}{\sqrt x}`$: needs $`x>0`$;
- $`\frac{6}{x^3}`$: needs $`x\neq0`$;
- $`\sqrt x`$: needs $`x\ge0`$.

So $`D_{f'}=(0,\infty)=D_f`$. Here the domains coincide because $`f`$ is already undefined at $`0`$. Note that in general the derivative can have a **smaller** domain: e.g. $`\sqrt x`$ is defined at $`0`$, but its derivative $`\frac{1}{2\sqrt x}`$ is not.

<sub>Explanation: the derivative has the same restrictions: only positive x. In this problem nothing is lost, but for √x alone the point 0 would be lost in the derivative.</sub>

### Final Answer

```math
f(x)=2x^{1/2}-3x^{-2}+x^{3/2},\quad D_f=(0,\infty),\quad f'(x)=x^{-1/2}+6x^{-3}+\tfrac32x^{1/2},\quad D_{f'}=(0,\infty).
```

## 4. Verification and Consistency Checks

- **At $`x=1`$:** $`f'(1)=1+6+1.5=8.5`$. Difference quotient with $`h=0.001`$: $`f(1)=2-3+1=0`$, $`f(1.001)\approx0.0085`$ → slope $`\approx8.5`$. ✔
- **Units of the powers:** each exponent decreased by exactly 1: $`\tfrac12\to-\tfrac12`$, $`-2\to-3`$, $`\tfrac32\to\tfrac12`$. ✔
