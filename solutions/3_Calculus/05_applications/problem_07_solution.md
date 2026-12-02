# Problem 7. Exponential Growth

## 1. Problem Statement

Assume the model

```math
N(t)=N_0e^{kt},\qquad k>0.
```

1. Verify by differentiation that the model satisfies the relation $`N'(t)=kN(t)`$.
2. Find the population doubling time.
3. Explain why the doubling time does not depend on $`N_0`$.

**What we are looking for:** the check $`N'=kN`$, the doubling time $`T`$, and the explanation of its independence of $`N_0`$.

## 2. Theoretical Background and Concepts

- $`(e^{kt})'=ke^{kt}`$ (chain rule).
- **Doubling time** $`T`$: the time after which the population is twice as large, $`N(t+T)=2N(t)`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Verification of $`N'=kN`$

```math
N'(t)=N_0\cdot ke^{kt}=k\cdot N_0e^{kt}=kN(t). \ ✔
```

The growth rate is proportional to the current population size.

<sub>Explanation: differentiating e^(kt) brings down the factor k; the rest is exactly N(t), so the rate of growth is k times the current size.</sub>

### Step 2 – Doubling time

$`N(T)=2N_0`$:

```math
N_0e^{kT}=2N_0\ \Rightarrow\ e^{kT}=2\ \Rightarrow\ kT=\ln2\ \Rightarrow\ T=\frac{\ln2}{k}\approx\frac{0.693}{k}.
```

<sub>Explanation: I set the population equal to twice its start value, cancel N₀, and take the natural logarithm to solve for T.</sub>

### Step 3 – Why $`T`$ does not depend on $`N_0`$

In Step 2, $`N_0`$ **cancels** from both sides. More generally, from any moment $`t`$:

```math
\frac{N(t+T)}{N(t)}=\frac{N_0e^{k(t+T)}}{N_0e^{kt}}=e^{kT}=2.
```

Exponential growth multiplies the population by the **same factor** in equal time intervals, regardless of the current size: a small population and a large one double equally fast. Only the growth constant $`k`$ matters.

<sub>Explanation: the ratio between the population at two times only depends on the time difference, not on the starting amount, because N₀ cancels in the fraction.</sub>

### Final Answer

$`N'(t)=kN(t)`$ ✔; doubling time $`T=\frac{\ln2}{k}`$, independent of $`N_0`$ because $`N_0`$ cancels in $`N(t+T)/N(t)=e^{kT}`$.

## 4. Verification and Consistency Checks

- **Example $`k=0.1`$ per hour:** $`T=\frac{\ln2}{0.1}\approx6.93`$ h. With $`N_0=100`$: $`N(6.93)\approx100e^{0.693}=200`$ ✔; with $`N_0=5000`$: $`\approx10000`$ ✔ — same $`T`$.
- **Units:** $`k`$ in 1/time, so $`T=\ln2/k`$ is in time units. ✔
