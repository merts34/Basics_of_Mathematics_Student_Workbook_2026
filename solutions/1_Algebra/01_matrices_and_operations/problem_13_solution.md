# Exercise 13. A Recurrence Written in Matrix Form

## 1. Problem Statement

Let

```math
F=\begin{pmatrix}1&1\\1&0\end{pmatrix}.
```

Compute $`F^2`$, $`F^3`$, $`F^4`$, and $`F^5`$. Compare the numbers obtained with the sequence

```math
0,1,1,2,3,5,8,\ldots
```

and describe the relationship you observe. Then compute

```math
F\begin{pmatrix}a\\b\end{pmatrix}
```

and explain how this multiplication performs one recurrence step: it creates the sum of two consecutive terms and keeps one of them for the next step.

**What we are looking for:** four powers of $`F`$, their connection with the Fibonacci sequence, and an explanation of $`F`$ as one step of the recurrence.

## 2. Theoretical Background and Concepts

- The **Fibonacci sequence** is defined by
  $`\displaystyle \varphi_0=0,\quad \varphi_1=1,\quad \varphi_{k+1}=\varphi_k+\varphi_{k-1}.`$
  (We write $`\varphi_k`$ for the Fibonacci numbers so that the letter $`F`$ is kept for the matrix.) Its terms are $`0,1,1,2,3,5,8,13,\dots`$
- A **recurrence** computes each new term from previous terms. Because the Fibonacci rule uses the *two* previous terms, it is natural to keep a vector of two consecutive terms.
- Powers of a matrix: $`F^{n+1}=F^nF`$.

## 3. Detailed Step-by-Step Solution

### Step 1 – Computing the powers

```math
F^2=\begin{pmatrix}1&1\\1&0\end{pmatrix}\begin{pmatrix}1&1\\1&0\end{pmatrix}=\begin{pmatrix}1+1&1+0\\1+0&1+0\end{pmatrix}=\begin{pmatrix}2&1\\1&1\end{pmatrix},
```

```math
F^3=F^2F=\begin{pmatrix}2&1\\1&1\end{pmatrix}\begin{pmatrix}1&1\\1&0\end{pmatrix}=\begin{pmatrix}3&2\\2&1\end{pmatrix},
```

```math
F^4=F^3F=\begin{pmatrix}3&2\\2&1\end{pmatrix}\begin{pmatrix}1&1\\1&0\end{pmatrix}=\begin{pmatrix}5&3\\3&2\end{pmatrix},
```

```math
F^5=F^4F=\begin{pmatrix}5&3\\3&2\end{pmatrix}\begin{pmatrix}1&1\\1&0\end{pmatrix}=\begin{pmatrix}8&5\\5&3\end{pmatrix}.
```

<sub>Explanation: multiplying by F from the right makes the new first column equal to the sum of the two old columns, and the new second column equal to the old first column. That is why the numbers keep growing like this.</sub>

### Step 2 – Comparing with the sequence $`0,1,1,2,3,5,8,\dots`$

| $`n`$ | $`F^n`$ | Fibonacci numbers used |
|---|---|---|
| 1 | $`\begin{pmatrix}1&1\\1&0\end{pmatrix}`$ | $`\varphi_2=1,\ \varphi_1=1,\ \varphi_0=0`$ |
| 2 | $`\begin{pmatrix}2&1\\1&1\end{pmatrix}`$ | $`\varphi_3=2,\ \varphi_2=1,\ \varphi_1=1`$ |
| 3 | $`\begin{pmatrix}3&2\\2&1\end{pmatrix}`$ | $`\varphi_4=3,\ \varphi_3=2,\ \varphi_2=1`$ |
| 4 | $`\begin{pmatrix}5&3\\3&2\end{pmatrix}`$ | $`\varphi_5=5,\ \varphi_4=3,\ \varphi_3=2`$ |
| 5 | $`\begin{pmatrix}8&5\\5&3\end{pmatrix}`$ | $`\varphi_6=8,\ \varphi_5=5,\ \varphi_4=3`$ |

Observed relationship: all entries of $`F^n`$ are **consecutive Fibonacci numbers**, arranged as

```math
F^n=\begin{pmatrix}\varphi_{n+1}&\varphi_n\\ \varphi_n&\varphi_{n-1}\end{pmatrix}.
```

<sub>Explanation: in every power, the top-left number is the next Fibonacci number, the two off-diagonal numbers are the current one, and the bottom-right is the previous one.</sub>

### Step 3 – Computing $`F\begin{pmatrix}a\\b\end{pmatrix}`$

```math
F\begin{pmatrix}a\\b\end{pmatrix}=\begin{pmatrix}1&1\\1&0\end{pmatrix}\begin{pmatrix}a\\b\end{pmatrix}=\begin{pmatrix}a+b\\a\end{pmatrix}.
```

<sub>Explanation: the first row (1, 1) adds both numbers, and the second row (1, 0) just copies the first number.</sub>

### Step 4 – Why this is one recurrence step

Let the vector contain two consecutive terms, the newer one on top:

```math
\begin{pmatrix}a\\b\end{pmatrix}=\begin{pmatrix}\varphi_k\\ \varphi_{k-1}\end{pmatrix}.
```

Then

```math
F\begin{pmatrix}\varphi_k\\ \varphi_{k-1}\end{pmatrix}=\begin{pmatrix}\varphi_k+\varphi_{k-1}\\ \varphi_k\end{pmatrix}=\begin{pmatrix}\varphi_{k+1}\\ \varphi_k\end{pmatrix}.
```

- the **first entry** becomes the sum of the two terms — this is the new term $`\varphi_{k+1}`$;
- the **second entry** keeps $`\varphi_k`$, the newer of the two old terms, because it is needed for the next step;
- the oldest term $`\varphi_{k-1}`$ is dropped, since it is no longer needed.

So each multiplication by $`F`$ moves the "window" of two consecutive terms one step forward. Starting from $`(\varphi_1,\varphi_0)^T=(1,0)^T`$ and multiplying $`n`$ times:

```math
F^n\begin{pmatrix}1\\0\end{pmatrix}=\begin{pmatrix}\varphi_{n+1}\\ \varphi_n\end{pmatrix}.
```

This also explains Step 2: the first column of $`F^n`$ is $`F^n(1,0)^T`$, i.e. $`(\varphi_{n+1},\varphi_n)^T`$.

<sub>Explanation: the vector always holds the two latest Fibonacci numbers. Multiplying by F adds them to make the next number and keeps the more recent one, so one multiplication equals one step of the sequence.</sub>

### Final Answer

```math
F^2=\begin{pmatrix}2&1\\1&1\end{pmatrix},\
F^3=\begin{pmatrix}3&2\\2&1\end{pmatrix},\
F^4=\begin{pmatrix}5&3\\3&2\end{pmatrix},\
F^5=\begin{pmatrix}8&5\\5&3\end{pmatrix},
```

and in general $`F^n=\begin{pmatrix}\varphi_{n+1}&\varphi_n\\\varphi_n&\varphi_{n-1}\end{pmatrix}`$ (Fibonacci numbers). Moreover $`F\begin{pmatrix}a\\b\end{pmatrix}=\begin{pmatrix}a+b\\a\end{pmatrix}`$, which is one step of the Fibonacci recurrence.

## 4. Verification and Consistency Checks

- **Induction step for the pattern:** if $`F^n=\begin{pmatrix}\varphi_{n+1}&\varphi_n\\\varphi_n&\varphi_{n-1}\end{pmatrix}`$, then
  $`\displaystyle F^{n+1}=F^nF=\begin{pmatrix}\varphi_{n+1}+\varphi_n & \varphi_{n+1}\\ \varphi_n+\varphi_{n-1} & \varphi_n\end{pmatrix}=\begin{pmatrix}\varphi_{n+2}&\varphi_{n+1}\\\varphi_{n+1}&\varphi_n\end{pmatrix},`$
  using the recurrence. ✔
- **Determinant (Cassini's identity):** $`\det F=-1`$, so $`\det F^n=(-1)^n`$. For $`F^5`$: $`8\cdot3-5\cdot5=24-25=-1=(-1)^5`$. ✔ For $`F^4`$: $`5\cdot2-3\cdot3=1=(-1)^4`$. ✔
- **Numerical check of one step:** $`F\begin{pmatrix}5\\3\end{pmatrix}=\begin{pmatrix}8\\5\end{pmatrix}`$, and indeed 3, 5, 8 are consecutive Fibonacci numbers. ✔
