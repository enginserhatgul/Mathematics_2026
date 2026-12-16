## Question

Analyze the monotonicity and extrema of

$$
f(x)=xe^{-x}.
$$

Also examine the behavior as $x\to\infty$ and explain how the limit affects the shape of the graph on the right-hand side.

## Solution

### 1. Domain and Derivative

Since $x$ and $e^{-x}$ are defined and differentiable everywhere, $D_f = \mathbb{R}$.

Apply the product rule to $f(x) = x e^{-x}$:

$$
f'(x) = 1\cdot e^{-x} + x(-e^{-x}) = (1 - x)e^{-x}.
$$

Because $e^{-x} > 0$ for all $x\in\mathbb{R}$, $f'(x) = 0$ if and only if $1 - x = 0$, giving a single critical point $x = 1$.

### 2. Monotonicity and Extrema

Since $e^{-x} > 0$ everywhere, the sign of $f'(x)$ is determined solely by $(1 - x)$:

- **On $(-\infty, 1)$:** $1 - x > 0 \implies f'(x) > 0$, so $f$ is **strictly increasing**.
- **On $(1, +\infty)$:** $1 - x < 0 \implies f'(x) < 0$, so $f$ is **strictly decreasing**.

Because $f'$ changes sign from positive to negative at $x = 1$, $f$ has a **local (and global) maximum** at $x = 1$:

$$
f(1) = 1\cdot e^{-1} = \frac{1}{e} \approx 0.368.
$$

*(Note: $f(0) = 0$ is the unique zero; $f(x) < 0$ for $x < 0$ and $f(x) > 0$ for $x > 0$.)*

### 3. Behavior as $x\to +\infty$ and Shape of the Right-Hand Side

Compute the limit as $x\to +\infty$ (which has indeterminate form $\frac{\infty}{\infty}$ when written as $\frac{x}{e^x}$) using l'Hôpital's rule:

$$
\lim_{x\to +\infty} x e^{-x} = \lim_{x\to +\infty}\frac{x}{e^x} = \lim_{x\to +\infty}\frac{1}{e^x} = 0.
$$

*(As $x\to -\infty$, $x\to -\infty$ and $e^{-x}\to +\infty$, so $\lim_{x\to -\infty} x e^{-x} = -\infty$.)*

**Effect on the right-hand shape:** Because $f(x) > 0$ for all $x > 0$ while $\lim_{x\to +\infty} f(x) = 0$, the line $y = 0$ (the positive $x$-axis) acts as a **horizontal asymptote**. After passing through $(0,0)$ and reaching its peak at $\left(1,\frac{1}{e}\right)$, the graph descends steadily toward the $x$-axis from above, flattening out asymptotically as $x\to +\infty$ without ever crossing zero again or turning back up.

