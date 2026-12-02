# Problem 9. Minimizing the Material Used for a Can

## 1. Problem Statement

A closed cylinder has fixed volume $`V`$.

1. Write the volume constraint.
2. Eliminate one of the variables.
3. Express the surface area as a function of the radius $`r`$.
4. Find the relation between the height $`h`$ and the radius $`r`$ for which the material usage is minimal.

Interpret the obtained relation geometrically.

**What we are looking for:** the surface area $`S(r)`$ and the optimal relation between $`h`$ and $`r`$.

## 2. Theoretical Background and Concepts

- Cylinder: volume $`V=\pi r^2h`$; closed surface area $`S=2\pi r^2+2\pi rh`$ (two disks + side).
- Constrained optimization: use the constraint to eliminate one variable, then minimize a function of one variable.

## 3. Detailed Step-by-Step Solution

### Step 1 – Constraint

```math
\pi r^2h=V\quad(V>0\ \text{fixed}).
```

<sub>Explanation: the can must hold the given volume, which links the radius and the height.</sub>

### Step 2 – Eliminate $`h`$

```math
h=\frac{V}{\pi r^2}.
```

<sub>Explanation: I solve the constraint for h so the problem depends only on r.</sub>

### Step 3 – Surface area as a function of $`r`$

```math
S(r)=2\pi r^2+2\pi r\cdot\frac{V}{\pi r^2}=2\pi r^2+\frac{2V}{r},\qquad r>0.
```

<sub>Explanation: substituting h into the surface formula leaves a function of r alone; r must be positive.</sub>

### Step 4 – Minimize

```math
S'(r)=4\pi r-\frac{2V}{r^2}=0\ \Longleftrightarrow\ r^3=\frac{V}{2\pi}.
```

$`S''(r)=4\pi+\frac{4V}{r^3}>0`$ → minimum. Also $`S\to\infty`$ as $`r\to0^+`$ and as $`r\to\infty`$, so this is the global minimum.

The corresponding height:

```math
h=\frac{V}{\pi r^2}=\frac{2\pi r^3}{\pi r^2}=2r.
```

<sub>Explanation: setting the derivative to zero gives r³ = V/(2π); putting V = 2πr³ into the height formula gives h = 2r.</sub>

### Step 5 – Geometric interpretation

$`h=2r`$ means **height = diameter**: the can is as tall as it is wide — its side view (axial cross-section) is a **square**. Too flat cans waste material on the lids; too tall cans waste it on the side wall; the balance is at $`h=2r`$.

<sub>Explanation: the best can looks like a square from the side; any flatter or taller shape needs more metal for the same volume.</sub>

### Final Answer

```math
S(r)=2\pi r^2+\frac{2V}{r},\qquad r_{\text{opt}}=\sqrt[3]{\frac{V}{2\pi}},\qquad h=2r.
```

The material is minimal when the height equals the diameter.

## 4. Verification and Consistency Checks

- **Numerical example $`V=1000\ \mathrm{cm^3}`$:** $`r\approx5.42`$ cm, $`h\approx10.84`$ cm, $`S\approx553.6\ \mathrm{cm^2}`$. For $`r=5`$: $`S\approx557.1`$; for $`r=6`$: $`S\approx559.5`$ — both larger. ✔
- **Units:** $`r^3=V/(2\pi)`$ has units of volume, so $`r`$ is a length. ✔
