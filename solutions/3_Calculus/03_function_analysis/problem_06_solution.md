## Question

Analyze the domain, zero, and monotonicity of

$$
f(x)=\ln x-x+1.
$$

Explain why the analysis must begin with the domain.

## Solution

### 1. Domain

The natural logarithm $\ln x$ is defined in $\mathbb{R}$ only for strictly positive arguments, so the domain is

$$
D_f = (0,\,+\infty).
$$

*(End behavior: $\lim_{x\to 0^+} f(x) = -\infty$ and $\lim_{x\to +\infty} f(x) = -\infty$.)*

### 2. Derivative and Monotonicity

Differentiate $f(x) = \ln x - x + 1$ on $(0, +\infty)$:

$$
f'(x) = \frac{1}{x} - 1 = \frac{1 - x}{x}, \qquad x > 0.
$$

Since $x > 0$ throughout $D_f$, the sign of $f'(x)$ depends only on $1 - x$:

- **On $(0, 1)$:** $1 - x > 0 \implies f'(x) > 0$, so $f$ is **strictly increasing**.
- **At $x = 1$:** $f'(1) = 0$.
- **On $(1, +\infty)$:** $1 - x < 0 \implies f'(x) < 0$, so $f$ is **strictly decreasing**.

Thus $f$ attains its **global maximum** at $x = 1$ with value

$$
f(1) = \ln(1) - 1 + 1 = 0.
$$

### 3. Zeros of $f$

Because $f$ strictly increases up to $0$ on $(0, 1)$ and strictly decreases below $0$ on $(1, +\infty)$, $f(x) \le 0$ for all $x > 0$ with equality **only** at

$$
x = 1.
$$

Thus $x = 1$ is the unique zero of $f(x)$ (and the graph touches the $x$-axis tangentially from below at $(1,0)$).

### 4. Why the Analysis Must Begin with the Domain

Looking blindly at the formula $f'(x) = \frac{1 - x}{x}$ shows two sign-change candidates in algebra ($x = 0$ and $x = 1$) and values for $x < 0$ (where $\frac{1-x}{x} < 0$). Without first restricting to $D_f = (0, +\infty)$, one might mistakenly analyze $x < 0$ or test $x = -1$, even though $\ln x$ does not exist for $x \le 0$. Knowing $D_f = (0, +\infty)$ also guarantees $x > 0$ in the denominator of $f'(x)$, simplifying the sign analysis.

