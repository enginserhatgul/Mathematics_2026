## Question

Analyze

$$
f(x)=|x^2-4|.
$$

First sketch $x^2-4$, then explain the effect of the absolute value. Indicate the points where the derivative does not exist and justify the reason geometrically.

## Solution

### 1. Behavior and Sketch of $g(x) = x^2 - 4$

The inner function $g(x) = x^2 - 4$ is an upward-opening parabola with vertex $(0,-4)$, $x$-intercepts at $(-2,0)$ and $(2,0)$, $g(x) < 0$ on $(-2, 2)$, and $g(x) \ge 0$ for $|x| \ge 2$.

```text
          y
          ^
     \    |    /
   (-2,0)*+---*(2,0)  ---> x
       \  |  /
        \ | /
          * (0,-4)
```

### 2. Effect of the Absolute Value

Applying the absolute value $|x^2 - 4|$ leaves the curve unchanged wherever $x^2 - 4 \ge 0$ ($|x| \ge 2$), and **reflects** the negative portion on $(-2, 2)$ vertically across the $x$-axis so that $(0,-4)$ becomes $(0,4)$:

$$
f(x) =
\begin{cases}
x^2 - 4, & x \le -2, \\
4 - x^2, & -2 < x < 2, \\
x^2 - 4, & x \ge 2.
\end{cases}
$$

- **Domain & Continuity:** $D_f = \mathbb{R}$, continuous everywhere (including at $x = \pm 2$, where both pieces equal $0$).
- **Monotonicity & Extrema:** Decreasing on $(-\infty, -2)$, increasing on $(-2, 0)$, decreasing on $(0, 2)$, increasing on $(2, +\infty)$. Global minima $0$ occur at $(-2,0)$ and $(2,0)$; a local maximum $4$ occurs at $(0,4)$.

```text
          y
          ^
   \    _ * _    /     (0,4) local max
    \  /  |  \  /
   (-2,0) |  (2,0)
   ---*---+---*---> x   (sharp corners at x = -2 and x = 2)
```

### 3. Points Where the Derivative Does Not Exist and Geometric Reason

For $x \neq \pm 2$, $f$ is given locally by smooth polynomials: $f'(x) = 2x$ for $|x| > 2$ and $f'(x) = -2x$ for $|x| < 2$.

Check the one-sided derivatives at $x = 2$ and $x = -2$:

- **At $x = 2$:**

$$
f'_-(2) = \lim_{x\to 2^-}(-2x) = -4, \qquad f'_+(2) = \lim_{x\to 2^+}(2x) = +4.
$$

Since $-4 \neq 4$, $f'(2)$ **does not exist**.

- **At $x = -2$:**

$$
f'_-(-2) = \lim_{x\to -2^-}(2x) = -4, \qquad f'_+(-2) = \lim_{x\to -2^+}(-2x) = +4.
$$

Since $-4 \neq 4$, $f'(-2)$ **does not exist**.

**Geometric reason:** The parabola $y = x^2 - 4$ crosses the $x$-axis transversely at $(-2,0)$ and $(2,0)$ with nonzero slopes ($\pm 4$). Reflecting the middle arc across the $x$-axis flips the sign of the slope inside $(-2,2)$ from $+4$ to $-4$ (at $x=2$) and from $-4$ to $+4$ (at $x=-2$), turning smooth crossings into sharp **corners** where no single tangent line can exist.

