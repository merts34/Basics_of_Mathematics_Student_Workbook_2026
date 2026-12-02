# Problem 4. Area Between Curves

## 1. Problem Statement

Find the area of the region bounded by the graphs

```math
y=x\qquad\text{and}\qquad y=x^2.
```

First find the intersection points and justify which function is greater on the relevant interval.

**What we are looking for:** intersection points, the upper/lower function, and the area.

## 2. Theoretical Background and Concepts

If $`f(x)\ge g(x)`$ on $`[a,b]`$, the area between the graphs is

```math
A=\int_a^b\big(f(x)-g(x)\big)\,dx.
```

## 3. Detailed Step-by-Step Solution

### Step 1 – Intersection points

```math
x=x^2\iff x(x-1)=0\iff x=0\ \text{or}\ x=1.
```

Points $`(0,0)`$ and $`(1,1)`$.

<sub>Explanation: the curves meet where their y-values are equal.</sub>

### Step 2 – Which function is on top

For $`0<x<1`$: $`x-x^2=x(1-x)>0`$, so $`x>x^2`$. Example: $`x=\frac12`$: $`\frac12>\frac14`$. The **line is above** the parabola.

<sub>Explanation: for numbers between 0 and 1, squaring makes them smaller, so the parabola lies below the line.</sub>

### Step 3 – Area

```math
A=\int_0^1(x-x^2)\,dx=\left[\frac{x^2}{2}-\frac{x^3}{3}\right]_0^1=\frac12-\frac13=\frac16.
```

<sub>Explanation: I integrate "top minus bottom" between the intersection points.</sub>

### Final Answer

Intersections at $`x=0`$ and $`x=1`$; on $`[0,1]`$ the line $`y=x`$ is above $`y=x^2`$; the area is $`\frac16`$.

## 4. Verification and Consistency Checks

- **Geometric decomposition:** area under the line on $`[0,1]`$ is a triangle $`\frac12`$; area under the parabola is $`\frac13`$; difference $`\frac16`$. ✔
- **Positivity:** if the order were reversed, the integral would be $`-\frac16`$ — a negative number cannot be an area, which shows why the order must be checked first. ✔
