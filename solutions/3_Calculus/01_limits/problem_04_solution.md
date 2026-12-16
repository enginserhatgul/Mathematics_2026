## Question

Analyze

$$
\left(\frac23\right)^n,\qquad \left(\frac32\right)^n,\qquad (-1)^n,\qquad \frac{(-1)^n}{n}.
$$

For each sequence, describe the type of behavior and justify your answer.

## Solution

### 1. Sequence $a_n = \left(\frac{2}{3}\right)^n$

- **Behavior:** **Convergent** (monotonically decreasing to $0$).
- **Justification:** This is a geometric sequence $r^n$ with base $r = \frac{2}{3}$. Because $|r| = \frac{2}{3} < 1$, multiplying by $\frac{2}{3}$ at each step shrinks the magnitude steadily toward zero:

$$
\lim_{n\to\infty}\left(\frac{2}{3}\right)^n = 0.
$$

### 2. Sequence $b_n = \left(\frac{3}{2}\right)^n$

- **Behavior:** **Divergent to $+\infty$** (monotonically increasing without bound).
- **Justification:** This is a geometric sequence $r^n$ with base $r = \frac{3}{2} > 1$. Writing $\frac{3}{2} = 1 + \frac{1}{2}$ and applying Bernoulli's inequality gives $\left(\frac{3}{2}\right)^n \ge 1 + \frac{n}{2} \to +\infty$, so

$$
\lim_{n\to\infty}\left(\frac{3}{2}\right)^n = +\infty.
$$

### 3. Sequence $c_n = (-1)^n$

- **Behavior:** **Bounded and divergent by oscillation** (no limit exists).
- **Justification:** The terms alternate endlessly between $1$ (for even $n$) and $-1$ (for odd $n$). Because $|c_n| = 1$, the sequence is bounded; however, the even subsequence converges to $1$ while the odd subsequence converges to $-1$. Since $1 \neq -1$, the sequence cannot converge to a single limit.

### 4. Sequence $d_n = \frac{(-1)^n}{n}$

- **Behavior:** **Oscillating yet convergent to $0$**.
- **Justification:** Although the sign alternates at every step ($-1,\,\frac{1}{2},\,-\frac{1}{3},\,\frac{1}{4},\,\dots$), the amplitude shrinks to $0$. Because $-1 \le (-1)^n \le 1$, for all $n \ge 1$:

$$
-\frac{1}{n} \le \frac{(-1)^n}{n} \le \frac{1}{n}.
$$

Since both $\lim_{n\to\infty}\left(-\frac{1}{n}\right) = 0$ and $\lim_{n\to\infty}\frac{1}{n} = 0$, the **squeeze theorem** guarantees

$$
\lim_{n\to\infty}\frac{(-1)^n}{n} = 0.
$$

This shows that oscillation prevents convergence only when the oscillation amplitude fails to approach $0$ (as in $c_n$), not when the oscillations are damped to zero (as in $d_n$).
