# Problem 12. Complete Model and Computer Verification

## 1. Problem Statement

A museum wants to create a rectangular exhibition room next to an existing straight wall. The side along the wall does not need to be built. The remaining three sides are to be constructed to two different standards: the two sides perpendicular to the wall cost $`300\ \mathrm{PLN/m}`$ each, while the side parallel to the wall costs $`500\ \mathrm{PLN/m}`$. The budget is $`30\,000\ \mathrm{PLN}`$.

Build a model that maximizes the area of the room and prepare a complete analysis containing: definition of variables and units, mathematical model, domain resulting from the problem statement, computation of the derivative, determination and verification of the optimum, interpretation of the result, graph of the objective function, numerical verification of several values near the optimum found.

Finally, indicate which part of the solution required modeling the problem and which part was only the execution of the calculation. Produce the graph and computer calculations only after completing the mathematical solution, and treat them as verification.

**What we are looking for:** the optimal dimensions and area, with a full model, verification, graph and numerical check.

## 2. Theoretical Background and Concepts

- Optimization scheme: variables → constraint → objective function of one variable → domain → derivative → critical point → verification → interpretation.
- A quadratic function with negative leading coefficient has its maximum at the vertex.

## 3. Detailed Step-by-Step Solution

### Step 1 – Variables and units

- $`x`$ [m] — length of each of the two sides **perpendicular** to the wall;
- $`y`$ [m] — length of the side **parallel** to the wall (opposite the existing wall);
- $`A`$ [m²] — area of the room; costs in PLN.

```
   ========================== existing wall (not built)
   |                        |
 x |       room  A = x*y    | x      300 PLN/m each
   |                        |
   +------------------------+
               y                     500 PLN/m
```

<sub>Explanation: I name the two unknown lengths and draw the situation; the wall side costs nothing.</sub>

### Step 2 – Mathematical model

Budget constraint (the whole budget is used, since more length means more area):

```math
2\cdot300x+500y=30\,000\quad\Longrightarrow\quad y=\frac{30\,000-600x}{500}=60-1.2x.
```

Objective function:

```math
A(x)=x\cdot y=x(60-1.2x)=60x-1.2x^2\quad[\mathrm{m^2}].
```

<sub>Explanation: the two perpendicular sides cost 300 per metre each and the parallel side 500 per metre; using the budget I express y through x and write the area as a function of x only.</sub>

### Step 3 – Domain

$`x>0`$ and $`y=60-1.2x>0\iff x<50`$. Domain: $`x\in(0,50)`$ m.

<sub>Explanation: both sides must have positive length, which limits x to between 0 and 50 metres.</sub>

### Step 4 – Derivative and critical point

```math
A'(x)=60-2.4x=0\quad\Longleftrightarrow\quad x=25\ \text{m}.
```

<sub>Explanation: the area stops growing where its derivative is zero, at x = 25 m.</sub>

### Step 5 – Verification of the maximum

- $`A''(x)=-2.4<0`$ → concave → $`x=25`$ is a maximum;
- $`A'>0`$ on $`(0,25)`$, $`A'<0`$ on $`(25,50)`$;
- at the ends $`A\to0`$, so the maximum is global on the domain.

$`y=60-1.2\cdot25=30`$ m, $`A=25\cdot30=750\ \mathrm{m^2}`$.

Budget check: $`2\cdot300\cdot25+500\cdot30=15\,000+15\,000=30\,000`$ PLN ✔.

<sub>Explanation: the area increases up to x = 25 and decreases after, so 25 m gives the largest room, 25 m by 30 m, using exactly the full budget.</sub>

### Step 6 – Interpretation

The optimal room is **25 m deep** (perpendicular to the wall) and **30 m wide** (along the wall), with area **750 m²**. At the optimum the budget is split **equally**: 15 000 PLN for the two perpendicular sides and 15 000 PLN for the parallel side. The more expensive parallel side is relatively shorter than it would be with equal prices (with equal prices of 300 PLN/m it would be twice the depth).

<sub>Explanation: the best design spends half the money on the two short sides and half on the long side; the expensive side is kept relatively short.</sub>

### Step 7 – Graph of the objective function (verification)

```
  A [m^2]
  750 +                    * (25, 750)
      |            .  '        '  .
  600 +        .                      .
      |     .                            .
  400 +   .                                 .
      |  .                                    .
  200 + .                                      .
      |.                                        .
    0 +------+------+------+------+------+------+-- x [m]
      0     10     20     25     30     40     50
```

A downward parabola with zeros at $`x=0`$ and $`x=50`$ and vertex at $`(25,750)`$ — consistent with the calculation.

<sub>Explanation: the graph of the area is an upside-down parabola; its top is exactly at x = 25 with A = 750.</sub>

### Step 8 – Numerical verification by computer

Python script (run after the analytical solution):

```python
def y(x):            # side parallel to the wall, from the budget 600x + 500y = 30000
    return (30000 - 600 * x) / 500

def A(x):            # area in m^2
    return x * y(x)

for x in [20, 24, 24.5, 25, 25.5, 26, 30]:
    cost = 2 * 300 * x + 500 * y(x)
    print(f"x = {x:5.1f} m   y = {y(x):5.1f} m   A = {A(x):6.1f} m^2   cost = {cost:7.0f} PLN")

best = max((A(i / 100), i / 100) for i in range(1, 5000))
print("grid search (step 0.01 m): max A =", round(best[0], 2), "at x =", best[1])
```

Output:

```
x =  20.0 m   y =  36.0 m   A =  720.0 m^2   cost =   30000 PLN
x =  24.0 m   y =  31.2 m   A =  748.8 m^2   cost =   30000 PLN
x =  24.5 m   y =  30.6 m   A =  749.7 m^2   cost =   30000 PLN
x =  25.0 m   y =  30.0 m   A =  750.0 m^2   cost =   30000 PLN
x =  25.5 m   y =  29.4 m   A =  749.7 m^2   cost =   30000 PLN
x =  26.0 m   y =  28.8 m   A =  748.8 m^2   cost =   30000 PLN
x =  30.0 m   y =  24.0 m   A =  720.0 m^2   cost =   30000 PLN
grid search (step 0.01 m): max A = 750.0 at x = 25.0
```

Values near $`x=25`$ are smaller and symmetric, every option uses exactly the budget, and the grid search confirms the maximum at $`x=25`$.

<sub>Explanation: the computer checks several nearby choices and a fine grid; none gives more than 750 m², which confirms the analytical result.</sub>

### Step 9 – Modeling vs. calculation

- **Modeling** (required understanding of the situation): choosing the variables, noticing that the wall side is free, writing the cost constraint with two different prices, using the full budget, expressing $`y`$ through $`x`$, building $`A(x)`$, and deriving the domain $`(0,50)`$ from the geometry.
- **Execution of the calculation** (routine): differentiating $`A(x)`$, solving $`A'(x)=0`$, checking $`A''<0`$, computing $`y`$ and $`A`$, and the computer verification.

<sub>Explanation: the hard part was translating the description into equations; once the function A(x) existed, finding its maximum was a standard calculus exercise.</sub>

### Final Answer

Model: $`A(x)=60x-1.2x^2`$, $`x\in(0,50)`$ m, with $`y=60-1.2x`$. Optimum: $`x=25`$ m (perpendicular sides), $`y=30`$ m (parallel side), maximum area $`750\ \mathrm{m^2}`$, using exactly $`30\,000`$ PLN.

## 4. Verification and Consistency Checks

- **Vertex form:** $`A(x)=750-1.2(x-25)^2\le750`$, equality only at $`x=25`$. ✔
- **Budget** at the optimum: $`30\,000`$ PLN. ✔
- **Computer check** (Step 8) agrees with the analytical result. ✔
