# Exercise 8. Linear Combination and Checking the Result

## 1. Problem Statement

Check whether $`w=(5,1)`$ can be written as

```math
w=au+bv,
```

where $`u=(1,1)`$ and $`v=(2,-1)`$. If so, find $`a,b`$, reconstruct $`w`$ from them, and explain the geometric meaning of the existence of such coefficients.

**What we are looking for:** the coefficients $`a,b`$ (if they exist), a reconstruction check, and a geometric interpretation.

## 2. Theoretical Background and Concepts

- $`w=au+bv`$ written coordinate by coordinate is a linear system for $`a,b`$.
- If $`u`$ and $`v`$ are **not parallel** in $`\mathbb R^2`$, they form a **basis**: every vector of the plane can be written as $`au+bv`$ in exactly one way. The pair $`(a,b)`$ gives the coordinates of $`w`$ in the "grid" made by $`u`$ and $`v`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Setting up the system

```math
a(1,1)+b(2,-1)=(5,1)\quad\Longleftrightarrow\quad\begin{cases}a+2b=5\\a-b=1\end{cases}
```

<sub>Explanation: I compare the first coordinates and the second coordinates separately, which gives two equations for a and b.</sub>

### Step 2 – Solving

Subtract the second equation from the first:

```math
(a+2b)-(a-b)=5-1\ \Rightarrow\ 3b=4\ \Rightarrow\ b=\frac43,\qquad a=1+b=\frac73.
```

<sub>Explanation: subtracting removes a and gives b = 4/3; then the second equation gives a = 7/3.</sub>

### Step 3 – Reconstructing $`w`$

```math
\frac73(1,1)+\frac43(2,-1)=\left(\frac73+\frac83,\ \frac73-\frac43\right)=\left(\frac{15}{3},\ \frac33\right)=(5,1)=w. \ ✔
```

<sub>Explanation: putting the coefficients back gives exactly w, so the answer is correct.</sub>

### Step 4 – Geometric meaning

The vectors $`u`$ and $`v`$ are not parallel ($`\det\begin{pmatrix}1&2\\1&-1\end{pmatrix}=-3\neq0`$), so they span the whole plane. The existence (and uniqueness) of $`a,b`$ means: we can reach the point $`w`$ by going $`\tfrac73`$ steps in direction $`u`$ and $`\tfrac43`$ steps in direction $`v`$. In other words, $`(\tfrac73,\tfrac43)`$ are the **coordinates of $`w`$ in the basis $`\{u,v\}`$** — $`w`$ is the diagonal of the parallelogram with sides $`\tfrac73u`$ and $`\tfrac43v`$.

<sub>Explanation: u and v point in different directions, so they can be combined to reach any point of the plane. The numbers a and b say how far to go along each direction to land exactly on w.</sub>

### Final Answer

Yes: $`w=\dfrac73u+\dfrac43v`$, i.e. $`a=\dfrac73`$, $`b=\dfrac43`$. Such coefficients exist because $`u`$ and $`v`$ are not parallel, so they form a basis of the plane.

## 4. Verification and Consistency Checks

- **Reconstruction** done in Step 3. ✔
- **Cramer's rule check:** $`a=\frac{\det\begin{pmatrix}5&2\\1&-1\end{pmatrix}}{-3}=\frac{-7}{-3}=\frac73`$, $`b=\frac{\det\begin{pmatrix}1&5\\1&1\end{pmatrix}}{-3}=\frac{-4}{-3}=\frac43`$. ✔
