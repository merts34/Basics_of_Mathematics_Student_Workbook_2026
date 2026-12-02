# Exercise 11. Decomposition into Parallel and Perpendicular Components

## 1. Problem Statement

Decompose $`u=(3,4)`$ into components parallel and perpendicular to $`v=(1,2)`$. Check

```math
u=u_{\parallel}+u_{\perp},\qquad u_{\perp}\cdot v=0.
```

Explain why these are two independent checks of correctness.

**What we are looking for:** the vectors $`u_\parallel`$ and $`u_\perp`$, both checks, and why each check catches different errors.

## 2. Theoretical Background and Concepts

- Parallel component (projection): $`u_\parallel=\mathrm{proj}_vu=\dfrac{u\cdot v}{v\cdot v}\,v`$.
- Perpendicular component: $`u_\perp=u-u_\parallel`$.
- The decomposition is **unique**: $`u_\parallel`$ must be a multiple of $`v`$ and $`u_\perp`$ must be perpendicular to $`v`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Dot products

```math
u\cdot v=3\cdot1+4\cdot2=11,\qquad v\cdot v=1+4=5.
```

<sub>Explanation: these two numbers are all I need for the projection formula.</sub>

### Step 2 – Parallel component

```math
u_\parallel=\frac{11}{5}(1,2)=\left(\frac{11}{5},\ \frac{22}{5}\right)=(2.2,\ 4.4).
```

<sub>Explanation: the parallel part is 11/5 copies of v, so it lies on the line of v.</sub>

### Step 3 – Perpendicular component

```math
u_\perp=u-u_\parallel=\left(3-\frac{11}{5},\ 4-\frac{22}{5}\right)=\left(\frac45,\ -\frac25\right)=(0.8,\ -0.4).
```

<sub>Explanation: what remains after removing the parallel part is the perpendicular part.</sub>

### Step 4 – Check 1: the sum

```math
u_\parallel+u_\perp=\left(\frac{11}{5}+\frac45,\ \frac{22}{5}-\frac25\right)=\left(\frac{15}{5},\frac{20}{5}\right)=(3,4)=u. \ ✔
```

<sub>Explanation: the two pieces add up to the original vector.</sub>

### Step 5 – Check 2: perpendicularity

```math
u_\perp\cdot v=\frac45\cdot1+\left(-\frac25\right)\cdot2=\frac45-\frac45=0. \ ✔
```

<sub>Explanation: the perpendicular part really makes a right angle with v.</sub>

### Step 6 – Why the checks are independent

- Check 1 alone is **automatically true** whenever $`u_\perp`$ was computed as $`u-u_\parallel`$, even if $`u_\parallel`$ was wrong (e.g. with a wrong coefficient). It only checks the subtraction.
- Check 2 alone tests whether the **coefficient** $`\frac{u\cdot v}{v\cdot v}`$ was correct: with a wrong coefficient $`c`$, $`u_\perp\cdot v=u\cdot v-c\,v\cdot v\neq0`$. But it does not catch an arithmetic slip in forming $`u-u_\parallel`$ if the result happens to still be perpendicular (e.g. if $`u_\perp`$ were scaled wrongly).

Only together do they force $`u_\parallel`$ to be a multiple of $`v`$, $`u_\perp`$ to be perpendicular to $`v`$, **and** the pieces to sum to $`u`$ — which characterizes the decomposition uniquely.

<sub>Explanation: the sum check confirms the pieces fit together, and the perpendicularity check confirms the pieces have the right directions. Each one can miss a mistake that the other catches.</sub>

### Final Answer

```math
u_\parallel=\left(\tfrac{11}{5},\tfrac{22}{5}\right),\qquad u_\perp=\left(\tfrac45,-\tfrac25\right),
```

with $`u_\parallel+u_\perp=u`$ and $`u_\perp\cdot v=0`$.

## 4. Verification and Consistency Checks

- **Pythagoras:** $`\|u\|^2=25`$; $`\|u_\parallel\|^2+\|u_\perp\|^2=\frac{121+484}{25}+\frac{16+4}{25}=\frac{605+20}{25}=25`$. ✔
- **Parallel check:** $`u_\parallel=\frac{11}{5}v`$ is a scalar multiple of $`v`$. ✔
