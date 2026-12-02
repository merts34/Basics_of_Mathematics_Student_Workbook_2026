# Problem 1. Motion — from Position to Velocity

## 1. Problem Statement

The position of a point is described by

```math
s(t)=t^3-6t^2+9t+2,\qquad t\ge0.
```

1. Determine the velocity and acceleration.
2. Find the times at which the point stops.
3. Determine on which intervals the point moves in the positive direction of the axis and on which intervals it moves in the negative direction.

**What we are looking for:** $`v(t)`$, $`a(t)`$, the stopping times, and the direction of motion on each interval.

## 2. Theoretical Background and Concepts

- **Velocity** = rate of change of position: $`v(t)=s'(t)`$.
- **Acceleration** = rate of change of velocity: $`a(t)=v'(t)=s''(t)`$.
- The point **stops** when $`v(t)=0`$; it moves in the **positive** direction when $`v>0`$ and in the **negative** direction when $`v<0`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Velocity and acceleration

```math
v(t)=s'(t)=3t^2-12t+9=3(t-1)(t-3),\qquad a(t)=v'(t)=6t-12.
```

<sub>Explanation: differentiating position gives velocity, and differentiating velocity gives acceleration; I factor the velocity to find its zeros easily.</sub>

### Step 2 – Stopping times

```math
v(t)=0\iff t=1\ \text{or}\ t=3.
```

At these moments the positions are $`s(1)=1-6+9+2=6`$ and $`s(3)=27-54+27+2=2`$.

<sub>Explanation: the point is momentarily at rest when its velocity is zero, which happens at t = 1 and t = 3.</sub>

### Step 3 – Direction of motion

| Interval | $`[0,1)`$ | $`(1,3)`$ | $`(3,\infty)`$ |
|---|---|---|---|
| test time | $`t=0`$: $`v=9`$ | $`t=2`$: $`v=-3`$ | $`t=4`$: $`v=9`$ |
| sign of $`v`$ | $`+`$ | $`-`$ | $`+`$ |
| motion | positive direction | negative direction | positive direction |

<sub>Explanation: I check the sign of the velocity in each time interval: positive means moving forward, negative means moving back.</sub>

### Step 4 – Interpretation

The point starts at $`s(0)=2`$, moves forward to $`s=6`$ at $`t=1`$, turns around and moves back to $`s=2`$ at $`t=3`$, then turns again and moves forward forever. Acceleration $`a(t)=6t-12`$ is negative before $`t=2`$ and positive after.

<sub>Explanation: the point goes forward, back, and forward again; the turning points are exactly the stopping moments.</sub>

### Final Answer

$`v(t)=3t^2-12t+9`$, $`a(t)=6t-12`$. The point stops at $`t=1`$ and $`t=3`$. It moves in the positive direction on $`[0,1)`$ and $`(3,\infty)`$, and in the negative direction on $`(1,3)`$.

## 4. Verification and Consistency Checks

- $`s(0)=2<s(1)=6`$ (moving forward), $`s(1)=6>s(3)=2`$ (moving back), $`s(4)=64-96+36+2=6>s(3)`$ (forward again). ✔
- At $`t=2`$ (middle of the backward motion) $`a(2)=0`$ — the velocity is at its most negative value $`v(2)=-3`$. ✔
