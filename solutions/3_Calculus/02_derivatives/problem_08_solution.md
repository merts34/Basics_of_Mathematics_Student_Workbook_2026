# Problem 8. Two Exponential Functions

## 1. Problem Statement

For

```math
f(x)=e^{2x-3}+5^x
```

compute the derivative. Explain why the factor $`2`$ appears in the first term and why $`\ln5`$ appears in the second.

**What we are looking for:** the derivative and the origin of both extra factors.

## 2. Theoretical Background and Concepts

- $`(e^u)'=e^u`$; with the chain rule: $`\big(e^{h(x)}\big)'=e^{h(x)}h'(x)`$.
- For a base $`a>0`$: $`a^x=e^{x\ln a}`$, hence $`(a^x)'=a^x\ln a`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – First term (chain rule)

```math
\left(e^{2x-3}\right)'=e^{2x-3}\cdot(2x-3)'=2e^{2x-3}.
```

<sub>Explanation: the exponent 2x − 3 is an inner function; its derivative 2 multiplies the result.</sub>

### Step 2 – Second term (change of base)

```math
5^x=e^{x\ln5}\quad\Longrightarrow\quad(5^x)'=e^{x\ln5}\cdot\ln5=5^x\ln5.
```

<sub>Explanation: I rewrite 5ˣ with base e. Then the exponent is x·ln 5, and its derivative is the constant ln 5.</sub>

### Step 3 – Result

```math
f'(x)=2e^{2x-3}+5^x\ln5.
```

<sub>Explanation: I add the derivatives of the two terms.</sub>

### Step 4 – Where the factors come from

- **Factor $`2`$:** comes from the **inner function** $`2x-3`$ — the exponent changes twice as fast as $`x`$ (chain rule).
- **Factor $`\ln5`$:** comes from the **base**: only $`e^x`$ is its own derivative; any other base $`a`$ grows at a rate proportional to $`a^x`$ with constant $`\ln a`$ ($`\ln e=1`$, which is why $`e`$ needs no extra factor).

Both are mechanisms of the chain rule (after writing $`5^x=e^{x\ln5}`$), but the first comes from the exponent, the second from the base.

<sub>Explanation: the 2 appears because the exponent is 2x − 3, not just x; the ln 5 appears because the base is 5, not e. Both come from writing the function as e to some inner expression.</sub>

### Final Answer

```math
f'(x)=2e^{2x-3}+5^x\ln5.
```

## 4. Verification and Consistency Checks

- **At $`x=0`$:** $`f'(0)=2e^{-3}+\ln5\approx0.0996+1.6094=1.7090`$. Difference quotient with $`h=0.0001`$: $`\frac{f(0.0001)-f(0)}{0.0001}\approx1.709`$. ✔
- **Special case:** for base $`e`$, the formula $`(a^x)'=a^x\ln a`$ gives $`e^x\cdot1`$, consistent with $`(e^x)'=e^x`$. ✔
