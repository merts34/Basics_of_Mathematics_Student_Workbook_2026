# Exercise 14. Closest Point on a Line

## 1. Problem Statement

Given a point $`P=(4,1)`$ and a line through the origin with direction $`v=(1,2)`$. Using projection, find the closest point on the line, the distance from $`P`$ to the line, and verify that the appropriate vector is perpendicular to the direction of the line.

**What we are looking for:** the closest point $`Q`$ on the line, the distance $`|PQ|`$, and a perpendicularity check.

## 2. Theoretical Background and Concepts

- The line is $`\ell=\{t\,v:\ t\in\mathbb R\}`$.
- The closest point of $`\ell`$ to $`P`$ is the **orthogonal projection** of the vector $`p=\overrightarrow{OP}`$ onto $`v`$:
  $`\displaystyle Q=\mathrm{proj}_vp=\frac{p\cdot v}{v\cdot v}\,v.`$
- The segment $`PQ`$ is then perpendicular to the line, and by Pythagoras every other point of the line is farther away.
- Distance: $`d(P,\ell)=\|p-Q\|`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Dot products

```math
p\cdot v=4\cdot1+1\cdot2=6,\qquad v\cdot v=1+4=5.
```

<sub>Explanation: these are the two numbers needed for the projection formula.</sub>

### Step 2 – Closest point

```math
Q=\frac65(1,2)=\left(\frac65,\ \frac{12}{5}\right)=(1.2,\ 2.4).
```

<sub>Explanation: the projection of P onto the line is the foot of the perpendicular from P, which is the nearest point of the line.</sub>

### Step 3 – Connecting vector and distance

```math
\overrightarrow{QP}=P-Q=\left(4-\frac65,\ 1-\frac{12}{5}\right)=\left(\frac{14}{5},\ -\frac75\right),
```

```math
d=\left\|\overrightarrow{QP}\right\|=\sqrt{\frac{196}{25}+\frac{49}{25}}=\sqrt{\frac{245}{25}}=\frac{7\sqrt5}{5}=\frac{7}{\sqrt5}\approx3.13.
```

<sub>Explanation: the distance from P to the line is the length of the arrow from the closest point Q to P.</sub>

### Step 4 – Perpendicularity check

```math
\overrightarrow{QP}\cdot v=\frac{14}{5}\cdot1+\left(-\frac75\right)\cdot2=\frac{14}{5}-\frac{14}{5}=0. \ ✔
```

<sub>Explanation: the connecting arrow is perpendicular to the direction of the line, which is exactly what makes Q the closest point.</sub>

### Step 5 – Why this is the minimum

For any other point $`R=tv`$ on the line, the vectors $`\overrightarrow{QP}`$ and $`\overrightarrow{RQ}`$ are perpendicular ($`\overrightarrow{RQ}`$ is parallel to $`v`$), so by Pythagoras
```math
\|\overrightarrow{RP}\|^2=\|\overrightarrow{RQ}\|^2+\|\overrightarrow{QP}\|^2\ \ge\ \|\overrightarrow{QP}\|^2,
```
with equality only for $`R=Q`$.

<sub>Explanation: any other point of the line forms a right triangle with P and Q, where PR is the hypotenuse, so it is always longer than PQ.</sub>

### Final Answer

Closest point $`Q=\left(\frac65,\frac{12}{5}\right)`$, distance $`d=\dfrac{7}{\sqrt5}=\dfrac{7\sqrt5}{5}\approx3.13`$, and $`\overrightarrow{QP}\cdot v=0`$.

## 4. Verification and Consistency Checks

- **Distance formula for a line $`ax+by=0`$:** the line through $`0`$ with direction $`(1,2)`$ is $`2x-y=0`$. Then $`d=\frac{|2\cdot4-1|}{\sqrt{4+1}}=\frac{7}{\sqrt5}`$. ✔
- **$`Q`$ is on the line:** $`2\cdot\frac65-\frac{12}{5}=0`$. ✔
- **Comparison with another point:** $`R=(1,2)`$ gives $`\|P-R\|=\sqrt{9+1}=\sqrt{10}\approx3.16>3.13`$. ✔
