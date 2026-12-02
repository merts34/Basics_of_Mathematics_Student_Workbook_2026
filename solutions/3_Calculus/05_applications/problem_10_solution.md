# Problem 10. A Cable Through Water and Land

## 1. Problem Statement

Point $`A`$ lies on one bank of a river of width $`100`$ m, and point $`B`$ lies on the other bank, $`500`$ m along the bank from the point directly opposite $`A`$.

The cost per meter of cable underwater is twice the cost per meter of cable on land.

Build a cost function depending on the point where the cable comes out of the water, determine the domain, and find the solution that minimizes the cost.

**What we are looking for:** a cost function, its domain, and the optimal exit point with the minimal cost.

## 2. Theoretical Background and Concepts

- Model the geometry with coordinates; the underwater segment is the hypotenuse of a right triangle (Pythagoras).
- Minimize on a closed interval: compare critical points and endpoints.

## 3. Detailed Step-by-Step Solution

### Step 1 – Setup and variables

Let $`O`$ be the point on the far bank directly opposite $`A`$, so $`\lvert AO\rvert=100`$ m and $`\lvert OB\rvert=500`$ m. The cable goes straight underwater from $`A`$ to a point $`P`$ on the far bank with $`\lvert OP\rvert=x`$, then along the bank from $`P`$ to $`B`$.

```
   A (near bank)
   |\
100|  \   underwater: sqrt(100^2 + x^2)
   |    \
   O-----P------------------B   far bank (land: 500 - x)
     x
```

Let $`c`$ be the cost per meter on land, $`2c`$ underwater.

<sub>Explanation: the only free choice is where the cable leaves the water, measured as the distance x from the point opposite A.</sub>

### Step 2 – Cost function and domain

```math
K(x)=2c\sqrt{100^2+x^2}+c\,(500-x),\qquad x\in[0,500].
```

($`x<0`$ or $`x>500`$ would only make the cable longer, so they are excluded.)

<sub>Explanation: the underwater length comes from Pythagoras and costs twice as much per metre; the rest runs along the bank.</sub>

### Step 3 – Critical point

```math
K'(x)=c\left(\frac{2x}{\sqrt{10000+x^2}}-1\right)=0\iff2x=\sqrt{10000+x^2}\iff4x^2=10000+x^2\iff x^2=\frac{10000}{3}.
```

```math
x^*=\frac{100}{\sqrt3}\approx57.7\ \text{m}.
```

<sub>Explanation: setting the derivative to zero and squaring gives x² = 10000/3; only the positive root lies in the domain.</sub>

### Step 4 – Compare with the endpoints

```math
K(x^*)=2c\cdot\frac{200}{\sqrt3}+c\left(500-\frac{100}{\sqrt3}\right)=c\,(500+100\sqrt3)\approx673.2\,c,
```

```math
K(0)=200c+500c=700c,\qquad K(500)=2c\sqrt{260000}\approx1019.8\,c.
```

The minimum is at $`x^*`$.

<sub>Explanation: on a closed interval the minimum is either at a critical point or at an end; the critical point gives the lowest cost.</sub>

### Step 5 – Interpretation

At the optimum, $`\frac{x^*}{\sqrt{100^2+x^{*2}}}=\frac12`$, i.e. the underwater cable makes an angle of $`30^\circ`$ with the line $`AO`$. It is worth going a little diagonally underwater (saving land cable), but not all the way, because water cable is expensive.

<sub>Explanation: the cable should cross the river slightly diagonally, leaving the water about 58 m from the point opposite A.</sub>

### Final Answer

$`K(x)=2c\sqrt{10000+x^2}+c(500-x)`$, $`x\in[0,500]`$. The cost is minimal when the cable leaves the water $`x=\frac{100}{\sqrt3}\approx57.7`$ m from the point opposite $`A`$; minimal cost $`(500+100\sqrt3)c\approx673.2c`$ (about $`3.8\%`$ cheaper than crossing straight).

## 4. Verification and Consistency Checks

- **Nearby values:** $`K(50)\approx2\cdot111.80+450=673.6c`$, $`K(65)\approx2\cdot119.27+435=673.5c`$ — both slightly above $`673.2c`$. ✔
- **Second derivative:** $`K''(x)=\frac{2c\cdot10000}{(10000+x^2)^{3/2}}>0`$ → convex, so the critical point is the global minimum. ✔
