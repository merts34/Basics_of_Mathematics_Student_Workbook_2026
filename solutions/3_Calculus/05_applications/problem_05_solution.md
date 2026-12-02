# Problem 5. Distance from Velocity

## 1. Problem Statement

The velocity of a car during the first five seconds is described by the function

```math
v(t)=4t+2\quad[\mathrm{m/s}].
```

Compute the distance traveled and explain why the integral of velocity gives the change in position.

Then answer what would have to be changed in the reasoning if the velocity also took negative values.

**What we are looking for:** the distance on $`[0,5]`$, an explanation, and the modification for negative velocities.

## 2. Theoretical Background and Concepts

- $`s'(t)=v(t)`$, so by the fundamental theorem: $`\displaystyle\int_a^bv(t)\,dt=s(b)-s(a)`$ = **displacement**.
- **Distance traveled** $`=\int_a^b\lvert v(t)\rvert\,dt`$; equal to displacement only if $`v`$ does not change sign.

## 3. Detailed Step-by-Step Solution

### Step 1 – Distance

$`v(t)=4t+2>0`$ on $`[0,5]`$, so distance = displacement:

```math
\int_0^5(4t+2)\,dt=\left[2t^2+2t\right]_0^5=50+10=60\ \text{m}.
```

<sub>Explanation: the velocity is always positive, so the car only moves forward and the integral directly gives the distance, 60 metres.</sub>

### Step 2 – Why the integral gives the change in position

Over a very short time $`\Delta t`$, the car moves about $`v(t)\,\Delta t`$ (velocity × time). Adding these small pieces over $`[0,5]`$ gives a Riemann sum, whose limit is $`\int_0^5v(t)\,dt`$. Formally: $`v=s'`$, so $`\int_0^5v\,dt=s(5)-s(0)`$ — the accumulated change of the position.

<sub>Explanation: in each tiny moment the car moves "speed times time"; adding all these pieces is exactly what the integral does.</sub>

### Step 3 – If $`v`$ could be negative

Negative velocity means moving **backwards**. Then $`\int v\,dt`$ gives the **net displacement** (backward motion subtracts), not the distance traveled. For the distance we must integrate $`\lvert v\rvert`$: find where $`v`$ changes sign, split the interval there, and add the absolute values of the pieces.

Example: $`v(t)=t-2`$ on $`[0,4]`$: $`\int_0^4v\,dt=0`$ (back at the start), but distance $`=\int_0^2(2-t)dt+\int_2^4(t-2)dt=2+2=4`$ m.

<sub>Explanation: moving back cancels moving forward in the integral, so it gives only where you end up. To get the total path, I must count backward movement as positive too.</sub>

### Final Answer

The car travels $`60`$ m. The integral of velocity equals the change in position because $`v=s'`$. If $`v`$ took negative values, $`\int v\,dt`$ would give only the net displacement; the distance would be $`\int\lvert v\rvert\,dt`$, computed by splitting at the sign changes.

## 4. Verification and Consistency Checks

- **Geometric:** the graph of $`v`$ on $`[0,5]`$ is a trapezoid with parallel sides $`v(0)=2`$ and $`v(5)=22`$ and width $`5`$: area $`\frac{2+22}{2}\cdot5=60`$. ✔
- **Units:** $`\mathrm{m/s}\times\mathrm{s}=\mathrm{m}`$. ✔
