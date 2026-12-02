# Exercise 5. Relative Position of Two Lines

## 1. Problem Statement

Analyze the position of

```math
L_1:(x,y,z)=(1,1,0)+t(1,2,1),
```
```math
L_2:(x,y,z)=(2,0,1)+s(0,1,-1).
```

If they intersect, give the intersection point. If not, determine whether they are parallel or skew. Justify the classification.

**What we are looking for:** the relative position of $`L_1`$ and $`L_2`$ (intersecting / parallel / skew) with justification.

## 2. Theoretical Background and Concepts

Two lines in space:

| Directions parallel? | Common point? | Position |
|---|---|---|
| yes | yes | identical |
| yes | no | parallel |
| no | yes | intersecting |
| no | no | **skew** |

- Directions are parallel $`\iff`$ one is a multiple of the other ($`v_1\times v_2=0`$).
- Common point: solve $`p_1+tv_1=p_2+sv_2`$ (3 equations, 2 unknowns).
- Extra check: non-parallel lines are coplanar (hence intersect) $`\iff (p_2-p_1)\cdot(v_1\times v_2)=0`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Are the directions parallel?

$`v_1=(1,2,1)`$, $`v_2=(0,1,-1)`$. If $`v_1=\lambda v_2`$, the first coordinate would give $`1=\lambda\cdot0`$, which is impossible. So the directions are **not parallel**.

<sub>Explanation: v₂ has first coordinate 0 but v₁ has 1, so no multiple of v₂ can equal v₁. The lines are not parallel.</sub>

### Step 2 – Looking for a common point

```math
\begin{cases}1+t=2\\1+2t=s\\t=1-s\end{cases}
```

From the first equation $`t=1`$. The second gives $`s=1+2=3`$. The third requires $`1=1-3=-2`$, which is **false**. There is no common point.

<sub>Explanation: the first two coordinates force t = 1 and s = 3, but then the third coordinates don't match (1 versus −2). So the lines never meet.</sub>

### Step 3 – Classification

Not parallel and no common point → the lines are **skew**.

<sub>Explanation: lines that are neither parallel nor intersecting are called skew; they pass each other in different "levels" of space.</sub>

### Step 4 – Confirmation with the triple product

```math
v_1\times v_2=\big(2\cdot(-1)-1\cdot1,\ \ 1\cdot0-1\cdot(-1),\ \ 1\cdot1-2\cdot0\big)=(-3,1,1),
```

```math
(p_2-p_1)\cdot(v_1\times v_2)=(1,-1,1)\cdot(-3,1,1)=-3-1+1=-3\neq0.
```

The lines do not lie in one plane, which confirms that they are skew. The distance between them is
```math
\frac{|-3|}{\|(-3,1,1)\|}=\frac{3}{\sqrt{11}}\approx0.90.
```

<sub>Explanation: the triple product is not zero, so the two lines can't lie in one common plane. Non-coplanar lines are exactly the skew ones.</sub>

### Final Answer

$`L_1`$ and $`L_2`$ are **skew**: their directions are not parallel and the system for a common point is inconsistent ($`1=-2`$). Their distance is $`3/\sqrt{11}`$.

## 4. Verification and Consistency Checks

- **Two independent arguments** (inconsistent system and nonzero triple product) give the same classification. ✔
- **Points for $`t=1`$, $`s=3`$:** $`L_1(1)=(2,3,1)`$, $`L_2(3)=(2,3,-2)`$ — same $`x,y`$ but different $`z`$, illustrating the "miss" in Step 2. ✔
