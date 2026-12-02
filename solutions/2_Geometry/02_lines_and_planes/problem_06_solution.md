# Exercise 6. Angle Between Planes

## 1. Problem Statement

Given

```math
\Pi_1:x+y+z=1,\qquad \Pi_2:x-y=2.
```

First use the normal vectors to decide whether the planes are parallel. If not, compute the angle between them and explain why the normal vectors alone are enough for this calculation.

**What we are looking for:** a parallelism test, the angle between the planes, and an explanation.

## 2. Theoretical Background and Concepts

- For a plane $`ax+by+cz=d`$, the normal vector is $`n=(a,b,c)`$.
- Planes are **parallel** $`\iff`$ their normal vectors are parallel.
- The **angle between planes** is the angle between their normals (taken in $`[0^\circ,90^\circ]`$):
  $`\displaystyle \cos\varphi=\frac{|n_1\cdot n_2|}{\|n_1\|\,\|n_2\|}.`$

## 3. Detailed Step-by-Step Solution

### Step 1 – Normal vectors

```math
n_1=(1,1,1),\qquad n_2=(1,-1,0).
```

<sub>Explanation: I read the coefficients of x, y and z from each equation; in the second plane z is missing, so its coefficient is 0.</sub>

### Step 2 – Are they parallel?

$`n_1=\lambda n_2`$ would need $`1=\lambda\cdot0`$ in the third coordinate — impossible. So the normals are not parallel and the planes are **not parallel** (they intersect in a line).

<sub>Explanation: the normals point in different directions, so the planes are tilted differently and must cross each other.</sub>

### Step 3 – Angle

```math
n_1\cdot n_2=1-1+0=0\quad\Longrightarrow\quad\cos\varphi=0\quad\Longrightarrow\quad\varphi=90^\circ.
```

The planes are **perpendicular**.

<sub>Explanation: the dot product of the normals is zero, so the normals are perpendicular, and therefore the planes themselves meet at a right angle.</sub>

### Step 4 – Why normals are enough

A plane's tilt is completely determined by its normal vector; the constant $`d`$ only shifts the plane parallel to itself and does not change any angle. If we rotate a plane, its normal rotates by the same angle. So the angle between two planes equals the angle between their normals (or $`180^\circ`$ minus it, which is why we take the absolute value to get an angle $`\le90^\circ`$). We do not need the intersection line or any points.

<sub>Explanation: the normal vector carries all the information about how a plane is tilted. Shifting a plane doesn't change angles, so comparing the normals is enough.</sub>

### Final Answer

The planes are not parallel; $`n_1\cdot n_2=0`$, so the angle between them is $`\varphi=90^\circ`$ (they are perpendicular).

## 4. Verification and Consistency Checks

- **Direction of the intersection line:** $`n_1\times n_2=(1\cdot0-1\cdot(-1),\ 1\cdot1-1\cdot0,\ 1\cdot(-1)-1\cdot1)=(1,1,-2)\neq0`$, confirming that the planes intersect. ✔
- **Perpendicularity in a picture:** $`n_2=(1,-1,0)`$ lies inside $`\Pi_1`$'s direction space (it is perpendicular to $`n_1`$), so $`\Pi_1`$ contains a direction normal to $`\Pi_2`$ — the definition of perpendicular planes. ✔
