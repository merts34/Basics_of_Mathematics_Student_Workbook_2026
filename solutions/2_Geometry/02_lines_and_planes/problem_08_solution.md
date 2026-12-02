# Exercise 8. Intersection Point of a Line and a Plane

## 1. Problem Statement

Find the intersection point of

```math
(x,y,z)=(1,0,2)+t(1,2,-1)
```

with the plane $`x+y+z=4`$. Check the result by substituting it into both descriptions.

**What we are looking for:** the parameter $`t`$ of the intersection, the point itself, and checks.

## 2. Theoretical Background and Concepts

- Substitute the parametric coordinates into the plane equation; this gives a linear equation in $`t`$.
- If $`v\cdot n\neq0`$ (here $`v=(1,2,-1)`$, $`n=(1,1,1)`$, $`v\cdot n=2\neq0`$), there is exactly one solution $`t`$, hence exactly one intersection point.

## 3. Detailed Step-by-Step Solution

### Step 1 – Coordinates of a general point of the line

```math
x=1+t,\qquad y=2t,\qquad z=2-t.
```

<sub>Explanation: I write each coordinate of the line separately, in terms of t.</sub>

### Step 2 – Substitution into the plane

```math
(1+t)+2t+(2-t)=4\quad\Longrightarrow\quad 3+2t=4\quad\Longrightarrow\quad t=\frac12.
```

<sub>Explanation: the intersection point must satisfy the plane equation; this gives one equation for t.</sub>

### Step 3 – The intersection point

```math
\left(1+\tfrac12,\ 2\cdot\tfrac12,\ 2-\tfrac12\right)=\left(\tfrac32,\ 1,\ \tfrac32\right).
```

<sub>Explanation: I put t = ½ back into the line to get the coordinates.</sub>

### Final Answer

The intersection point is $`\left(\frac32,\ 1,\ \frac32\right)`$ (for $`t=\frac12`$).

## 4. Verification and Consistency Checks

- **On the plane:** $`\frac32+1+\frac32=4`$ ✔.
- **On the line:** $`\left(\frac32,1,\frac32\right)-(1,0,2)=\left(\frac12,1,-\frac12\right)=\frac12(1,2,-1)`$, a multiple of the direction vector ✔.
- **Uniqueness:** $`v\cdot n=1+2-1=2\neq0`$, so this is the only common point. ✔
