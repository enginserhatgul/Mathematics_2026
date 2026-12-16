## Question

Analyze

$$
f(x)=\frac1{x^2-1}.
$$

Determine the domain, asymptotes, sign, and monotonicity on the intervals of the domain. Explain why each interval must be analyzed separately.

## Solution

### 1. Domain

Factor the denominator: $x^2 - 1 = (x - 1)(x + 1)$. Excluding $x = -1$ and $x = 1$ gives three disjoint intervals:

$$
D_f = (-\infty,\,-1)\cup(-1,\,1)\cup(1,\,+\infty).
$$

*(Note: $f(-x) = f(x)$, so $f$ is an even function, symmetric about the $y$-axis.)*

### 2. Asymptotes

- **Vertical asymptotes at $x = -1$ and $x = 1$:**

$$
\begin{aligned}
\lim_{x\to -1^-}\frac{1}{x^2-1} &= +\infty, \qquad \lim_{x\to -1^+}\frac{1}{x^2-1} = -\infty, \\
\lim_{x\to 1^-}\frac{1}{x^2-1} &= -\infty, \qquad \lim_{x\to 1^+}\frac{1}{x^2-1} = +\infty.
\end{aligned}
$$

- **Horizontal asymptote $y = 0$:**

$$
\lim_{x\to\pm\infty}\frac{1}{x^2-1} = 0.
$$

### 3. Sign of $f(x)$

Since the numerator $1 > 0$ everywhere, the sign of $f(x)$ matches the sign of $x^2 - 1 = (x-1)(x+1)$:

- On $(-\infty, -1)$: $x^2 - 1 > 0 \implies f(x) > 0$ (positive).
- On $(-1, 1)$: $x^2 - 1 < 0 \implies f(x) < 0$ (negative; for example, $f(0) = -1$).
- On $(1, +\infty)$: $x^2 - 1 > 0 \implies f(x) > 0$ (positive).

The function has no zeros.

### 4. Monotonicity and Extrema

Differentiate $f(x) = (x^2 - 1)^{-1}$ for $x \neq \pm 1$:

$$
f'(x) = -\frac{2x}{(x^2-1)^2}.
$$

Because $(x^2 - 1)^2 > 0$ on $D_f$, the sign of $f'(x)$ depends only on $-2x$:

| Interval | Sign of $-2x$ / $f'(x)$ | Behavior of $f$ |
| :--- | :--- | :--- |
| $(-\infty,\,-1)$ | $+$ | Strictly increasing (from $0$ to $+\infty$) |
| $(-1,\,0)$ | $+$ | Strictly increasing (from $-\infty$ to $-1$) |
| $(0,\,1)$ | $-$ | Strictly decreasing (from $-1$ to $-\infty$) |
| $(1,\,+\infty)$ | $-$ | Strictly decreasing (from $+\infty$ to $0$) |

At $x = 0$, $f'(0) = 0$ and $f'$ changes sign from $+$ to $-$, giving a **local maximum** at $(0, -1)$.

### 5. Why Each Interval Must Be Analyzed Separately

Across the vertical asymptotes $x = -1$ and $x = 1$, the function is undefined and undergoes an infinite jump (from $+\infty$ down to $-\infty$ at $x=-1$, and from $-\infty$ up to $+\infty$ at $x=1$). Even though $f'(x) > 0$ on both $(-\infty, -1)$ and $(-1, 0)$, the function is **not** increasing on their union: for example, $-2 < -\frac{1}{2}$, yet $f(-2) = \frac{1}{3} > -\frac{4}{3} = f\left(-\frac{1}{2}\right)$. Monotonicity theorems hold only on unbroken intervals contained in the domain.

