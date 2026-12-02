# Exercise 10. Continuity of a Piecewise Function

## 1. Problem Statement

Find $`a`$ so that

```math
f(x)=\begin{cases}ax+1,&x<2,\\x^2-1,&x\ge2\end{cases}
```

is continuous at $`x=2`$. Explicitly compare the left-hand limit, right-hand limit, and function value.

**What we are looking for:** the value of $`a`$, with the three quantities compared.

## 2. Theoretical Background and Concepts

A function is **continuous at $`x_0`$** if three quantities exist and are equal:

```math
\lim_{x\to x_0^-}f(x)=\lim_{x\to x_0^+}f(x)=f(x_0).
```

Each piece is a polynomial (continuous on its own), so only the "gluing point" $`x=2`$ needs checking.

## 3. Detailed Step-by-Step Solution

### Step 1 – Function value

$`x=2`$ belongs to the second piece ($`x\ge2`$):

```math
f(2)=2^2-1=3.
```

<sub>Explanation: the inequality x ≥ 2 includes 2, so I use the formula x² − 1.</sub>

### Step 2 – Right-hand limit

```math
\lim_{x\to2^+}f(x)=\lim_{x\to2^+}(x^2-1)=3.
```

<sub>Explanation: to the right of 2 the function is x² − 1, which approaches 3.</sub>

### Step 3 – Left-hand limit

```math
\lim_{x\to2^-}f(x)=\lim_{x\to2^-}(ax+1)=2a+1.
```

<sub>Explanation: to the left of 2 the function is ax + 1, which approaches 2a + 1.</sub>

### Step 4 – Condition for continuity

```math
2a+1=3\quad\Longrightarrow\quad a=1.
```

<sub>Explanation: the left piece must arrive at the same height as the right piece, 3, so the graph has no jump.</sub>

### Step 5 – Comparison for $`a=1`$

| Quantity | Value |
|---|---|
| left-hand limit | $`2\cdot1+1=3`$ |
| right-hand limit | $`3`$ |
| $`f(2)`$ | $`3`$ |

All three are equal → $`f`$ is continuous at $`2`$. For any $`a\neq1`$ the left-hand limit $`2a+1\neq3`$ and the graph has a **jump** at $`x=2`$.

<sub>Explanation: with a = 1 all three numbers agree, so the two pieces connect without a gap.</sub>

### Final Answer

$`a=1`$. Then the left-hand limit, right-hand limit, and $`f(2)`$ are all equal to $`3`$.

## 4. Verification and Consistency Checks

- $`f(1.99)=1.99+1=2.99`$, $`f(2.01)=4.0401-1=3.0401`$ — both close to $`3`$. ✔
- Counterexample $`a=2`$: left limit $`5\neq3`$, jump of size 2. ✔
