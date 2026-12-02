# Exercise 14. A Small Change in the Right-Hand Side

## 1. Problem Statement

Compare the systems

```math
\text{(I)}\ \begin{cases}x+y=2,\\2x-y=1,\\3x=3\end{cases}\qquad\text{and}\qquad \text{(II)}\ \begin{cases}x+y=2,\\2x-y=1,\\3x=3.1.\end{cases}
```

Check the consistency of each system and explain why a small change in one number can change the type of the system.

**What we are looking for:** for each system, whether it has a solution, and an explanation of how changing $`3`$ to $`3.1`$ changes the result.

## 2. Theoretical Background and Concepts

- Both systems have **3 equations and 2 unknowns** (overdetermined). Two of the equations usually already fix a unique point; the third equation is then either **compatible** with that point (consistent system) or **not** (inconsistent system).
- In elimination, inconsistency appears as a row $`[0\ 0\mid c]`$ with $`c\neq0`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Both systems at once

Write the augmented matrix with both right-hand sides:

```math
\left[\begin{array}{cc|c|c}1&1&2&2\\2&-1&1&1\\3&0&3&3.1\end{array}\right]
```

<sub>Explanation: the left sides are identical; only the last right-hand side differs, so I treat both systems together.</sub>

### Step 2 – $`R_2\leftarrow R_2-2R_1`$, $`R_3\leftarrow R_3-3R_1`$

```math
\left[\begin{array}{cc|c|c}1&1&2&2\\0&-3&-3&-3\\0&-3&-3&-2.9\end{array}\right]
```

<sub>Explanation: I remove x from rows 2 and 3. For row 3 in system II: 3.1 − 3·2 = −2.9.</sub>

### Step 3 – $`R_3\leftarrow R_3-R_2`$

```math
\left[\begin{array}{cc|c|c}1&1&2&2\\0&-3&-3&-3\\0&0&0&0.1\end{array}\right]
```

<sub>Explanation: subtracting row 2 from row 3 removes y. In system I the last row becomes 0 = 0, but in system II it becomes 0 = 0.1.</sub>

### Step 4 – System (I): consistent

The last row is $`0=0`$. From row 2: $`-3y=-3\Rightarrow y=1`$; from row 1: $`x=2-1=1`$.

System (I) is **consistent** with the **unique** solution $`(x,y)=(1,1)`$.

<sub>Explanation: the first two equations give the point (1, 1), and the third equation 3x = 3 is also true there, so the system has exactly this one solution.</sub>

### Step 5 – System (II): inconsistent

The last row is $`0=0.1`$, a contradiction. System (II) is **inconsistent** (no solution).

Directly: the first two equations still force $`(x,y)=(1,1)`$, but then $`3x=3\neq3.1`$.

<sub>Explanation: the first two equations still force x = 1, but the third one now demands 3x = 3.1, which would need x ≈ 1.033. Both can't be true, so there is no solution.</sub>

### Step 6 – Why a small change matters

Geometrically, each equation is a line in the plane:

- $`x+y=2`$ and $`2x-y=1`$ intersect in exactly one point, $`(1,1)`$;
- $`3x=3`$ is the vertical line $`x=1`$, which **passes through** $`(1,1)`$ → all three lines meet → consistent;
- $`3x=3.1`$ is the vertical line $`x\approx1.033`$, which is shifted slightly and **misses** $`(1,1)`$ → the three lines have no common point → inconsistent.

With more equations than unknowns, consistency requires an **exact** coincidence (the third line must pass exactly through the intersection point of the other two). Such a coincidence is destroyed by any change of the right-hand side, however small. Consistency is a yes/no property — there is no "almost consistent" system.

<sub>Explanation: three lines meeting at one point is a special, exact situation. Moving one line even a tiny bit breaks it, so the system jumps from having one solution to having none.</sub>

### Final Answer

- System (I): consistent, exactly one solution $`(x,y)=(1,1)`$.
- System (II): inconsistent, no solution (elimination gives $`0=0.1`$).

A small change matters because in an overdetermined system the third equation must pass **exactly** through the point fixed by the other two; changing $`3`$ to $`3.1`$ moves the third line off that point.

## 4. Verification and Consistency Checks

- **System (I) with $`(1,1)`$:** $`1+1=2`$ ✔, $`2-1=1`$ ✔, $`3\cdot1=3`$ ✔.
- **System (II) with $`(1,1)`$:** first two equations ✔, but $`3\cdot1=3\neq3.1`$ ✗; and any $`(x,y)`$ satisfying the first two equations must be $`(1,1)`$, so no other point can work. ✔
