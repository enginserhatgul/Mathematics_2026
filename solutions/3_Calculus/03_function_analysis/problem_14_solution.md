## Question

It is known that

$$
f'(x)=(x-1)(x+2).
$$

Determine the monotonicity and the locations of the extrema, and sketch a possible qualitative shape of the function. Then, for

$$
g(x)=\frac{x^3}{3}+\frac{x^2}{2}-2x
$$

verify that $g'(x)=(x-1)(x+2)$, and compare the specific graph with the earlier qualitative sketch.

## Solution

### 1. Monotonicity and Extrema from $f'(x) = (x-1)(x+2)$

The derivative $f'(x) = (x-1)(x+2)$ vanishes at $x = -2$ and $x = 1$. Build its sign chart across $(-\infty, -2)$, $(-2, 1)$, and $(1, +\infty)$:

- **On $(-\infty, -2)$:** $(x-1) < 0$ and $(x+2) < 0$, so $f'(x) > 0$ ($f$ is **strictly increasing**).
- **On $(-2, 1)$:** $(x-1) < 0$ and $(x+2) > 0$, so $f'(x) < 0$ ($f$ is **strictly decreasing**).
- **On $(1, +\infty)$:** $(x-1) > 0$ and $(x+2) > 0$, so $f'(x) > 0$ ($f$ is **strictly increasing**).

Therefore:
- At $x = -2$, $f'$ changes sign from $+$ to $-$, so $f$ has a **local maximum** at $x = -2$.
- At $x = 1$, $f'$ changes sign from $-$ to $+$, so $f$ has a **local minimum** at $x = 1$.

*(Moreover, $f''(x) = 2x + 1$ vanishes at $x = -\frac{1}{2}$, locating the inflection point.)*

Qualitative shape of $y = f(x)$ (exact vertical heights remain arbitrary up to a constant $+C$):

```text
          y
          ^    *  (local max at x = -2)
          |  /   \               /
          | /     \             /
    ------+--------+-----------/----> x
          -2        \   1     /
                     *       (local min at x = 1)
```

### 2. Verifying $g'(x)$ for $g(x) = \frac{x^3}{3} + \frac{x^2}{2} - 2x$

Differentiate $g(x)$ term by term:

$$
g'(x) = \frac{3x^2}{3} + \frac{2x}{2} - 2 = x^2 + x - 2.
$$

Factor the quadratic:

$$
x^2 + x - 2 = (x - 1)(x + 2) = f'(x).
$$

### 3. Comparing $g(x)$ with the Qualitative Sketch

Compute the exact coordinates of the extrema and $y$-intercept for $g(x)$:

- Local maximum at $x = -2$:

$$
g(-2) = \frac{(-2)^3}{3} + \frac{(-2)^2}{2} - 2(-2) = -\frac{8}{3} + 2 + 4 = \frac{10}{3} \approx 3.33.
$$

- Local minimum at $x = 1$:

$$
g(1) = \frac{1^3}{3} + \frac{1^2}{2} - 2(1) = \frac{1}{3} + \frac{1}{2} - 2 = -\frac{7}{6} \approx -1.17.
$$

- Passing through $(0, g(0)) = (0, 0)$.

**Comparison:** The qualitative sketch derived from $f'(x)$ alone captures the exact rising/falling pattern, turning points ($x=-2$ and $x=1$), and overall cubic S-shape of $g(x)$. What $f'(x)$ alone cannot determine is the vertical translation constant $C$ (since any antiderivative $g(x) + C$ has the same derivative); choosing $g(x)$ with $C=0$ fixes the graph to pass through $(0,0)$ with exact heights $\frac{10}{3}$ and $-\frac{7}{6}$.

