# Exercise 9. Distances

## 1. Problem Statement

Compute:

1. the distance from $`P=(2,3)`$ to the line $`3x+4y-10=0`$,
2. the distance from $`Q=(2,-1,3)`$ to the plane $`2x-2y+z-4=0`$.

Compare the two formulas and explain their common connection with the normal direction.

**What we are looking for:** two distances and a comparison of the formulas.

## 2. Theoretical Background and Concepts

- Distance from $`(x_0,y_0)`$ to the line $`ax+by+c=0`$:
  $`\displaystyle d=\frac{|ax_0+by_0+c|}{\sqrt{a^2+b^2}}.`$
- Distance from $`(x_0,y_0,z_0)`$ to the plane $`ax+by+cz+e=0`$:
  $`\displaystyle d=\frac{|ax_0+by_0+cz_0+e|}{\sqrt{a^2+b^2+c^2}}.`$
- Both measure the length of the **projection onto the normal direction** of a vector from any point of the line/plane to the given point.

## 3. Detailed Step-by-Step Solution

### Step 1 – Distance from $`P`$ to the line

```math
d_1=\frac{|3\cdot2+4\cdot3-10|}{\sqrt{3^2+4^2}}=\frac{|6+12-10|}{5}=\frac85=1.6.
```

<sub>Explanation: I substitute the point into the left side of the line equation, take the absolute value, and divide by the length of the normal (3, 4), which is 5.</sub>

### Step 2 – Distance from $`Q`$ to the plane

```math
d_2=\frac{|2\cdot2-2\cdot(-1)+3-4|}{\sqrt{2^2+(-2)^2+1^2}}=\frac{|4+2+3-4|}{3}=\frac53\approx1.67.
```

<sub>Explanation: same idea in 3D: substitute, take the absolute value, and divide by the length of the normal (2, −2, 1), which is 3.</sub>

### Step 3 – Common idea

Both formulas have the same structure: "plug the point into the equation, take absolute value, divide by $`\|n\|`$". Reason: pick any point $`X_0`$ on the line/plane. The shortest path from the given point to the line/plane goes **along the normal**, so the distance is the length of the projection of $`\overrightarrow{X_0P}`$ onto $`n`$:

```math
d=\frac{|n\cdot\overrightarrow{X_0P}|}{\|n\|}.
```

Since $`n\cdot X_0=-c`$ (or $`-e`$), the numerator becomes exactly $`|n\cdot P+c|`$, the value of the equation at the point. The 2D formula is just the 3D formula with one coordinate fewer.

<sub>Explanation: the shortest way to a line or plane is straight along the normal. Plugging the point into the equation measures how far it is in the normal direction, and dividing by the normal's length turns that into a real distance.</sub>

### Final Answer

1. $`d(P,\text{line})=\dfrac85=1.6`$.
2. $`d(Q,\text{plane})=\dfrac53\approx1.67`$.

Both formulas compute the projection onto the normal direction divided by the length of the normal.

## 4. Verification and Consistency Checks

- **Line, via the foot of the perpendicular:** moving from $`P`$ along $`-n/\|n\|`$ by $`1.6`$: $`(2,3)-1.6\cdot\frac{(3,4)}{5}=(2-0.96,\ 3-1.28)=(1.04,1.72)`$. Check: $`3\cdot1.04+4\cdot1.72-10=3.12+6.88-10=0`$ ✔.
- **Plane, via the foot of the perpendicular:** $`Q-\frac{5}{9}(2,-2,1)=(2-\frac{10}{9},\ -1+\frac{10}{9},\ 3-\frac59)=(\frac89,\frac19,\frac{22}{9})`$. Check: $`\frac{16}{9}-\frac29+\frac{22}{9}-4=\frac{36}{9}-4=0`$ ✔, and the distance $`\frac59\|(2,-2,1)\|=\frac59\cdot3=\frac53`$ ✔.
