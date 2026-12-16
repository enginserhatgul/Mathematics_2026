## Question

Perform a complete analysis of

$$
f(x)=\frac{x}{x^2+1}.
$$

Include the domain, symmetry, zeros, limits, monotonicity, extrema, and convexity. Finally, produce a sketch based only on this information.

## Solution

### 1. Domain, Symmetry, and Zeros

- **Domain:** Since $x^2 + 1 \ge 1 > 0$ for all $x\in\mathbb{R}$, the denominator never vanishes, so

$$
D_f = \mathbb{R} = (-\infty,\,+\infty).
$$

- **Symmetry:** Evaluate $f(-x)$:

$$
f(-x) = \frac{-x}{(-x)^2+1} = -\frac{x}{x^2+1} = -f(x).
$$

Thus $f$ is an **odd** function (its graph is symmetric about the origin $(0,0)$).

- **Zeros and Sign:** $f(x) = 0 \iff x = 0$, giving the unique intercept $(0,0)$. Furthermore, $f(x) < 0$ for $x < 0$ and $f(x) > 0$ for $x > 0$.

### 2. Limits and Asymptotes

There are no vertical asymptotes because $D_f = \mathbb{R}$. At infinity, divide numerator and denominator by $x^2$:

$$
\lim_{x\to\pm\infty}\frac{x}{x^2+1} = \lim_{x\to\pm\infty}\frac{\frac{1}{x}}{1+\frac{1}{x^2}} = 0.
$$

Thus $y = 0$ (the $x$-axis) is a **horizontal asymptote** at both ends (approached from below as $x\to -\infty$ and from above as $x\to +\infty$).

### 3. First Derivative, Monotonicity, and Extrema

Apply the quotient rule:

$$
f'(x) = \frac{1\cdot(x^2+1) - x\cdot 2x}{(x^2+1)^2} = \frac{1 - x^2}{(x^2+1)^2} = \frac{(1-x)(1+x)}{(x^2+1)^2}.
$$

Since $(x^2+1)^2 > 0$, $f'(x) = 0$ at $x = -1$ and $x = 1$. Sign analysis of $1 - x^2$:

- **On $(-\infty, -1)$:** $f'(x) < 0$ (strictly decreasing).
- **On $(-1, 1)$:** $f'(x) > 0$ (strictly increasing).
- **On $(1, +\infty)$:** $f'(x) < 0$ (strictly decreasing).

Evaluating $f$ at the critical points gives:

- **Global (and local) minimum:** at $x = -1$, $f(-1) = -\frac{1}{2}$, point $\left(-1,\,-\frac{1}{2}\right)$.
- **Global (and local) maximum:** at $x = 1$, $f(1) = \frac{1}{2}$, point $\left(1,\,\frac{1}{2}\right)$.

### 4. Second Derivative, Convexity, and Inflection Points

Differentiate $f'(x) = \frac{1-x^2}{(x^2+1)^2}$:

$$
\begin{aligned}
f''(x) &= \frac{-2x(x^2+1)^2 - (1-x^2)\cdot 2(x^2+1)(2x)}{(x^2+1)^4} \\
       &= \frac{-2x(x^2+1) - 4x(1-x^2)}{(x^2+1)^3} \\
       &= \frac{-2x^3 - 2x - 4x + 4x^3}{(x^2+1)^3} \\
       &= \frac{2x(x^2 - 3)}{(x^2+1)^3}.
\end{aligned}
$$

Setting $f''(x) = 0$ yields $x = -\sqrt{3}$, $x = 0$, and $x = \sqrt{3}$. Since $(x^2+1)^3 > 0$, the sign of $f''(x)$ follows $2x(x^2-3)$:

- **On $(-\infty, -\sqrt{3})$:** $f''(x) < 0$ (concave down).
- **On $(-\sqrt{3}, 0)$:** $f''(x) > 0$ (concave up / convex).
- **On $(0, \sqrt{3})$:** $f''(x) < 0$ (concave down).
- **On $(\sqrt{3}, +\infty)$:** $f''(x) > 0$ (concave up / convex).

Since $f''$ changes sign at all three points, the **inflection points** are:

$$
I_1 = \left(-\sqrt{3},\,-\frac{\sqrt{3}}{4}\right), \qquad I_2 = (0,\,0), \qquad I_3 = \left(\sqrt{3},\,\frac{\sqrt{3}}{4}\right).
$$

### 5. Sketch

```text
                y
                ^
           1/2 -+    * (1, 1/2) max
                |  /   \   * I_3 (sqrt3, sqrt3/4)
                | /     \     *  *
    - - * - * - * - - - - - - - - - - -> x
      I_1  \   /(0,0)                  (y -> 0 as |x| -> inf)
            \_/
          (-1, -1/2) min
```

