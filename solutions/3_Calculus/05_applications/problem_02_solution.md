# Problem 2. Maximum Area of a Rectangle

## 1. Problem Statement

A rectangle has perimeter $`40`$.

1. Write its area as a function of the length of one side.
2. Determine the domain of this function resulting from the geometry of the problem.
3. Find the dimensions that give the maximum area.
4. Justify that the point found actually gives a maximum.

**What we are looking for:** the area function, its domain, the optimal dimensions, and a justification.

## 2. Theoretical Background and Concepts

- Optimization scheme: **model → domain → derivative → critical points → check (endpoints / second derivative) → interpretation**.
- On an open interval, a critical point with $`f''<0`$, or with $`f'`$ changing from $`+`$ to $`-`$, is a maximum.

## 3. Detailed Step-by-Step Solution

### Step 1 – Model

Sides $`x`$ and $`y`$: $`2x+2y=40\Rightarrow y=20-x`$.

```math
A(x)=x(20-x)=20x-x^2.
```

<sub>Explanation: the perimeter fixes the sum of two neighboring sides at 20, so the second side is 20 − x; the area is the product.</sub>

### Step 2 – Domain

Both sides must be positive: $`x>0`$ and $`20-x>0`$, so $`x\in(0,20)`$.

<sub>Explanation: a rectangle can't have a side of zero or negative length.</sub>

### Step 3 – Critical point

```math
A'(x)=20-2x=0\iff x=10,\qquad y=20-10=10.
```

<sub>Explanation: the derivative of the area is zero at x = 10, and then the other side is also 10.</sub>

### Step 4 – It is a maximum

- $`A''(x)=-2<0`$ → the graph is concave, so $`x=10`$ is a maximum.
- Also: $`A'>0`$ for $`x<10`$ and $`A'<0`$ for $`x>10`$; at the ends of the domain $`A\to0`$.

$`A(10)=100`$.

<sub>Explanation: the area grows until x = 10 and decreases afterwards, so 10 gives the largest value; near the ends the rectangle becomes a thin strip with almost no area.</sub>

### Final Answer

$`A(x)=x(20-x)`$, $`x\in(0,20)`$. The maximum area $`100`$ is obtained for a **square** $`10\times10`$.

## 4. Verification and Consistency Checks

- $`A(9)=A(11)=99<100`$, $`A(5)=75<100`$. ✔
- Vertex form: $`A(x)=100-(x-10)^2\le100`$, equality only at $`x=10`$. ✔
