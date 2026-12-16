## Question

For

$$
f(x)=\ln(x^2+1)
$$

compute the derivative. Then determine the sign of $f'(x)$ for $x<0$, $x=0$, and $x>0$, and describe qualitatively how the function behaves around zero.

## Solution

### 1. Domain and Derivative

Because $x^2 + 1 \ge 1 > 0$ for every $x\in\mathbb{R}$, the function $f(x)=\ln(x^2+1)$ is defined and differentiable everywhere on $\mathbb{R}$.

Apply the chain rule with outer function $g(u) = \ln u$ ($g'(u) = \frac{1}{u}$) and inner function $u(x) = x^2 + 1$ ($u'(x) = 2x$):

$$
f'(x) = \frac{1}{x^2+1}\cdot\frac{d}{dx}(x^2+1) = \frac{2x}{x^2+1}.
$$

### 2. Sign Analysis of $f'(x)$

Because the denominator satisfies $x^2 + 1 > 0$ for all $x\in\mathbb{R}$, the sign of $f'(x)$ is determined solely by the numerator $2x$:

- **For $x < 0$:** $2x < 0$, so $f'(x) < 0$ (negative).
- **For $x = 0$:** $2(0) = 0$, so $f'(0) = 0$ (zero).
- **For $x > 0$:** $2x > 0$, so $f'(x) > 0$ (positive).

### 3. Qualitative Behavior Around $x=0$

Since $f(-x) = \ln((-x)^2+1) = f(x)$, the graph is symmetric about the $y$-axis. From the sign of $f'(x)$:

- On $(-\infty, 0)$, $f'(x) < 0$, so $f$ is **strictly decreasing** toward the origin.
- At $x = 0$, $f(0) = \ln(1) = 0$ and $f'(0) = 0$, giving a horizontal tangent.
- On $(0, +\infty)$, $f'(x) > 0$, so $f$ is **strictly increasing** away from the origin.

Thus $f(x)$ forms a smooth U-shaped valley around $x=0$ with a global minimum at $(0,0)$.

