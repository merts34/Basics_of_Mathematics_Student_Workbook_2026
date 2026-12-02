# Exercise 9. A System from a Sum Condition

## 1. Problem Statement

Find numbers $`x,y`$ satisfying

```math
x+y=10,\qquad 2x+5y=32.
```

Solve the system and explain geometrically why the solution is unique.

**What we are looking for:** the pair $`(x,y)`$ and a geometric reason why there is exactly one such pair.

## 2. Theoretical Background and Concepts

- Each linear equation in two unknowns describes a **line** in the plane. A solution of the system is a point lying on **both** lines.
- Two lines in the plane are either intersecting (one common point), parallel and distinct (no common point), or identical (infinitely many common points).
- Algebraically: if $`\det A\neq0`$ the lines have different slopes and intersect in exactly one point.

## 3. Detailed Step-by-Step Solution

### Step 1 – Augmented matrix and elimination: $`R_2\leftarrow R_2-2R_1`$

```math
\left[\begin{array}{cc|c}1&1&10\\2&5&32\end{array}\right]\longrightarrow\left[\begin{array}{cc|c}1&1&10\\0&3&12\end{array}\right]
```

<sub>Explanation: I subtract twice the first equation from the second to remove x: (2, 5 | 32) − 2·(1, 1 | 10) = (0, 3 | 12).</sub>

### Step 2 – Back substitution

```math
3y=12\Rightarrow y=4,\qquad x+y=10\Rightarrow x=6.
```

<sub>Explanation: the second row gives y directly; then the sum condition x + y = 10 gives x.</sub>

### Step 3 – Geometric explanation of uniqueness

Write both equations in slope form:

```math
x+y=10\ \Rightarrow\ y=-x+10\quad(\text{slope } -1),
```

```math
2x+5y=32\ \Rightarrow\ y=-\tfrac25x+\tfrac{32}{5}\quad(\text{slope } -\tfrac25).
```

The slopes are **different** ($`-1\neq-\frac25`$), so the lines are not parallel and they **intersect in exactly one point**, namely $`(6,4)`$.

The same conclusion from the determinant: $`\det\begin{pmatrix}1&1\\2&5\end{pmatrix}=5-2=3\neq0`$.

<sub>Explanation: each equation is a straight line. These two lines have different steepness, so they cross in exactly one place, and that crossing point is the unique solution.</sub>

### Final Answer

```math
x=6,\qquad y=4.
```

The solution is unique because the two lines have different slopes ($`-1`$ and $`-\tfrac25`$), so they intersect in exactly one point; equivalently, $`\det A=3\neq0`$.

## 4. Verification and Consistency Checks

- **Substitution:** $`6+4=10`$ ✔, $`2\cdot6+5\cdot4=12+20=32`$ ✔.
- **Point on both lines:** $`y=-6+10=4`$ ✔ and $`y=-\frac25\cdot6+\frac{32}{5}=\frac{-12+32}{5}=4`$ ✔.
