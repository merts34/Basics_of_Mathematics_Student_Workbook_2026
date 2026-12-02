# Exercise 15. Observation Versus Proof

## 1. Problem Statement

Choose one sequence and one function from this set. For the sequence, compute several values for increasingly large $`n`$. For the function, prepare a table of values with arguments approaching the limit point from the left and right. Sketch the behavior of both objects.

Compare the observation with the analytical result and explain why a finite number of calculations or a sketch does not constitute a proof that the limit exists.

**What we are looking for:** numerical tables and sketches for one sequence and one function, a comparison with the proven limits, and a discussion of observation vs. proof.

## 2. Theoretical Background and Concepts

- **Definition (sequence):** $`a_n\to L`$ if for every $`\varepsilon>0`$ there is $`N`$ such that $`\lvert a_n-L\rvert<\varepsilon`$ for **all** $`n>N`$.
- **Definition (function):** $`f(x)\to L`$ as $`x\to a`$ if for every $`\varepsilon>0`$ there is $`\delta>0`$ such that $`\lvert f(x)-L\rvert<\varepsilon`$ for **all** $`x`$ with $`0<\lvert x-a\rvert<\delta`$.
- Both definitions talk about **infinitely many** arguments; a table checks only finitely many.

Chosen objects:
- sequence from Exercise 1: $`a_n=\dfrac{4n^2-3n+1}{2n^2+5n-7}`$, proven limit $`2`$;
- function from Exercise 8: $`f(x)=\dfrac{\sqrt x-2}{x-4}`$, proven limit $`\frac14`$ at $`x=4`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Table for the sequence

| $`n`$ | 10 | 100 | 1000 | $`10^6`$ |
|---|---|---|---|---|
| $`a_n`$ | 1.526749 | 1.937296 | 1.993524 | 1.999994 |
| $`2-a_n`$ | 0.473 | 0.0627 | 0.00648 | 0.000006 |

<sub>Explanation: as n grows, the terms get closer to 2; the distance to 2 shrinks roughly ten times when n is multiplied by ten.</sub>

### Step 2 – Table for the function (both sides of 4)

| $`x`$ | 3.9 | 3.99 | 3.999 | 4.001 | 4.01 | 4.1 |
|---|---|---|---|---|---|---|
| $`f(x)`$ | 0.251582 | 0.250156 | 0.250016 | 0.249984 | 0.249844 | 0.248457 |

<sub>Explanation: from the left the values are slightly above 0.25, from the right slightly below, and on both sides they get closer to 0.25.</sub>

### Step 3 – Sketches

```
 Sequence a_n -> 2                    Function f(x) near x = 4
 a_n                                  f(x)
 2.0 - - - - - - - - - - -  limit     0.2516 *
                 *    *    *          0.2502     *
 1.9         *                        0.2500 - - - - o - - - -  limit 1/4 (hole at x=4)
                                      0.2498             *
 1.5   *                              0.2485                 *
     --+---+---+---+---> n                 --+---+---+---+---+--> x
       10 100 1e3 1e6 (log scale)            3.9 3.99 4 4.01 4.1
```

<sub>Explanation: the sequence climbs toward the horizontal line y = 2; the function's values approach 1/4 from above on the left and from below on the right, with a hole at x = 4 where the formula is undefined.</sub>

### Step 4 – Comparison with the analytical results

Both tables agree with the proven results ($`a_n\to2`$ from Exercise 1, $`f(x)\to\frac14`$ from Exercise 8): the values move towards the limits, and the errors keep shrinking.

<sub>Explanation: the numbers support the answers we proved earlier with algebra.</sub>

### Step 5 – Why this is not a proof

1. **Finitely many points:** the definition requires the estimate for **all** $`n>N`$ or **all** $`x`$ near $`a`$ — infinitely many. A table cannot exclude that something different happens between or after the checked points.
2. **Numbers can mislead:** e.g. $`\sin\frac{\pi}{x}`$ equals $`0`$ for $`x=1,\frac12,\frac13,\dots`$, which would suggest the limit $`0`$ at $`x\to0`$, but the limit does not exist. A sequence like $`\frac{n}{10^9+n}`$ looks like it tends to $`0`$ for $`n\le1000`$, but its limit is $`1`$.
3. **Rounding:** a calculator shows a few digits; values like $`0.250016`$ and a hypothetical limit $`0.25001`$ look the same.
4. **A sketch** is drawn from finitely many points and depends on the drawer's assumptions.

A **proof** (Steps in Exercises 1 and 8) uses algebra valid for every $`n`$ or every $`x\neq4`$, together with limit laws — this covers all cases at once.

<sub>Explanation: a table is like checking a few houses on a street and claiming the whole city is the same. Only an argument that works for every n or every x proves a limit.</sub>

### Final Answer

The numerical observations ($`a_n\approx1.999994`$ for $`n=10^6`$; $`f(x)\approx0.25`$ from both sides) agree with the analytical limits $`2`$ and $`\frac14`$. However, finitely many values or a sketch only suggest the limit; the proof requires an argument valid for all arguments, as given in Exercises 1 and 8.

## 4. Verification and Consistency Checks

- **Error pattern check:** $`2-a_n\approx\frac{6.5}{n}`$ for large $`n`$ (from $`a_n-2=\frac{-13n+15}{2n^2+5n-7}`$), giving $`0.0065`$ at $`n=1000`$, matching the table. ✔
- **Function symmetry check:** $`f(x)=\frac{1}{\sqrt x+2}`$ is decreasing, so values are above $`\frac14`$ for $`x<4`$ and below for $`x>4`$, matching the table. ✔
