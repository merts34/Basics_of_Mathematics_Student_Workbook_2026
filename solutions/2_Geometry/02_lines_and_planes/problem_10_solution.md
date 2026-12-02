# Exercise 10. Projection of a Point onto a Plane

## 1. Problem Statement

Find the orthogonal projection of $`P=(2,1,3)`$ onto the plane $`x+y+z=3`$, and then find the reflection of $`P`$ across this plane. Check that the midpoint of the segment joining the point and its reflection lies on the plane.

**What we are looking for:** the projection $`P_0`$, the reflection $`P'`$, and a midpoint check.

## 2. Theoretical Background and Concepts

- The projection is found by moving from $`P`$ along the normal $`n`$ until we hit the plane: the line $`P+t\,n`$ intersected with the plane.
- For the plane $`n\cdot x=d`$: $`t=-\dfrac{n\cdot P-d}{n\cdot n}`$, so $`P_0=P-\dfrac{n\cdot P-d}{n\cdot n}\,n`$.
- The reflection goes the same distance **beyond** the plane: $`P'=2P_0-P`$. Then $`P_0`$ is the midpoint of $`PP'`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Normal and the line through $`P`$ along the normal

$`n=(1,1,1)`$; the perpendicular line is $`X(t)=(2+t,\ 1+t,\ 3+t)`$.

<sub>Explanation: the shortest path from P to the plane goes along the normal vector, so I build the line through P in that direction.</sub>

### Step 2 – Intersection with the plane

```math
(2+t)+(1+t)+(3+t)=3\ \Rightarrow\ 6+3t=3\ \Rightarrow\ t=-1.
```

```math
P_0=(2-1,\ 1-1,\ 3-1)=(1,0,2).
```

<sub>Explanation: substituting the line into the plane gives t = −1, so the foot of the perpendicular is (1, 0, 2).</sub>

### Step 3 – Reflection

```math
P'=2P_0-P=(2-2,\ 0-1,\ 4-3)=(0,-1,1).
```

Equivalently, $`P'=P+2t\,n=(2,1,3)-2(1,1,1)`$.

<sub>Explanation: the reflection is on the other side of the plane at the same distance, so I go twice as far along the normal.</sub>

### Step 4 – Midpoint check

```math
M=\frac{P+P'}{2}=\left(\frac{2+0}{2},\ \frac{1-1}{2},\ \frac{3+1}{2}\right)=(1,0,2),
```

and $`1+0+2=3`$ ✔ — the midpoint lies on the plane (and equals $`P_0`$).

<sub>Explanation: the middle of the segment between P and its mirror image must be on the mirror itself, and it is.</sub>

### Final Answer

Projection: $`P_0=(1,0,2)`$. Reflection: $`P'=(0,-1,1)`$. The midpoint of $`PP'`$ is $`(1,0,2)`$, which lies on $`x+y+z=3`$.

## 4. Verification and Consistency Checks

- **Perpendicularity:** $`\overrightarrow{P_0P}=(1,1,1)=n`$, parallel to the normal ✔.
- **Equal distances:** $`\|P-P_0\|=\sqrt3=\|P'-P_0\|`$ ✔, and the distance formula gives $`\frac{|2+1+3-3|}{\sqrt3}=\frac{3}{\sqrt3}=\sqrt3`$ ✔.
- **$`P'`$ on the other side:** $`P`$ gives $`6-3=+3`$, $`P'`$ gives $`0-1+1-3=-3`$; opposite signs mean opposite sides ✔.
