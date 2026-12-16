## Question

Compute

$$
\lim_{n\to\infty}\left(1+\frac1n\right)^n.
$$

Calculate several values for increasing $n$ and compare the observed behavior with the value of the limit. Explain why a few values do not constitute a proof.

## Solution

### 1. Value of the Classical Limit

By definition (proven analytically via the binomial theorem by showing the sequence is strictly increasing and bounded above by $3$), this classical limit defines Euler's number $e$:

$$
\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n = e \approx 2.71828.
$$

### 2. Numerical Exploration for Increasing $n$

Evaluate $a_n = \left(1+\frac{1}{n}\right)^n$ for several increasing values of $n$:

- $n = 1$: $a_1 = (1 + 1)^1 = 2$.
- $n = 2$: $a_2 = \left(1 + \frac{1}{2}\right)^2 = \left(\frac{3}{2}\right)^2 = 2.25$.
- $n = 4$: $a_4 = \left(1 + \frac{1}{4}\right)^4 = \left(\frac{5}{4}\right)^4 = \frac{625}{256} \approx 2.4414$.
- $n = 10$: $a_{10} = (1.1)^{10} \approx 2.5937$.
- $n = 100$: $a_{100} = (1.01)^{100} \approx 2.7048$.
- $n = 1000$: $a_{1000} = (1.001)^{1000} \approx 2.7169$.

**Comparison:** As $n$ increases, the terms rise steadily and approach $e \approx 2.71828$ from below, though the rate of approach slows down noticeably (jumping from $n=100$ to $n=1000$ closes only part of the remaining gap to $e$).

### 3. Why a Few Values Do Not Constitute a Proof

A limit describes the behavior of $a_n$ for **all** sufficiently large $n$ ($n \ge N$), whereas any finite table checks only finitely many indices. From finitely many terms alone, one cannot rule out that the sequence might eventually exceed $2.72$, diverge very slowly to $+\infty$ (as the harmonic partial sums $H_n = \sum_{k=1}^n \frac{1}{k}$ do, even though $H_{1000} \approx 7.49$ grows slowly), or change behavior for huge $n$. A valid proof must apply a general inequality valid for every $n\in\mathbb{N}$ simultaneously.

