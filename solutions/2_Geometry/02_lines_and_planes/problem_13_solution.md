# Exercise 13. Closest Point on a Plane

## 1. Problem Statement

Find the point on the plane $`x+2y+2z=4`$ closest to $`P=(3,0,0)`$. Give the distance and check that the segment joining the two points is perpendicular to the plane.

**What we are looking for:** the closest point $`Q`$, the distance $`|PQ|`$, and a perpendicularity check.

## 2. Theoretical Background and Concepts

- The closest point is the **orthogonal projection** of $`P`$ onto the plane: move from $`P`$ along the normal $`n`$ until reaching the plane.
- For $`n\cdot x=d`$: $`Q=P-\dfrac{n\cdot P-d}{n\cdot n}\,n`$, and $`d(P,\Pi)=\dfrac{|n\cdot P-d|}{\|n\|}`$.
- By Pythagoras, any other point $`R`$ of the plane gives $`|PR|^2=|PQ|^2+|QR|^2>|PQ|^2`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Normal and the line along it

$`n=(1,2,2)`$, $`\|n\|=3`$. Line through $`P`$: $`X(t)=(3+t,\ 2t,\ 2t)`$.

<sub>Explanation: the shortest path to a plane is along its normal, so I build the line from P in the normal direction.</sub>

### Step 2 – Intersection with the plane

```math
(3+t)+2(2t)+2(2t)=4\ \Rightarrow\ 3+9t=4\ \Rightarrow\ t=\frac19.
```

```math
Q=\left(3+\tfrac19,\ \tfrac29,\ \tfrac29\right)=\left(\tfrac{28}{9},\ \tfrac29,\ \tfrac29\right).
```

<sub>Explanation: substituting the line into the plane equation gives t = 1/9, and that t gives the closest point.</sub>

### Step 3 – Distance

```math
|PQ|=\|t\,n\|=\frac19\cdot3=\frac13,
```

and by the formula: $`\dfrac{|3+0+0-4|}{3}=\dfrac13`$.

<sub>Explanation: the segment PQ is 1/9 of the normal vector, whose length is 3, so the distance is 1/3. The distance formula gives the same.</sub>

### Step 4 – Perpendicularity check

```math
\overrightarrow{PQ}=\left(\tfrac19,\tfrac29,\tfrac29\right)=\tfrac19(1,2,2)=\tfrac19\,n.
```

$`\overrightarrow{PQ}`$ is a multiple of the normal, so it is perpendicular to the plane. Equivalently, it is perpendicular to two in-plane directions, e.g. $`(2,-1,0)`$ and $`(0,1,-1)`$:
$`\left(\tfrac19,\tfrac29,\tfrac29\right)\cdot(2,-1,0)=0`$ ✔, $`\left(\tfrac19,\tfrac29,\tfrac29\right)\cdot(0,1,-1)=0`$ ✔.

<sub>Explanation: the segment points exactly along the normal, so it makes a right angle with every direction inside the plane.</sub>

### Final Answer

Closest point $`Q=\left(\frac{28}{9},\frac29,\frac29\right)`$, distance $`\frac13`$; $`\overrightarrow{PQ}=\frac19(1,2,2)`$ is parallel to the normal, hence perpendicular to the plane.

## 4. Verification and Consistency Checks

- **$`Q`$ on the plane:** $`\frac{28}{9}+\frac49+\frac49=\frac{36}{9}=4`$ ✔.
- **Comparison with another point:** $`R=(4,0,0)`$ is on the plane, and $`|PR|=1>\frac13`$ ✔.
